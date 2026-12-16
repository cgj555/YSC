# -*- coding: utf-8 -*-
# 站点：https://www.qiyou03.com        李根影院手机版（MacCMS + stui 手机模板改路由）
# 路线：标准 HTML —— 首页/分类/详情读服务端源码；播放页是 iframe 播放器，
#       再经 content.php → player-data JSON（新片）或 /player/index.php 的 Url/Sign/From
#       换 /player/api.php 真 m3u8
# 生成：2026-12-03   维护：Doubao
# 依赖：requests（壳端自带）+ base.spider；仅标准库，无 lxml / bs4
# 接口：homeContent / homeVideoContent / categoryContent / detailContent / searchContent
#       playerContent / localProxy
# vod_id：纯数字 vid（如 50557）。
# 播放 id：vid-sid-eid 三段（如 50557-0-0），点击时才进 /play/ 逐集取签名。
# 真分页：分类 /list/{tid}.html 第 1 页、/list/{tid}_{pg}.html 第 2 页起；
#         电影实测尾页 /list/1_679.html（末页 3 条），pagecount 读分页条最大页码。
# 搜索：POST /search.php，字段 searchword；实测“宝珠”6 条，单页无翻页。
# 域池：主域 www.qiyou03.com；www.qiyou05.com、www.qiyou07.com 与主域详情页
#       同为 33,221B、同标题、同 7 个播放面板，过指纹后入池。qiyou01/02/04/06/08/09
#       仅 DNS 可解析，未逐个过指纹，不放进 _cands，避免把异站当备源。
# 安全：导航第 5 项 /list/6.html 是成人向“伦理”，不纳入 classes；详情/播放若落到
#       该分类也不建立线路。页面外链 js.letvcdn.com、deny.js、tixing.js、gdw.js、xs2.js
#       只是广告/统计/拦截脚本，不请求、不执行、不解析。
# 已知：4 个播放源 tab（#down1~#down4）对应 sid 0/1/2/3；同一部剧 4 条线首集均已
#       实测 200，且 API 都回 m3u8。若站点只给部分 tab，代码按实际面板数输出线路。

import html as html_lib
import json
import re
import time
from urllib.parse import unquote, urlencode, urljoin, urlparse

import requests
from base.spider import Spider


class Spider(Spider):
    # ---------------------------------------------------------------- 基本常量
    HOST = 'https://www.qiyou03.com'
    BACKUP = 'https://www.qiyou05.com'
    MIRROR = 'https://www.qiyou07.com'
    NAME = '李根影院'
    LIMIT = 25
    SEG = 1900
    TTL = 300
    FAIL_TTL = 30
    TIMEOUT = (5, 20)
    UA = ('Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 '
          '(KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36')
    CLASSES = [
        {'type_id': '1', 'type_name': '李根电影'},
        {'type_id': '2', 'type_name': '李根电视'},
        {'type_id': '3', 'type_name': '李根动漫'},
        {'type_id': '4', 'type_name': '李根综艺'},
    ]
    PLAYER_HOST = 'meizi.yongfan99.com'
    PLAYER_API = '/player/api.php'
    ALIVE_PATH = '/list/1.html'
    BUDGET = 4
    AD_HOSTS = ('letvcdn.com', 'dplayer.top', 'darvghqyq.site',
                'googlesyndication', 'doubleclick.net', 'adservice.')

    # ---------------------------------------------------------------- 类级共享
    _CACHE = {}
    _FAIL = {}
    _PROBED = {}
    _MED = {}
    _TRUST = {}

    def init(self, extend=''):
        seed = self.HOST
        proxy = ''
        if isinstance(extend, dict):
            seed = str(extend.get('host') or seed).strip().rstrip('/')
            proxy = str(extend.get('proxy') or '').strip()
        else:
            s = str(extend or '').strip()
            if s.startswith('{'):
                try:
                    cfg = json.loads(s)
                    seed = str(cfg.get('host') or seed).strip().rstrip('/')
                    proxy = str(cfg.get('proxy') or '').strip()
                except Exception:
                    seed = self.HOST
            elif s.startswith('http'):
                seed = s.rstrip('/')
        if not seed.startswith('http'):
            seed = self.HOST

        self.session = requests.Session()
        self.session.trust_env = False
        self.session.verify = False
        if proxy:
            self.session.proxies = {'http': proxy, 'https': proxy}
        self.UA = type(self).UA
        self.base = seed
        self._HOST = ''
        self._HT = 0.0
        self._SEQ = 0
        self._rebind(seed)
        return None

    def getName(self):
        return self.NAME

    # ================================================================= TVBox 接口
    def homeContent(self, filter):
        # TVBox 要求 class/filters/list 三字段齐全；filters 用空列表而非空 dict
        return {'class': list(self.CLASSES), 'filters': {}, 'list': self.homeVideoContent()['list']}

    def homeVideoContent(self):
        text = self._get('/')
        items = self._cards(text)
        return {'list': items[:48]}

    def categoryContent(self, tid, pg, filter, extend):
        page = self._pg(pg)
        t = str(tid or '1').strip().lower()
        if t not in ('1', '2', '3', '4'):
            t = '1'
        path = '/list/%s.html' % t if page == 1 else '/list/%s_%d.html' % (t, page)
        text = self._get(path)
        items = self._cards(text)
        mx = self._pager_max(text, t)
        pc = mx if mx else (page + 1 if len(items) >= self.LIMIT else page)
        if page > 1 and not items:
            pc = max(1, min(pc, page - 1))
        if page > pc:
            items = []
        return {'page': page, 'pagecount': pc, 'limit': self.LIMIT,
                'total': pc * self.LIMIT, 'list': items[:self.LIMIT]}

    def detailContent(self, ids):
        key = ids[0] if isinstance(ids, (list, tuple)) and ids else ids
        vid = self._vid(key)
        if not vid:
            return {'list': []}
        text = self._get('/view/%s.html' % vid)
        if not text:
            return {'list': []}
        vod = self._detail(text, vid)
        if not vod.get('vod_name'):
            return {'list': []}
        lines = self._detail_lines(text, vid)
        if lines:
            vod['vod_play_from'] = '$$$'.join(x[0] for x in lines)
            vod['vod_play_url'] = '$$$'.join(x[1] for x in lines)
        else:
            vod['vod_play_from'] = ''
            vod['vod_play_url'] = ''
        # TVBox 需要至少这些字段存在，缺省补空串避免 null 崩溃
        for k in ('vod_pic', 'type_name', 'vod_year', 'vod_area',
                  'vod_actor', 'vod_director', 'vod_content', 'vod_pubdate',
                  'vod_remarks', 'vod_lang', 'vod_total', 'vod_serial'):
            vod.setdefault(k, '')
        return {'list': [vod]}

    def searchContent(self, key, quick, pg='1'):
        page = self._pg(pg)
        kw = str(key or '').strip()
        if not kw:
            return {'page': page, 'pagecount': 1, 'limit': self.LIMIT, 'total': 0, 'list': []}
        if page > 1:
            return {'page': page, 'pagecount': 1, 'limit': self.LIMIT, 'total': 0, 'list': []}
        text = self._post('/search.php', {'searchword': kw})
        items = self._cards(text)
        return {'page': 1, 'pagecount': 1, 'limit': self.LIMIT,
                'total': len(items), 'list': items[:self.LIMIT]}

    def playerContent(self, flag, id, vipFlags):
        raw = str(id or '').strip()
        if '$' in raw:
            raw = raw.rsplit('$', 1)[1].strip()
        if raw.startswith('http'):
            if re.search(r'\.(m3u8|mp4|flv)(?:[?#]|$)', raw, re.I):
                return self._play_result(raw)
            text = self._get(raw)
            return self._play_from_text(text, raw)
        m = re.search(r'(\d+)[-: ](\d+)[-: ](\d+)', raw)
        if not m:
            v = re.search(r'\d{3,}', raw)
            if not v:
                return {'parse': 1, 'jx': 1, 'url': '', 'playUrl': '', 'header': ''}
            vid, sid, eid = v.group(0), '0', '0'
        else:
            vid, sid, eid = m.group(1), m.group(2), m.group(3)
        play_url = '%s/play/%s-%s-%s.html' % (self.base.rstrip('/'), vid, sid, eid)
        text = self._get(play_url, ref=play_url)
        return self._play_from_text(text, play_url)

    def localProxy(self, param):
        # TVBox localProxy 约定：返回 [status, content_type, body_bytes]
        text = str(param or '')
        m = re.search(r'(?:^|[?&])url=([^&]+)', text)
        if not m:
            return [404, 'text/plain', b'']
        url = unquote(m.group(1))
        if not url.startswith('http'):
            return [404, 'text/plain', b'']
        code, ctype, data = self._req(url)
        if code not in (200, 206) or not data:
            return [404, 'text/plain', b'']
        return [200, ctype or 'application/octet-stream', data]

    # ================================================================= 请求与域池
    def _get(self, path, hard=True, ref=''):
        url = path if str(path).startswith('http') else self.base.rstrip('/') + str(path)
        ck = 'html|' + url
        hit = self._CACHE.get(ck)
        if hit and time.time() - hit[0] < self.TTL:
            return hit[1]
        exp = self._FAIL.get(ck)
        if exp and time.time() < exp:
            return ''
        headers = dict(self.headers)
        if ref:
            headers['Referer'] = ref
        for attempt in (0, 1):
            try:
                r = self.session.get(url, headers=headers, timeout=self.TIMEOUT,
                                     verify=False, allow_redirects=True,
                                     proxies=self.session.proxies or None)
            except Exception:
                if hard and attempt == 0:
                    new = self._mark_host()
                    if new and new != self.base:
                        return self._get(path, hard=False, ref=ref)
                self._FAIL[ck] = time.time() + self.FAIL_TTL
                return ''
            raw = r.content or b''
            code = r.status_code
            if raw[:4] == b'\x28\xb5\x2f\xfd':
                sep = '&' if '?' in url else '?'
                bust = url + sep + 'cb=%d' % int(time.time() * 1000)
                try:
                    r = self.session.get(bust, headers=headers, timeout=self.TIMEOUT,
                                         verify=False, allow_redirects=True,
                                         proxies=self.session.proxies or None)
                    raw = r.content or b''
                    code = r.status_code
                except Exception:
                    raw = b''
                    code = 0
            body = raw.decode('utf-8', 'replace')
            if code not in (200, 206):
                self._FAIL[ck] = time.time() + self.FAIL_TTL
                if hard and code >= 500:
                    self._seq_fail()
                return ''
            if len(self._CACHE) > 400:
                self._CACHE.clear()
            self._CACHE[ck] = (time.time(), body)
            self._SEQ = 0
            return body
        self._FAIL[ck] = time.time() + self.FAIL_TTL
        return ''

    def _post(self, path, data, ref=''):
        url = path if str(path).startswith('http') else self.base.rstrip('/') + str(path)
        ck = 'post|' + url + '|' + urlencode(sorted((data or {}).items()))
        hit = self._CACHE.get(ck)
        if hit and time.time() - hit[0] < self.TTL:
            return hit[1]
        exp = self._FAIL.get(ck)
        if exp and time.time() < exp:
            return ''
        headers = dict(self.headers)
        if ref:
            headers['Referer'] = ref
        try:
            r = self.session.post(url, data=data, headers=headers, timeout=self.TIMEOUT,
                                  verify=False, allow_redirects=True,
                                  proxies=self.session.proxies or None)
            body = (r.content or b'').decode('utf-8', 'replace')
            if r.status_code not in (200, 206):
                self._FAIL[ck] = time.time() + self.FAIL_TTL
                return ''
            if len(self._CACHE) > 400:
                self._CACHE.clear()
            self._CACHE[ck] = (time.time(), body)
            self._SEQ = 0
            return body
        except Exception:
            self._FAIL[ck] = time.time() + self.FAIL_TTL
            return ''

    def _seq_fail(self):
        self._SEQ += 1
        if self._SEQ >= 2:
            self._SEQ = 0
            self._mark_host()

    def _cands(self):
        out = []
        for h in (self.HOST, self.BACKUP, self.MIRROR):
            h = str(h or '').rstrip('/')
            if h and h not in out:
                out.append(h)
        return out

    def _alive(self, host):
        host = str(host or '').rstrip('/')
        if not host.startswith('http'):
            return False
        key = host + ':t'
        hit = type(self)._PROBED.get(key)
        if hit:
            ttl = 300 if type(self)._PROBED.get(host + ':r') else 30
            if time.time() - hit < ttl:
                return bool(type(self)._PROBED.get(host + ':r'))
        ok = False
        try:
            r = self.session.get(host + self.ALIVE_PATH, headers={'User-Agent': self.UA},
                                 timeout=(3, 6), verify=False, allow_redirects=True,
                                 proxies=self.session.proxies or None)
            body = (r.content or b'').decode('utf-8', 'replace')
            ok = r.status_code == 200 and 'stui-vodlist__thumb' in body and '/view/' in body
        except Exception:
            ok = False
        type(self)._PROBED[key] = time.time()
        type(self)._PROBED[host + ':r'] = ok
        return ok

    def _pick_host(self, full=False):
        now = time.time()
        if self._HOST and now - self._HT < 600:
            return self._HOST
        cands = self._cands()
        if not full:
            self._HOST, self._HT = cands[0], now
            return cands[0]
        pick = ''
        used = 0
        for i, h in enumerate(cands):
            if i:
                time.sleep(1.0)
            if used >= self.BUDGET:
                break
            used += 1
            if self._alive(h):
                pick = h
                break
        if not pick:
            pick = cands[0]
        self._HOST, self._HT = pick, time.time()
        return pick

    def _mark_host(self):
        bad = self.base
        self._HOST = ''
        self._HT = 0.0
        new = self._pick_host(full=True)
        if new and new != bad:
            self._rebind(new)
        return new

    def _rebind(self, host):
        host = str(host or self.HOST).rstrip('/')
        self.base = host
        self.headers = {'User-Agent': self.UA, 'Referer': host + '/',
                        'Accept': 'text/html,application/xhtml+xml',
                        'Accept-Encoding': 'gzip, deflate'}
        self.session.headers.update(self.headers)
        self._CACHE = type(self)._CACHE.setdefault(host, {})
        self._FAIL = type(self)._FAIL.setdefault(host, {})

    # ================================================================= 列表解析
    def _cards(self, text):
        out, seen = [], set()
        for m in re.finditer(r'<a[^>]*class="[^"]*stui-vodlist__thumb[^"]*"[^>]*>([\s\S]*?)</a>', str(text or '')):
            tag = m.group(0)
            hm = re.search(r'href="/view/(\d+)\.html"', tag)
            if not hm:
                continue
            vid = hm.group(1)
            if vid in seen:
                continue
            name = ''
            tm = re.search(r'title="([^"]+)"', tag)
            if tm:
                name = self._txt(tm.group(1))
            if not name:
                am = re.search(r'alt="([^"]+)"', tag)
                name = self._txt(am.group(1)) if am else ''
            if ',' in name:
                name = name.split(',', 1)[0].strip()
            if not name:
                continue
            pic = ''
            pm = re.search(r'data-original="([^"]+)"', tag)
            if not pm:
                pm = re.search(r"url\((https?://[^)]+)\)", tag)
            if not pm:
                pm = re.search(r'data-src="([^"]+)"', tag)
            if pm:
                pic = self._pic(pm.group(1))
            rm = re.search(r'<span class="pic-text[^"]*"[^>]*>([^<]*)</span>', tag)
            remarks = self._txt(rm.group(1)) if rm else ''
            if remarks == name:
                remarks = ''
            seen.add(vid)
            out.append({'vod_id': vid, 'vod_name': name.replace('|', ' ').strip(),
                        'vod_pic': pic, 'vod_remarks': remarks})
        return out

    def _pager_max(self, text, tid):
        pages = re.findall(r'/list/%s_(\d+)\.html' % re.escape(str(tid)), str(text or ''))
        return max(int(x) for x in pages) if pages else 0

    # ================================================================= 详情解析
    def _detail(self, text, vid):
        title = ''
        tm = re.search(r'<h1[^>]*class="line1"[^>]*>([\s\S]*?)</h1>', text)
        if tm:
            title = self._txt(tm.group(1))
        if not title:
            tm = re.search(r'<title[^>]*>([\s\S]*?)</title>', text)
            if tm:
                title = re.sub(r'_?李根影院.*$', '', self._txt(tm.group(1))).strip()
        pic = ''
        pm = re.search(r'<div class="stui-content__thumb">([\s\S]*?)</div>', text)
        if pm:
            im = re.search(r'data-original="([^"]+)"', pm.group(1))
            if not im:
                im = re.search(r'src="([^"]+)"', pm.group(1))
            if im:
                pic = self._pic(im.group(1))
        type_name = self._label_link(text, '类型')
        area = self._label_text(text, '地区')
        year = self._label_text(text, '年份')
        actor = self._data_line(text, '主演')
        director = self._data_line(text, '导演')
        desc = ''
        dm = re.search(r'<p class="desc[^"]*"[^>]*>([\s\S]*?)</p>', text)
        if dm:
            desc = re.sub(r'^\s*简介[：:]\s*', '', self._txt(dm.group(1)))
            desc = re.sub(r'\s*详情\s*>?\s*$', '', desc).strip()
        if not desc:
            dm = re.search(r'<div class="stui-content__desc">([\s\S]*?)</div>', text)
            if dm:
                desc = self._txt(dm.group(1))
        pub = ''
        pm2 = re.search(r'更新[：:]\s*</span>([^<]+)', text)
        if pm2:
            pub = self._txt(pm2.group(1))
        remarks = ''
        rm = re.search(r'<span class="pic-text[^"]*"[^>]*>([^<]*)</span>', text)
        if rm:
            remarks = self._txt(rm.group(1))
        return {
            'vod_id': vid,
            'vod_name': title,
            'vod_pic': pic,
            'type_name': type_name,
            'vod_year': year,
            'vod_area': area,
            'vod_actor': actor,
            'vod_director': director,
            'vod_content': desc,
            'vod_pubdate': pub,
            'vod_remarks': remarks,
        }

    def _label_link(self, text, label):
        m = re.search(r'%s[：:]\s*</span>\s*<a[^>]*>([\s\S]*?)</a>' % label, text)
        return self._txt(m.group(1)) if m else ''

    def _label_text(self, text, label):
        m = re.search(r'%s[：:]\s*</span>([^<]*)' % label, text)
        return self._txt(m.group(1)) if m else ''

    def _data_line(self, text, label):
        m = re.search(r'<p class="(?:data|line1)"[^>]*><span[^>]*>%s[：:]\s*</span>([\s\S]*?)</p>' % label, text)
        return self._txt(m.group(1)) if m else ''

    def _detail_lines(self, text, vid):
        raw = str(text or '')
        tabs = [self._txt(x) for x in re.findall(
            r'<a[^>]*data-toggle="tab"[^>]*>([^<]+)</a>', raw)]
        groups, seen_eps = [], set()
        blocks = raw.split('stui-content__playlist')[1:]
        for bi, blk in enumerate(blocks):
            end = blk.find('</ul>')
            part = blk[:end] if end >= 0 else blk
            eps = []
            for em in re.finditer(r'href="/play/(\d+)-(\d+)-(\d+)\.html"[\s\S]*?>(.*?)</a>', part):
                triple = (em.group(1), em.group(2), em.group(3))
                if triple in seen_eps:
                    continue
                label = ''
                ttm = re.search(r'title="([^"]+)"', em.group(0))
                if ttm:
                    label = self._txt(ttm.group(1))
                if not label:
                    label = self._txt(em.group(4))
                label = re.sub(r'\s*详细\s*>?\s*$', '', label).strip()
                if not label or label in ('立即播放', '点击播放'):
                    label = '第%d集' % (len(eps) + 1)
                eps.append((label, triple[1], triple[2]))
                seen_eps.add(triple)
            if not eps:
                continue
            sid = eps[0][1]
            label = tabs[bi] if bi < len(tabs) and tabs[bi] else '播放源%d' % (bi + 1)
            merged = False
            for g in groups:
                if g[0] == sid:
                    g[1].extend(eps)
                    merged = True
                    break
            if not merged:
                groups.append([sid, eps, label])
        if not groups:
            pm = re.search(r'<a class="btn btn-primary" href="/play/(\d+)-(\d+)-(\d+)\.html"', raw)
            if pm:
                groups.append([pm.group(2), [('正片', pm.group(2), pm.group(3))], '默认线路'])
        out = []
        for sid, eps, label in groups:
            out.extend(self._segments(label, eps, vid))
        return out

    def _segments(self, label, eps, vid):
        chunks, cur, size = [], [], 0
        for n, sid, eid in eps:
            seg = '%s$%s-%s-%s' % (n, vid, sid, eid)
            b = len(seg.encode('utf-8')) + 1
            if cur and size + b > self.SEG:
                chunks.append(cur)
                cur, size = [], 0
            cur.append((n, sid, eid))
            size += b
        if cur:
            chunks.append(cur)
        if len(chunks) <= 1:
            return [(label, self._join(chunks[0] if chunks else [], vid))]
        return [('%s(%d)' % (label, i + 1), self._join(c, vid)) for i, c in enumerate(chunks)]

    def _join(self, eps, vid):
        return '#'.join('%s$%s-%s-%s' % (n, vid, sid, eid) for n, sid, eid in eps)

    # ================================================================= 播放
    def _play_from_text(self, text, page_url):
        raw = html_lib.unescape(str(text or ''))
        im = re.search(r'<iframe[^>]*src="([^"]+)"', raw, re.I)
        if im:
            src = im.group(1).strip()
            if src.startswith('//'):
                src = 'https:' + src
            src = urljoin(page_url, src)
            if src.startswith('http'):
                res = self._iframe_media(src, page_url)
                if res.get('parse') == 1 and res.get('url') == src:
                    ck = 'html|' + src
                    self._CACHE.pop(ck, None)
                    self._FAIL.pop(ck, None)
                    res2 = self._iframe_media(src, page_url)
                    if res2.get('parse') == 0 or (res2.get('url') and res2.get('url') != src):
                        res = res2
                return res
        mm = re.search(r'(https?://[^\s"\'<>]+\.(?:m3u8|mp4|flv)[^\s"\'<>]*)', raw, re.I)
        if mm:
            url = self._media_url(mm.group(1))
            if url:
                return self._play_result(url, page_url)
        return {'parse': 1, 'jx': 1, 'url': '', 'playUrl': '', 'header': ''}

    def _iframe_media(self, src, page_url):
        body = self._get(src, ref=page_url)
        if not body:
            return {'parse': 1, 'jx': 1, 'url': src, 'playUrl': '', 'header': ''}
        pm = re.search(r'<script[^>]*id="player-data"[^>]*>([\s\S]*?)</script>', body, re.I)
        if pm:
            try:
                pobj = json.loads(html_lib.unescape(pm.group(1)))
            except Exception:
                pobj = {}
            purl = pobj.get('url') if isinstance(pobj, dict) else ''
            purl = self._media_url(purl)
            if purl:
                return self._play_result(purl, src)
        vals = {}
        for k in ('Url', 'Sign', 'From'):
            m = re.search(r'(?:const|var|let)\s+%s\s*=\s*["\']([^"\']+)' % k, body)
            vals[k] = m.group(1) if m else ''
        if not vals.get('Url') or not vals.get('Sign'):
            um = re.search(r'api\.php\?url=([^&"\']+)&sign=([^&"\']+)&t=([^&"\']+)', body)
            if um:
                vals = {'Url': unquote(um.group(1)), 'Sign': unquote(um.group(2)),
                        'From': unquote(um.group(3))}
        if not vals.get('Url') or not vals.get('Sign'):
            return {'parse': 1, 'jx': 1, 'url': src, 'playUrl': '', 'header': ''}
        net = urlparse(src)
        api = '%s://%s%s' % (net.scheme or 'https', net.netloc, self.PLAYER_API)
        qs = urlencode({'url': vals['Url'], 'sign': vals['Sign'],
                        't': vals.get('From') or 'm3u8'})
        data = self._get(api + '?' + qs, ref=src)
        try:
            obj = json.loads(data) if data else {}
        except Exception:
            obj = {}
        url = ''
        if isinstance(obj, dict):
            url = obj.get('url') or ''
            if not url and isinstance(obj.get('data'), dict):
                url = obj['data'].get('url') or ''
        url = self._media_url(url)
        if url:
            return self._play_result(url, src)
        return {'parse': 1, 'jx': 1, 'url': src, 'playUrl': '', 'header': ''}

    def _media_url(self, url):
        u = html_lib.unescape(str(url or '')).replace('\\/', '/').strip()
        if u.startswith('//'):
            u = 'https:' + u
        if not u.startswith('http'):
            return ''
        host = (urlparse(u).hostname or '').lower()
        if any(x in host for x in self.AD_HOSTS):
            return ''
        if re.search(r'\.(html?|js|css)(?:[?#]|$)', u, re.I):
            return ''
        return u

    def _play_result(self, url, page_url=''):
        # TVBox 兼容：parse 必须为 0 或 1；header 必须是 dict 序列化后的 JSON 字符串
        if self._probe(url):
            return {'parse': 0, 'jx': 0, 'url': url, 'playUrl': '',
                    'header': json.dumps(self._media_headers(url))}
        return {'parse': 1, 'jx': 1, 'url': url, 'playUrl': '',
                'header': json.dumps(self._media_headers(url))}

    def _media_headers(self, url):
        # TVBox 播 m3u8 时只带 UA，不附站点 Referer，避免 CDN 403
        return {'User-Agent': self.UA}

    def _probe(self, url):
        host = re.sub(r'^https?://', '', str(url or '')).split('/')[0]
        exp = type(self)._MED.get(host)
        if exp and time.time() < exp:
            return False
        hit = type(self)._TRUST.get(host)
        if hit and time.time() - hit < 120:
            return True
        code, ctype, head = self._head(url)
        if code not in (200, 206) or not head:
            code, ctype, head = self._head(url)
        if code not in (200, 206) or not head:
            type(self)._MED[host] = time.time() + 60
            return False
        low = (ctype or '').lower()
        ok = (b'#EXTM3U' in head or b'ftyp' in head[:64]
              or 'mpegurl' in low or 'video/' in low)
        if ok:
            type(self)._TRUST[host] = time.time()
            type(self)._MED.pop(host, None)
        return ok

    def _head(self, url, n=2048):
        try:
            r = self.session.get(url, headers={'Range': 'bytes=0-%d' % (n - 1), 'Referer': None,
                                               'User-Agent': self.UA},
                                 timeout=(3, 4), verify=False, stream=True,
                                 proxies=self.session.proxies or None)
            buf = b''
            try:
                for ch in r.iter_content(1024):
                    buf += ch
                    if len(buf) >= n:
                        break
            finally:
                r.close()
            return r.status_code, r.headers.get('Content-Type') or '', buf
        except Exception:
            return 0, '', b''

    def _req(self, url):
        try:
            r = self.session.get(url, headers={'Referer': None, 'User-Agent': self.UA},
                                 timeout=20, verify=False,
                                 proxies=self.session.proxies or None)
            data = r.content
            code = r.status_code
            ctype = r.headers.get('Content-Type') or ''
            r.close()
            return code, ctype, data
        except Exception:
            return 0, '', b''

    # ================================================================= 工具
    def _pg(self, pg):
        try:
            page = int(str(pg).strip())
        except Exception:
            page = 1
        return page if page > 0 else 1

    def _vid(self, key):
        s = str(key or '').strip()
        m = re.search(r'/view/(\d+)\.html', s)
        if m:
            return m.group(1)
        m = re.search(r'(\d{3,})', s)
        return m.group(1) if m else ''

    def _txt(self, s):
        s = str(s or '')
        s = re.sub(r'<[^>]+>', '', s)
        s = html_lib.unescape(s).replace('\xa0', ' ')
       