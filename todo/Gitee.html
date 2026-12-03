<!DOCTYPE html>
<!-- Gitee 仓库管理 · Web 版（含仓库列表管理） -->
<html lang="zh-CN" data-theme="light">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gitee 仓库管理</title>
<style>
  :root {
    --bg: #ffffff; --fg: #222222; --meta: #888888; --border: #e0e0e0;
    --accent: #c71d23; --accent-fg: #ffffff; --panel: #f7f7f7;
    --danger: #e53935; --input-bg: #ffffff; --hover: #f0f0f0;
  }
  [data-theme="dark"] {
    --bg: #1e1e1e; --fg: #d4d4d4; --meta: #aaaaaa; --border: #333333;
    --accent: #ff6b6b; --accent-fg: #1e1e1e; --panel: #2a2a2a;
    --danger: #ff6b6b; --input-bg: #2a2a2a; --hover: #333333;
  }
  * { box-sizing: border-box; }
  html, body { height: 100%; }
  body {
    margin: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
    "Helvetica Neue", Arial, "PingFang SC", "Microsoft YaHei", sans-serif;
    background: var(--bg); color: var(--fg); transition: background 0.2s, color 0.2s;
  }
  header {
    position: sticky; top: 0; z-index: 10; display: flex; align-items: center; gap: 8px;
    padding: 12px 16px; background: var(--panel); border-bottom: 1px solid var(--border);
  }
  header h1 { font-size: 16px; margin: 0; flex: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  button {
    font: inherit; cursor: pointer; padding: 6px 12px; border-radius: 6px;
    border: 1px solid var(--border); background: var(--input-bg); color: var(--fg);
    transition: background 0.15s, filter 0.15s; white-space: nowrap;
  }
  button:hover { background: var(--hover); }
  button.primary { background: var(--accent); color: var(--accent-fg); border-color: var(--accent); }
  button.primary:hover { filter: brightness(1.1); }
  button.danger { color: var(--danger); border-color: var(--danger); }
  main { padding: 16px; max-width: 960px; margin: 0 auto; }
  .breadcrumb { font-size: 13px; color: var(--meta); margin-bottom: 12px; word-break: break-all; }
  .breadcrumb a { color: var(--accent); text-decoration: none; cursor: pointer; }
  .list { border: 1px solid var(--border); border-radius: 8px; overflow: hidden; }
  .item { display: flex; align-items: center; gap: 12px; padding: 10px 14px; border-bottom: 1px solid var(--border); }
  .item:last-child { border-bottom: none; }
  .item:hover { background: var(--hover); }
  .item .icon { width: 20px; text-align: center; }
  .item .name { flex: 1; word-break: break-all; cursor: pointer; }
  .item .meta { font-size: 12px; color: var(--meta); white-space: nowrap; }
  .item .actions { display: flex; gap: 6px; }
  .item .actions button { padding: 4px 8px; font-size: 12px; }
  .toolbar { display: flex; gap: 8px; margin: 12px 0; flex-wrap: wrap; }
  .overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.5); display: none; align-items: center; justify-content: center; z-index: 100; padding: 16px; }
  .overlay.show { display: flex; }
  .modal { background: var(--bg); border-radius: 10px; max-width: 640px; width: 100%; max-height: 90vh; display: flex; flex-direction: column; border: 1px solid var(--border); box-shadow: 0 10px 40px rgba(0,0,0,0.3); }
  .modal header { position: static; background: transparent; border-bottom: 1px solid var(--border); padding: 14px 16px; }
  .modal header h2 { font-size: 15px; margin: 0; flex: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .modal .header-right { display: flex; gap: 6px; align-items: center; flex-shrink: 0; }
  .modal .body { padding: 16px; overflow: auto; flex: 1; }
  .modal .footer { padding: 12px 16px; border-top: 1px solid var(--border); display: flex; justify-content: flex-end; gap: 8px; }
  input[type="text"], input[type="password"], textarea, select {
    width: 100%; padding: 8px 10px; border: 1px solid var(--border); border-radius: 6px;
    background: var(--input-bg); color: var(--fg); font: inherit; outline: none;
  }
  input:focus, textarea:focus, select:focus { border-color: var(--accent); }
  textarea { resize: vertical; min-height: 260px; font-family: "SF Mono", Consolas, "Courier New", monospace; font-size: 13px; line-height: 1.5; }
  label { display: block; font-size: 13px; color: var(--meta); margin-bottom: 4px; margin-top: 12px; }
  label:first-child { margin-top: 0; }
  .toast { position: fixed; bottom: 24px; left: 50%; transform: translateX(-50%); background: var(--fg); color: var(--bg); padding: 10px 18px; border-radius: 20px; font-size: 14px; opacity: 0; transition: opacity 0.2s, bottom 0.2s; pointer-events: none; z-index: 1000; max-width: 80vw; text-align: center; }
  .toast.show { opacity: 1; bottom: 32px; }
  .empty { text-align: center; color: var(--meta); padding: 40px 16px; font-size: 14px; line-height: 1.7; }
  .release-card { border: 1px solid var(--border); border-radius: 8px; padding: 12px 14px; margin-bottom: 10px; }
  .release-card h3 { margin: 0 0 4px; font-size: 14px; word-break: break-all; }
  .release-card .sub { font-size: 12px; color: var(--meta); margin-bottom: 8px; }
  .release-card .rbody { font-size: 13px; white-space: pre-wrap; margin-bottom: 8px; }
  .release-card .actions { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 8px; }
  .attach-item { display: flex; align-items: center; gap: 8px; padding: 8px 0; border-bottom: 1px solid var(--border); }
  .attach-item:last-child { border-bottom: none; }
  .attach-item .aname { flex: 1; word-break: break-all; font-size: 13px; }
  .attach-item .asize { font-size: 12px; color: var(--meta); white-space: nowrap; }
  .theme-select { padding: 4px 8px; font-size: 13px; width: auto; }
  .hint { font-size: 12px; color: var(--meta); margin-top: 6px; line-height: 1.5; }

  /* ============ README / 预览渲染样式 ============ */
  .readme-box {
    margin-top: 20px; border: 1px solid var(--border); border-radius: 8px;
    padding: 16px 20px; overflow: auto; word-break: break-word;
    line-height: 1.7; font-size: 14px;
  }
  .readme-box.readme-loading { color: var(--meta); font-size: 13px; text-align: center; padding: 20px; line-height: 1.7; }
  .readme-box h1, .readme-box h2, .readme-box h3, .readme-box h4, .readme-box h5, .readme-box h6 {
    margin: 1.2em 0 0.6em; line-height: 1.3; font-weight: 600;
  }
  .readme-box > :first-child { margin-top: 0; }
  .readme-box h1 { font-size: 1.7em; border-bottom: 1px solid var(--border); padding-bottom: 0.3em; }
  .readme-box h2 { font-size: 1.4em; border-bottom: 1px solid var(--border); padding-bottom: 0.3em; }
  .readme-box h3 { font-size: 1.2em; }
  .readme-box h4 { font-size: 1.05em; }
  .readme-box h5, .readme-box h6 { font-size: 1em; color: var(--meta); }
  .readme-box p { margin: 0.7em 0; }
  .readme-box ul, .readme-box ol { padding-left: 1.8em; margin: 0.7em 0; }
  .readme-box li { margin: 0.3em 0; }
  .readme-box code {
    background: var(--panel); padding: 2px 6px; border-radius: 4px;
    font-family: "SF Mono", Consolas, "Courier New", monospace; font-size: 0.9em; color: var(--fg);
  }
  .readme-box pre {
    background: var(--panel); border-radius: 6px; padding: 12px 14px;
    overflow-x: auto; margin: 1em 0; line-height: 1.5; border: 1px solid var(--border);
  }
  .readme-box pre code { background: transparent; padding: 0; font-size: 0.88em; }
  .readme-box blockquote {
    margin: 1em 0; padding: 0.4em 1em; border-left: 4px solid var(--accent);
    color: var(--meta); background: var(--panel); border-radius: 0 4px 4px 0;
  }
  .readme-box blockquote p { margin: 0.3em 0; }
  .readme-box a { color: var(--accent); text-decoration: none; }
  .readme-box a:hover { text-decoration: underline; }
  .readme-box img { max-width: 100%; height: auto; border-radius: 4px; margin: 0.5em 0; }
  .readme-box table { border-collapse: collapse; margin: 1em 0; max-width: 100%; display: block; overflow-x: auto; }
  .readme-box th, .readme-box td { border: 1px solid var(--border); padding: 6px 10px; text-align: left; }
  .readme-box th { background: var(--panel); font-weight: 600; }
  .readme-box hr { border: none; border-top: 1px solid var(--border); margin: 1.5em 0; }

  /* 代码 / 数据预览 */
  .code-preview {
    margin: 0; padding: 14px; background: var(--panel); border: 1px solid var(--border);
    border-radius: 6px; overflow: auto; max-height: 65vh;
    font-family: "SF Mono", Consolas, "Courier New", monospace;
    font-size: 13px; line-height: 1.6; white-space: pre;
  }
  .data-table-wrap { overflow: auto; max-height: 65vh; border: 1px solid var(--border); border-radius: 6px; }
  .data-table-wrap table { border-collapse: collapse; min-width: 100%; font-size: 13px; }
  .data-table-wrap th, .data-table-wrap td { border: 1px solid var(--border); padding: 6px 10px; text-align: left; white-space: nowrap; }
  .data-table-wrap th { background: var(--panel); position: sticky; top: 0; font-weight: 600; }
  .img-preview { text-align: center; padding: 8px; }
  .img-preview img { max-width: 100%; height: auto; border-radius: 4px; }
</style>
</head>
<body>
<header>
  <h1 id="title">Gitee 仓库管理</h1>
  <button id="btnBack" style="display:none" title="返回仓库列表">← 仓库列表</button>
  <button id="btnReleases" style="display:none">Releases</button>
  <select id="themeSelect" class="theme-select" title="外观">
    <option value="auto">跟随系统</option>
    <option value="light">浅色</option>
    <option value="dark">深色</option>
  </select>
  <button id="btnLogout" style="display:none">退出</button>
</header>
<main id="main"><div class="empty">正在加载…</div></main>
<div id="toast" class="toast"></div>
<script>
(function () {
  'use strict';
  const API = 'https://gitee.com/api/v5';
  const state = { token: localStorage.getItem('gitee_token') || '', user: null, repos: [], repo: null, path: '', items: [] };
  let contentsReqId = 0;

  // ============ 工具 ============
  function el(tag, attrs, ...children) {
    const e = document.createElement(tag);
    if (attrs) for (const [k, v] of Object.entries(attrs)) {
      if (v == null || v === false) continue;
      if (k === 'class') e.className = v;
      else if (k === 'style') e.style.cssText = v;
      else if (k.startsWith('on') && typeof v === 'function') e.addEventListener(k.slice(2).toLowerCase(), v);
      else e.setAttribute(k, v);
    }
    for (const c of children) { if (c == null || c === false) continue; e.append(c instanceof Node ? c : document.createTextNode(String(c))); }
    return e;
  }
  const $ = (s) => document.querySelector(s);
  let toastTimer;
  function toast(msg) { const t = $('#toast'); t.textContent = msg; t.classList.add('show'); clearTimeout(toastTimer); toastTimer = setTimeout(() => t.classList.remove('show'), 2800); }

  function formatSize(n) { if (n == null) return ''; if (n < 1024) return n + ' B'; if (n < 1024*1024) return (n/1024).toFixed(1) + ' KB'; return (n/1024/1024).toFixed(2) + ' MB'; }
  const TEXT_EXTS = new Set(['txt','md','markdown','json','xml','yaml','yml','html','htm','css','scss','less','js','mjs','cjs','ts','jsx','tsx','vue','kt','java','py','go','rs','c','cc','cpp','h','hpp','cs','php','rb','pl','lua','r','swift','dart','gradle','properties','gitignore','gitattributes','editorconfig','cfg','ini','conf','toml','env','sh','bash','zsh','bat','ps1','sql','log','csv','tsv']);
  function looksLikeText(name) { if (name.startsWith('.')) return true; const ext = name.split('.').pop().toLowerCase(); return TEXT_EXTS.has(ext); }
  const IMG_EXTS = new Set(['png','jpg','jpeg','gif','svg','webp','bmp','ico']);
  function looksLikeImage(name) { const ext = name.split('.').pop().toLowerCase(); return IMG_EXTS.has(ext); }

  function b64Encode(str) { const bytes = new TextEncoder().encode(str); let bin = ''; for (const b of bytes) bin += String.fromCharCode(b); return btoa(bin); }
  function b64Decode(str) { const bin = atob(str.replace(/\s/g, '')); const bytes = new Uint8Array(bin.length); for (let i = 0; i < bin.length; i++) bytes[i] = bin.charCodeAt(i); return new TextDecoder().decode(bytes); }

  function encPath(p) { return p.split('/').map(encodeURIComponent).join('/'); }
  function tq(path) { const sep = path.includes('?') ? '&' : '?'; return `${path}${sep}access_token=${encodeURIComponent(state.token)}`; }

  // ★ 缓存穿透
  function cacheBust(url) {
    const sep = url.includes('?') ? '&' : '?';
    return `${url}${sep}_t=${Date.now()}_${Math.random().toString(36).slice(2, 8)}`;
  }

  async function api(path, options = {}) {
    const baseUrl = path.startsWith('http') ? path : API + path;
    const method = (options.method || 'GET').toUpperCase();
    let url = baseUrl;
    let opts = options;
    if (method === 'GET') {
      url = cacheBust(baseUrl);
      opts = { ...options, cache: 'no-store' };
    }
    const res = await fetch(url, opts);
    if (res.status === 404) {
      const ct = res.headers.get('content-type') || '';
      const err = new Error(ct.includes('text/html') ? 'Gitee 404：路径或仓库不存在' : 'Gitee 404：请求的资源不存在');
      err.status = 404; throw err;
    }
    if (res.status === 401) { const e = new Error('令牌无效或已过期'); e.status = 401; throw e; }
    if (!res.ok) {
      let msg = `HTTP ${res.status}`;
      try { const txt = await res.text(); try { const d = JSON.parse(txt); msg += '：' + (d.message || d.error || JSON.stringify(d)); } catch { msg += '：' + txt.slice(0,200); } } catch {}
      const e = new Error(msg); e.status = res.status; throw e;
    }
    const ct = res.headers.get('content-type') || '';
    if (ct.includes('application/json')) return res.json();
    return res;
  }

  function contentsUrl(path, withRef = true) {
    const { owner, name, default_branch } = state.repo;
    const p = path ? '/' + encPath(path) : '';
    const ref = withRef ? `?ref=${encodeURIComponent(default_branch || 'master')}` : '';
    return tq(`/repos/${owner}/${name}/contents${p}${ref}`);
  }

  function setHeaderMode(mode) {
    $('#btnBack').style.display = mode === 'repo' ? '' : 'none';
    $('#btnReleases').style.display = mode === 'repo' ? '' : 'none';
    $('#btnLogout').style.display = mode === 'repoList' ? '' : 'none';
  }

  // ============ 主题 ============
  function initTheme() {
    const sel = $('#themeSelect'), saved = localStorage.getItem('theme') || 'auto';
    sel.value = saved; applyTheme(saved);
    sel.addEventListener('change', () => { localStorage.setItem('theme', sel.value); applyTheme(sel.value); });
    const mq = window.matchMedia('(prefers-color-scheme: dark)');
    const h = () => { if ((localStorage.getItem('theme')||'auto')==='auto') applyTheme('auto'); };
    if (mq.addEventListener) mq.addEventListener('change', h); else if (mq.addListener) mq.addListener(h);
  }
  function applyTheme(mode) { let r = mode; if (mode==='auto') r = window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light'; document.documentElement.dataset.theme = r; }

  // ============ 通用模态框 ============
  function showModal({ title, wide = false, build, buttons = [], headerButtons = [], closable = true }) {
    const overlay = el('div', { class: 'overlay show' });
    const modal = el('div', { class: 'modal', style: wide ? 'max-width: 860px;' : '' });
    function close() { overlay.remove(); }

    const headerRight = el('div', { class: 'header-right' });
    function applyHeaderButtons(btns) {
      headerRight.innerHTML = '';
      for (const b of btns) {
        headerRight.append(el('button', {
          class: b.class || '',
          onclick: () => (b.onClick ? b.onClick(close) : close()),
        }, b.label));
      }
      if (closable) headerRight.append(el('button', { onclick: close, title: '关闭' }, '✕'));
    }
    applyHeaderButtons(headerButtons);

    const header = el('header', {}, el('h2', {}, title), headerRight);
    const bodyEl = el('div', { class: 'body' });
    if (build) build(bodyEl, close);
    const footer = el('div', { class: 'footer' });
    for (const b of buttons) footer.append(el('button', {
      class: b.class || '',
      onclick: () => (b.onClick ? b.onClick(close) : close()),
    }, b.label));
    modal.append(header, bodyEl);
    if (buttons.length) modal.append(footer);
    overlay.append(modal);
    document.body.append(overlay);
    overlay.addEventListener('click', (e) => { if (e.target === overlay && closable) close(); });
    return { close, body: bodyEl, setHeaderButtons: applyHeaderButtons };
  }

  // ============ Markdown 渲染 ============
  function escapeHtml(s) {
    return s.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
            .replace(/"/g, '&quot;').replace(/'/g, '&#39;');
  }
  function normalizePath(p) {
    const parts = [];
    for (const seg of p.split('/')) {
      if (seg === '' || seg === '.') continue;
      if (seg === '..') parts.pop();
      else parts.push(seg);
    }
    return parts.join('/');
  }
  function resolveUrl(url, baseDir, kind) {
    if (/^(https?:|\/\/|mailto:|tel:|data:image\/)/i.test(url)) return url;
    if (/^javascript:/i.test(url)) return '#';
    if (url.startsWith('#')) return url;
    if (!state.repo) return url;
    const { owner, name, default_branch } = state.repo;
    const base = baseDir ? baseDir.replace(/\/+$/, '') + '/' : '';
    const normalized = normalizePath(base + url);
    if (!normalized) return url;
    const encoded = normalized.split('/').map(encodeURIComponent).join('/');
    const branch = encodeURIComponent(default_branch || 'master');
    const prefix = kind === 'img' ? 'raw' : 'blob';
    let result = `https://gitee.com/${owner}/${name}/${prefix}/${branch}/${encoded}`;
    if (kind === 'img' && !url.includes('?')) result += `?_t=${Date.now()}`;
    return result;
  }

  function renderMarkdown(src, baseDir) {
    const codeBlocks = [];
    const inlineCodes = [];
    const inlineHtml = [];
    function stash(html) { const i = inlineHtml.length; inlineHtml.push(html); return `\u0000PH${i}\u0000`; }

    src = src.replace(/^[ \t]*```([\w+\-.#/]*)[ \t]*\n([\s\S]*?)^[ \t]*```[ \t]*$/gm, (m, lang, code) => {
      const i = codeBlocks.length; codeBlocks.push({ lang, code }); return `\u0000CB${i}\u0000`;
    });
    let text = escapeHtml(src);
    text = text.replace(/`([^`\n]+)`/g, (m, c) => {
      const i = inlineCodes.length; inlineCodes.push(c); return `\u0000IC${i}\u0000`;
    });
    text = text.replace(/!\[([^\]]*)\]\(([^)\s]+?)(?:\s+&quot;([^&]*)&quot;)?\)/g, (m, alt, url, title) => {
      const resolved = resolveUrl(url, baseDir, 'img');
      const t = title ? ` title="${title}"` : '';
      return stash(`<img alt="${alt}" src="${resolved}"${t} loading="lazy">`);
    });
    text = text.replace(/\[([^\]]+)\]\(([^)\s]+?)(?:\s+&quot;([^&]*)&quot;)?\)/g, (m, label, url, title) => {
      const resolved = resolveUrl(url, baseDir, 'link');
      const t = title ? ` title="${title}"` : '';
      return stash(`<a href="${resolved}" target="_blank" rel="noopener noreferrer"${t}>${label}</a>`);
    });
    text = text.replace(/\*\*([^*\n]+?)\*\*/g, '<strong>$1</strong>');
    text = text.replace(/__([^_\n]+?)__/g, '<strong>$1</strong>');
    text = text.replace(/~~([^~\n]+?)~~/g, '<del>$1</del>');
    text = text.replace(/(^|[^*\w])\*([^*\n]+?)\*/g, '$1<em>$2</em>');
    text = text.replace(/(^|[^_\w])_([^_\n]+?)_/g, '$1<em>$2</em>');
    text = text.replace(/\u0000PH(\d+)\u0000/g, (m, i) => inlineHtml[+i]);
    text = text.replace(/\u0000IC(\d+)\u0000/g, (m, i) => `<code>${inlineCodes[+i]}</code>`);
    return renderBlocks(text, codeBlocks);
  }

  function renderBlocks(text, codeBlocks) {
    const lines = text.split('\n');
    const out = [];
    let i = 0;
    const stack = [];
    function closeLists() { while (stack.length) out.push(`</${stack.pop()}>`); }

    while (i < lines.length) {
      const line = lines[i];
      const cb = line.match(/^\u0000CB(\d+)\u0000\s*$/);
      if (cb) {
        closeLists();
        const blk = codeBlocks[+cb[1]];
        const lang = blk.lang ? ` class="language-${escapeHtml(blk.lang)}"` : '';
        out.push(`<pre><code${lang}>${escapeHtml(blk.code.replace(/\n$/, ''))}</code></pre>`);
        i++; continue;
      }
      if (/^\s*$/.test(line)) { closeLists(); i++; continue; }
      const hm = line.match(/^(#{1,6})\s+(.+?)\s*#*\s*$/);
      if (hm) { closeLists(); const lv = hm[1].length; out.push(`<h${lv}>${hm[2]}</h${lv}>`); i++; continue; }
      if (/^\s*([-*_])(\s*\1){2,}\s*$/.test(line)) { closeLists(); out.push('<hr>'); i++; continue; }
      if (/^\s*&gt;\s?/.test(line)) {
        closeLists();
        const q = [];
        while (i < lines.length && /^\s*&gt;\s?/.test(lines[i])) { q.push(lines[i].replace(/^\s*&gt;\s?/, '')); i++; }
        out.push(`<blockquote>${q.join('<br>')}</blockquote>`);
        continue;
      }
      if (line.includes('|') && i + 1 < lines.length) {
        const sepLine = lines[i + 1].trim();
        if (/^\|?[\s:|-]+\|[\s:|-]*$/.test(sepLine) && sepLine.includes('-')) {
          const parseRow = (l) => {
            let s = l.trim();
            if (s.startsWith('|')) s = s.slice(1);
            if (s.endsWith('|')) s = s.slice(0, -1);
            return s.split('|').map(x => x.trim());
          };
          const header = parseRow(line);
          i += 2;
          const rows = [];
          while (i < lines.length && lines[i].includes('|') && !/^\s*$/.test(lines[i])) { rows.push(parseRow(lines[i])); i++; }
          let html = '<table><thead><tr>' + header.map(h => `<th>${h}</th>`).join('') + '</tr></thead><tbody>';
          for (const r of rows) html += '<tr>' + r.map(c => `<td>${c}</td>`).join('') + '</tr>';
          html += '</tbody></table>';
          closeLists(); out.push(html);
          continue;
        }
      }
      const ulm = line.match(/^\s*[-*+]\s+(.+)$/);
      if (ulm) {
        if (stack[stack.length - 1] !== 'ul') { closeLists(); out.push('<ul>'); stack.push('ul'); }
        out.push(`<li>${ulm[1]}</li>`);
        i++; continue;
      }
      const olm = line.match(/^\s*\d+\.\s+(.+)$/);
      if (olm) {
        if (stack[stack.length - 1] !== 'ol') { closeLists(); out.push('<ol>'); stack.push('ol'); }
        out.push(`<li>${olm[1]}</li>`);
        i++; continue;
      }
      closeLists();
      out.push(`<p>${line}</p>`);
      i++;
    }
    closeLists();
    return out.join('\n');
  }

  // ============ 文件预览 ============
  function renderCsv(container, content, sep) {
    const lines = content.split(/\r?\n/).filter(l => l.length);
    if (!lines.length) { container.append(el('div', { class: 'empty' }, '空文件')); return; }
    const parseLine = (line) => {
      const cells = [];
      let cur = '', inQ = false;
      for (let i = 0; i < line.length; i++) {
        const c = line[i];
        if (inQ) {
          if (c === '"') { if (line[i + 1] === '"') { cur += '"'; i++; } else inQ = false; }
          else cur += c;
        } else {
          if (c === '"') inQ = true;
          else if (c === sep) { cells.push(cur); cur = ''; }
          else cur += c;
        }
      }
      cells.push(cur);
      return cells;
    };
    const header = parseLine(lines[0]);
    const wrap = el('div', { class: 'data-table-wrap' });
    const table = el('table');
    const thead = el('thead');
    const tr = el('tr');
    for (const h of header) tr.append(el('th', {}, h));
    thead.append(tr); table.append(thead);
    const tbody = el('tbody');
    for (let i = 1; i < lines.length; i++) {
      const tr = el('tr');
      for (const c of parseLine(lines[i])) tr.append(el('td', {}, c));
      tbody.append(tr);
    }
    table.append(tbody);
    wrap.append(table);
    container.append(wrap);
  }

  function renderPreview(container, item, rawB64, textContent) {
    const name = item.name.toLowerCase();
    const ext = name.split('.').pop();
    const isImg = looksLikeImage(item.name);
    const isText = looksLikeText(item.name);

    if (isImg) {
      const mime = ext === 'jpg' ? 'jpeg' : (ext === 'svg' ? 'svg+xml' : ext);
      container.append(el('div', { class: 'img-preview' }, el('img', { src: `data:image/${mime};base64,${rawB64}`, alt: item.name })));
      return;
    }
    if (!isText) {
      container.append(el('div', { class: 'empty' }, '二进制文件，无法预览。', el('br'), '可以下载，或通过 Releases 附件管理二进制资源。'));
      return;
    }
    if (!rawB64 && item.size && item.size > 0) {
      container.append(el('div', { class: 'empty' }, '文件过大或无法读取（可能超出 API 返回大小限制）。', el('br'), '建议下载后查看。'));
      return;
    }
    if (ext === 'md' || ext === 'markdown') {
      const box = el('div', { class: 'readme-box', style: 'margin-top:0;' });
      const baseDir = item.path.split('/').slice(0, -1).join('/');
      try { box.innerHTML = renderMarkdown(textContent, baseDir); } catch (_) { box.textContent = textContent; }
      container.append(box);
      return;
    }
    if (ext === 'json') {
      let pretty = textContent;
      try { pretty = JSON.stringify(JSON.parse(textContent), null, 2); } catch (_) {}
      container.append(el('pre', { class: 'code-preview' }, el('code', {}, pretty)));
      return;
    }
    if (ext === 'csv' || ext === 'tsv') {
      renderCsv(container, textContent, ext === 'tsv' ? '\t' : ',');
      return;
    }
    container.append(el('pre', { class: 'code-preview' }, el('code', {}, textContent)));
  }

  async function previewFile(item) {
    const isImg = looksLikeImage(item.name);
    const isText = looksLikeText(item.name);
    let rawB64 = '', textContent = '', sha = '';
    try {
      const data = await api(contentsUrl(item.path));
      sha = data.sha;
      rawB64 = (data.content || '').replace(/\s/g, '');
      if (isText && !isImg) textContent = b64Decode(rawB64);
    } catch (e) { return toast(e.message); }

    let editing = false;
    const m = showModal({
      title: item.name, wide: true,
      build: (body) => { renderPreview(body, item, rawB64, textContent); },
      headerButtons: isText ? [{ label: '编辑', class: '', onClick: () => enterEdit() }] : []
    });

    function enterEdit() {
      if (editing) return;
      editing = true;
      m.body.innerHTML = '';
      const ta = el('textarea', { style: 'min-height:60vh;' });
      ta.value = textContent;
      m.body.append(ta);
      m.setHeaderButtons([
        { label: '取消', class: '', onClick: () => exitEdit() },
        { label: '保存', class: 'primary', onClick: async () => {
            try {
              await updateFile(item.path, ta.value, sha, `edit: ${item.path}`);
              m.close(); toast('已保存');
              await refreshCurrentView();
            } catch (e) { toast(e.message); }
        } }
      ]);
    }
    function exitEdit() {
      if (!editing) return;
      editing = false;
      m.body.innerHTML = '';
      renderPreview(m.body, item, rawB64, textContent);
      m.setHeaderButtons([{ label: '编辑', class: '', onClick: () => enterEdit() }]);
    }
  }

  // ============ 仓库管理 API ============
  async function createRepo(name, description, isPrivate) {
    await api(tq('/user/repos'), {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        name: name,
        description: description || '',
        private: !!isPrivate,
        auto_init: true
      })
    });
  }

  async function renameRepo(oldOwner, oldName, newName) {
    await api(tq(`/repos/${oldOwner}/${oldName}`), {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name: newName })
    });
  }

  async function deleteRepo(owner, name) {
    await api(tq(`/repos/${owner}/${name}`), { method: 'DELETE' });
  }

  // ============ 仓库管理 UI ============
  function showCreateRepoDialog() {
    const nameInput = el('input', { type: 'text', placeholder: '仓库名称，如 my-project' });
    const descInput = el('input', { type: 'text', placeholder: '描述（可选）' });
    const privateCheck = el('input', { type: 'checkbox' });
    showModal({
      title: '新建仓库',
      build: (body) => body.append(
        el('label', {}, '仓库名称'), nameInput,
        el('label', {}, '仓库描述'), descInput,
        el('label', { style: 'display:flex; align-items:center; gap:8px; cursor:pointer;' },
          privateCheck, '私有仓库'
        )
      ),
      buttons: [
        { label: '取消', onClick: (close) => close() },
        { label: '创建', class: 'primary', onClick: async (close) => {
            const name = nameInput.value.trim();
            if (!name) return toast('请输入仓库名称');
            if (!/^[A-Za-z0-9_.-]+$/.test(name)) return toast('仓库名称只能包含字母、数字、_ . -');
            try {
              await createRepo(name, descInput.value.trim(), privateCheck.checked);
              close(); toast('仓库已创建');
              await refreshCurrentView();
            } catch (e) { toast(e.message); }
        } }
      ]
    });
    setTimeout(() => nameInput.focus(), 50);
  }

  function showRenameRepoDialog(repo) {
    const parts = repo.full_name.split('/');
    const owner = parts[0], oldName = parts[1];
    const input = el('input', { type: 'text', value: oldName });
    showModal({
      title: '重命名仓库',
      build: (body) => body.append(
        el('label', {}, '新仓库名称'), input,
        el('div', { class: 'hint' }, '仅修改仓库名称，路径中的所有者部分不变。')
      ),
      buttons: [
        { label: '取消', onClick: (close) => close() },
        { label: '确定', class: 'primary', onClick: async (close) => {
            const newName = input.value.trim();
            if (!newName) return toast('请输入新名称');
            if (newName === oldName) return toast('名称未变化');
            if (!/^[A-Za-z0-9_.-]+$/.test(newName)) return toast('名称只能包含字母、数字、_ . -');
            try {
              await renameRepo(owner, oldName, newName);
              close(); toast('仓库已重命名');
              await refreshCurrentView();
            } catch (e) { toast(e.message); }
        } }
      ]
    });
    setTimeout(() => input.focus(), 50);
  }

  async function confirmDeleteRepo(repo) {
    const parts = repo.full_name.split('/');
    const owner = parts[0], name = parts[1];
    if (!confirm(`确定删除仓库 "${repo.full_name}" 吗？\n\n此操作不可撤销，仓库内的所有文件、分支、Releases 等都将被永久删除。`)) return;
    const confirmInput = el('input', { type: 'text', placeholder: '请输入仓库名称确认' });
    showModal({
      title: '确认删除仓库',
      build: (body) => body.append(
        el('div', { style: 'margin-bottom:12px; color:var(--danger);' }, `即将永久删除仓库：${repo.full_name}`),
        el('label', {}, `请输入 "${name}" 以确认`),
        confirmInput
      ),
      buttons: [
        { label: '取消', onClick: (close) => close() },
        { label: '删除', class: 'danger', onClick: async (close) => {
            if (confirmInput.value.trim() !== name) return toast('输入的名称不匹配');
            try {
              await deleteRepo(owner, name);
              close(); toast('仓库已删除');
              await refreshCurrentView();
            } catch (e) { toast(e.message); }
        } }
      ]
    });
    setTimeout(() => confirmInput.focus(), 50);
  }

  // ============ 渲染 ============
  function setMainLoading(msg) { const m = $('#main'); m.innerHTML = ''; m.append(el('div', { class: 'empty' }, msg)); }
  function setMainError(content) { const m = $('#main'); m.innerHTML = ''; m.append(el('div', { class: 'empty', style: 'color:var(--danger)' }, content)); }

  function renderLoggedOut() {
    setHeaderMode('loggedOut');
    const m = $('#main'); m.innerHTML = '';
    m.append(el('div', { class: 'empty' },
      el('div', { style: 'margin-bottom:12px;' }, '尚未登录'),
      el('button', { class: 'primary', onclick: showLoginDialog }, '登录 Gitee')
    ));
    $('#title').textContent = 'Gitee 仓库管理';
  }

  function renderRepoList() {
    setHeaderMode('repoList');
    const m = $('#main'); m.innerHTML = '';

    // 工具栏：新建仓库
    m.append(el('div', { class: 'toolbar' },
      el('button', { class: 'primary', onclick: showCreateRepoDialog }, '＋ 新建仓库')
    ));

    const list = el('div', { class: 'list' });
    if (!state.repos.length) list.append(el('div', { class: 'empty' }, '还没有仓库，点击上方「＋ 新建仓库」开始'));

    for (const repo of state.repos) {
      const row = el('div', { class: 'item' },
        el('span', { class: 'icon' }, '📦'),
        el('span', { class: 'name', onclick: () => enterRepo(repo) }, repo.full_name),
        el('span', { class: 'meta' }, repo.default_branch || 'master')
      );
      const actions = el('div', { class: 'actions' },
        el('button', { onclick: () => showRenameRepoDialog(repo) }, '重命名'),
        el('button', { class: 'danger', onclick: () => confirmDeleteRepo(repo) }, '删除')
      );
      row.append(actions);
      list.append(row);
    }
    m.append(list);
    $('#title').textContent = '仓库列表';
  }

  function renderFileList() {
    setHeaderMode('repo');
    const m = $('#main'); m.innerHTML = '';
    const bc = el('div', { class: 'breadcrumb' });
    bc.append(el('a', { onclick: () => loadContents('') }, state.repo.full_name));
    const parts = state.path ? state.path.split('/') : []; let acc = '';
    for (const part of parts) { acc = acc ? acc + '/' + part : part; const t = acc; bc.append(' / ', el('a', { onclick: () => loadContents(t) }, part)); }
    m.append(bc);

    m.append(el('div', { class: 'toolbar' },
      el('button', { class: 'primary', onclick: showNewFileDialog }, '＋ 新建文件'),
      el('button', { onclick: showUploadDialog }, '⬆ 上传文件'),
      state.path ? el('button', { onclick: goUp }, '⬅ 上一级') : null
    ));

    const list = el('div', { class: 'list' });
    const items = [...state.items].sort((a, b) => {
      if (a.type !== b.type) return a.type === 'dir' ? -1 : 1;
      return a.name.localeCompare(b.name);
    });
    if (!items.length) list.append(el('div', { class: 'empty' }, state.repo && state.repo.empty ? '空仓库：还没有任何文件，点击「＋ 新建文件」开始' : '空目录'));

    for (const item of items) {
      const isDir = item.type === 'dir';
      const row = el('div', { class: 'item' },
        el('span', { class: 'icon' }, isDir ? '📁' : '📄'),
        el('span', { class: 'name', onclick: () => (isDir ? loadContents(item.path) : previewFile(item)) }, item.name),
        el('span', { class: 'meta' }, isDir ? '' : formatSize(item.size))
      );
      const actions = el('div', { class: 'actions' });
      // ★ 移除了“查看”按钮，仅保留重命名和删除
      actions.append(
        el('button', { onclick: () => showRenameDialog(item) }, '重命名'),
        el('button', { class: 'danger', onclick: () => deleteItem(item) }, '删除')
      );
      row.append(actions);
      list.append(row);
    }
    m.append(list);
    $('#title').textContent = state.repo.full_name + (state.path ? '/' + state.path : '');
  }

  // ============ README 自动加载 ============
  async function loadReadme(reqId) {
    if (!state.repo) return;
    const readmeItem = state.items.find(it => it.type === 'file' && /^readme\.(md|markdown)$/i.test(it.name));
    if (!readmeItem) return;
    const placeholder = el('div', { class: 'readme-box readme-loading' }, '正在加载 README…');
    $('#main').append(placeholder);
    try {
      const data = await api(contentsUrl(readmeItem.path));
      if (reqId !== contentsReqId) { placeholder.remove(); return; }
      const content = b64Decode(data.content || '');
      placeholder.classList.remove('readme-loading');
      try { placeholder.innerHTML = renderMarkdown(content, state.path); }
      catch (err) { placeholder.textContent = 'README 渲染失败'; placeholder.classList.add('readme-loading'); }
    } catch (e) { placeholder.remove(); }
  }

  // ============ 登录 / 仓库列表 / 目录 ============
  async function doLogin(token) {
    const res = await fetch(cacheBust(`${API}/user?access_token=${encodeURIComponent(token)}`), { cache: 'no-store' });
    if (!res.ok) throw new Error('令牌无效或已过期');
    state.user = await res.json();
    state.token = token;
    localStorage.setItem('gitee_token', token);
    await loadRepos();
  }

  function showLoginDialog() {
    const input = el('input', { type: 'password', placeholder: 'Gitee 私人令牌', autocomplete: 'off' });
    showModal({
      title: '登录 Gitee',
      build: (body) => body.append(
        el('label', {}, '私人令牌'), input,
        el('div', { class: 'hint' }, '前往 Gitee → 设置 → 私人令牌 生成，需勾选 projects 权限。', el('br'), '令牌仅保存在本浏览器 localStorage，不会上传到任何第三方服务器。')
      ),
      buttons: [
        { label: '取消', onClick: (close) => { close(); renderLoggedOut(); } },
        { label: '登录', class: 'primary', onClick: async (close) => {
            const t = input.value.trim();
            if (!t) return toast('请输入令牌');
            try { await doLogin(t); close(); } catch (e) { toast(e.message); }
        } }
      ]
    });
    setTimeout(() => input.focus(), 50);
  }

  async function loadRepos() {
    setMainLoading('正在加载仓库…');
    try {
      const repos = await api(tq('/user/repos?per_page=100&sort=updated'));
      state.repos = repos; state.repo = null; state.path = ''; renderRepoList();
    } catch (e) {
      if (e.status === 401) { localStorage.removeItem('gitee_token'); state.token = ''; renderLoggedOut(); }
      else setMainError(e.message);
    }
  }

  async function enterRepo(repo) {
    const parts = repo.full_name.split('/');
    const owner = parts[0], name = parts[1];
    let defaultBranch = repo.default_branch || 'master';
    let empty = false;
    setMainLoading('打开仓库…');
    try {
      const detail = await api(tq(`/repos/${owner}/${name}`));
      defaultBranch = detail.default_branch || defaultBranch;
      empty = !!detail.empty;
    } catch (_) { /* 忽略 */ }
    state.repo = { owner, name, full_name: repo.full_name, default_branch: defaultBranch, empty };
    state.path = '';
    if (empty) {
      state.items = [];
      renderFileList();
      toast('这是空仓库，还没有任何文件');
      return;
    }
    loadContents('');
  }

  async function loadContents(path) {
    const reqId = ++contentsReqId;
    setMainLoading('加载中…');
    try {
      const data = await api(contentsUrl(path));
      if (reqId !== contentsReqId) return;
      const items = Array.isArray(data) ? data : [data];
      state.items = items; state.path = path; renderFileList();
      loadReadme(reqId);
    } catch (e) {
      if (reqId !== contentsReqId) return;
      state.path = ''; state.items = [];
      let msg = e.message;
      if (e.status === 404) {
        msg = path === ''
          ? `无法读取仓库内容。\n可能原因：\n1) 仓库为空（没有任何提交）\n2) 默认分支 "${state.repo?.default_branch || '未知'}" 不存在\n3) 无权访问该仓库`
          : `路径 "${path}" 不存在或无权访问`;
      }
      setMainError(
        el('div', {},
          el('div', { style: 'margin-bottom:16px; white-space:pre-line;' }, msg),
          el('button', { onclick: () => { state.repo = null; state.path = ''; renderRepoList(); } }, '← 返回仓库列表')
        )
      );
    }
  }

  async function refreshCurrentView() {
    if (!state.repo) { await loadRepos(); return; }
    state.items = [];
    await loadContents(state.path || '');
  }

  function goUp() { const parts = state.path.split('/'); parts.pop(); loadContents(parts.join('/')); }

  // ============ 文件 CRUD ============
  async function createFile(path, content, message) { const { owner, name, default_branch } = state.repo; await api(tq(`/repos/${owner}/${name}/contents/${encPath(path)}`), { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ content: b64Encode(content), message, branch: default_branch }) }); }
  async function updateFile(path, content, sha, message) { const { owner, name, default_branch } = state.repo; await api(tq(`/repos/${owner}/${name}/contents/${encPath(path)}`), { method: 'PUT', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ content: b64Encode(content), message, sha, branch: default_branch }) }); }
  async function deleteFile(path, sha, message) { const { owner, name, default_branch } = state.repo; await api(tq(`/repos/${owner}/${name}/contents/${encPath(path)}`), { method: 'DELETE', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ message, sha, branch: default_branch }) }); }

  async function collectFiles(path) { const data = await api(contentsUrl(path)); const items = Array.isArray(data) ? data : [data]; const files = []; for (const it of items) { if (it.type === 'file') files.push(it); else if (it.type === 'dir') files.push(...await collectFiles(it.path)); } return files; }
  async function deleteDir(path) { const files = await collectFiles(path); if (!files.length) throw new Error('目录为空，无需删除'); for (const f of files) await deleteFile(f.path, f.sha, `delete: ${f.path}`); }
  async function deleteItem(item) { if (!confirm(`确定删除 ${item.name}？`)) return; try { if (item.type === 'file') await deleteFile(item.path, item.sha, `delete: ${item.path}`); else await deleteDir(item.path); toast('已删除'); await refreshCurrentView(); } catch (e) { toast(e.message); } }

  function showNewFileDialog() {
    const pathInput = el('input', { type: 'text', placeholder: '路径，例如 src/main.txt' });
    const contentInput = el('textarea', { placeholder: '文件内容（可留空）' });
    showModal({ title: '新建文件', build: (body) => body.append(el('label', {}, '文件路径（可包含目录，目录会自动创建）'), pathInput, el('label', {}, '文件内容'), contentInput), buttons: [{ label: '取消', onClick: (close) => close() }, { label: '创建', class: 'primary', onClick: async (close) => { const p = pathInput.value.trim(); if (!p) return toast('请输入路径'); const full = state.path ? state.path + '/' + p : p; try { await createFile(full, contentInput.value, `create: ${full}`); close(); toast('已创建'); await refreshCurrentView(); } catch (e) { toast(e.message); } } }] });
  }

  function showUploadDialog() {
    const input = el('input', { type: 'file' }); const nameInput = el('input', { type: 'text', placeholder: '留空则使用原文件名' });
    showModal({ title: '上传文件', build: (body) => body.append(el('label', {}, '选择文件'), input, el('label', {}, '目标路径（相对当前目录）'), nameInput, el('div', { class: 'hint' }, '仅支持文本文件（txt/md/json/xml/代码等）。', el('br'), '二进制文件请到 Releases 里作为附件上传。')), buttons: [{ label: '取消', onClick: (close) => close() }, { label: '上传', class: 'primary', onClick: async (close) => { const f = input.files[0]; if (!f) return toast('请选择文件'); if (!looksLikeText(f.name)) return toast('二进制文件请通过 Releases 附件上传'); const rel = nameInput.value.trim() || f.name; const full = state.path ? state.path + '/' + rel : rel; try { const text = await f.text(); await createFile(full, text, `upload: ${full}`); close(); toast('已上传'); await refreshCurrentView(); } catch (e) { toast(e.message); } } }] });
  }

  function showRenameDialog(item) {
    const input = el('input', { type: 'text', value: item.path });
    showModal({ title: '重命名 / 移动', build: (body) => body.append(el('label', {}, '新路径（可包含目录，实现移动）'), input, el('div', { class: 'hint' }, item.type === 'dir' ? '目录将递归移动内部所有文件。' : '文件将读取原内容后写入新路径，再删除原路径。')), buttons: [{ label: '取消', onClick: (close) => close() }, { label: '确定', class: 'primary', onClick: async (close) => { const np = input.value.trim(); if (!np || np === item.path) return toast('路径未变化'); try { if (item.type === 'file') await renameFile(item.path, np); else await renameDir(item.path, np); close(); toast('已重命名'); await refreshCurrentView(); } catch (e) { toast(e.message); } } }] });
  }

  async function renameFile(oldPath, newPath) { const data = await api(contentsUrl(oldPath)); const content = b64Decode(data.content || ''); await createFile(newPath, content, `rename: ${oldPath} -> ${newPath}`); await deleteFile(oldPath, data.sha, `rename: ${oldPath} -> ${newPath}`); }
  async function renameDir(oldPath, newPath) { const files = await collectFiles(oldPath); if (!files.length) throw new Error('目录为空，无需移动'); for (const f of files) { const rel = f.path.startsWith(oldPath + '/') ? f.path.slice(oldPath.length + 1) : f.name; const target = newPath + '/' + rel; const data = await api(contentsUrl(f.path)); const content = b64Decode(data.content || ''); await createFile(target, content, `move: ${f.path} -> ${target}`); await deleteFile(f.path, data.sha, `move: ${f.path} -> ${target}`); } }

  // ============ Releases ============
  async function showReleases() {
    if (!state.repo) return;
    const { owner, name } = state.repo;
    try {
      const releases = await api(tq(`/repos/${owner}/${name}/releases?per_page=100`));
      showModal({
        title: 'Releases', wide: true,
        build: (body) => {
          if (!releases.length) { body.append(el('div', { class: 'empty' }, '暂无 Release')); return; }
          for (const rel of releases) {
            const card = el('div', { class: 'release-card' },
              el('h3', {}, rel.tag_name + (rel.name ? ' · ' + rel.name : '')),
              el('div', { class: 'sub' }, rel.created_at || '')
            );
            if (rel.body) card.append(el('div', { class: 'rbody' }, rel.body));
            card.append(el('div', { class: 'actions' },
              el('button', { onclick: () => editRelease(rel) }, '编辑发布信息'),
              el('button', { onclick: () => showAttachments(rel) }, '管理附件')
            ));
            body.append(card);
          }
        }
      });
    } catch (e) { toast(e.message); }
  }

  function editRelease(rel) {
    const nameInput = el('input', { type: 'text', value: rel.name || '' });
    const bodyInput = el('textarea', { style: 'min-height:180px' });
    bodyInput.value = rel.body || '';
    showModal({
      title: '编辑 ' + rel.tag_name, wide: true,
      build: (body) => body.append(el('label', {}, '发布标题'), nameInput, el('label', {}, '发布描述（Markdown）'), bodyInput),
      headerButtons: [
        { label: '保存', class: 'primary', onClick: async (close) => {
            const { owner, name } = state.repo;
            try {
              await api(tq(`/repos/${owner}/${name}/releases/${rel.id}`), { method: 'PATCH', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ name: nameInput.value, body: bodyInput.value }) });
              close(); toast('已更新');
            } catch (e) { toast(e.message); }
        } }
      ]
    });
  }

  async function showAttachments(rel) {
    const { owner, name } = state.repo;
    let release;
    try { release = await api(tq(`/repos/${owner}/${name}/releases/${rel.id}`)); } catch (e) { return toast(e.message); }
    const assets = release.assets || [];
    showModal({
      title: '附件 · ' + rel.tag_name, wide: true,
      build: (body, close) => {
        const fileInput = el('input', { type: 'file' });
        const uploadBtn = el('button', {
          class: 'primary', style: 'margin-top:8px;',
          onclick: async () => {
            const f = fileInput.files[0];
            if (!f) return toast('请选择文件');
            try {
              const fd = new FormData(); fd.append('file', f);
              await api(tq(`/repos/${owner}/${name}/releases/${rel.id}/attach_files`), { method: 'POST', body: fd });
              toast('已上传'); close(); await showAttachments(rel);
            } catch (e) { toast(e.message); }
          }
        }, '上传');
        body.append(el('label', {}, '上传新附件'), fileInput, uploadBtn, el('label', { style: 'margin-top:20px;' }, '附件列表'));
        if (!assets.length) { body.append(el('div', { class: 'empty' }, '没有附件')); return; }
        const listEl = el('div', {});
        for (const a of assets) listEl.append(el('div', { class: 'attach-item' },
          el('span', { class: 'aname' }, a.name),
          el('span', { class: 'asize' }, formatSize(a.size)),
          el('button', { onclick: () => downloadAttachment(rel, a) }, '下载'),
          el('button', {
            class: 'danger',
            onclick: async () => {
              if (!confirm('删除附件 ' + a.name + '？')) return;
              try { await api(tq(`/repos/${owner}/${name}/releases/${rel.id}/attach_files/${a.id}`), { method: 'DELETE' }); toast('已删除'); close(); await showAttachments(rel); }
              catch (e) { toast(e.message); }
            }
          }, '删除')
        ));
        body.append(listEl);
      }
    });
  }

  async function downloadAttachment(rel, asset) {
    const { owner, name } = state.repo;
    try {
      const res = await api(tq(`/repos/${owner}/${name}/releases/${rel.id}/attach_files/${asset.id}/download`));
      const blob = await res.blob();
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a'); a.href = url; a.download = asset.name;
      document.body.append(a); a.click(); a.remove();
      setTimeout(() => URL.revokeObjectURL(url), 1000);
      toast('已开始下载');
    } catch (e) { toast(e.message); }
  }

  // ============ 启动 ============
  function initHeaderButtons() {
    $('#btnBack').addEventListener('click', () => {
      if (!state.repo) return;
      state.repo = null; state.path = ''; state.items = [];
      renderRepoList();
    });
    $('#btnReleases').addEventListener('click', () => { if (state.repo) showReleases(); else toast('请先进入一个仓库'); });
    $('#btnLogout').addEventListener('click', () => {
      if (!confirm('退出登录？')) return;
      localStorage.removeItem('gitee_token');
      state.token = ''; state.user = null; state.repos = []; state.repo = null; state.path = ''; state.items = [];
      renderLoggedOut();
    });
  }
  async function bootstrap() {
    initTheme(); initHeaderButtons();
    if (state.token) { try { await doLogin(state.token); } catch (e) { localStorage.removeItem('gitee_token'); state.token = ''; renderLoggedOut(); toast(e.message); } }
    else renderLoggedOut();
  }
  bootstrap();
})();
</script>
</body>
</html>