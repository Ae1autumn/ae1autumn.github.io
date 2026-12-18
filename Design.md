# 本地前端阅读器 — 实现文档

Dec 7, 2026 · @0628

## 项目概览

一个纯前端本地阅读器，无需服务端，支持本地文件、RSS 订阅和任意网页三种内容来源。运行于浏览器，所有数据留在用户本机。

**定位**：开源、零依赖服务端、隐私优先。用户下载后直接用浏览器打开 `index.html` 即可使用。

**三条内容来源**

| 来源 | 机制 | 跨域问题 |
| --- | --- | --- |
| 本地文件 / 文件夹 | File System Access API | 无 |
| RSS / Atom 订阅源 | 直接 fetch + 兜底代理 | 大多无，少数需兜底 |
| 任意网页正文 | Bookmarklet + BroadcastChannel | 无（代码跑在目标页面） |

**技术约束**

- 纯静态文件，不依赖任何构建工具（可选）
- 不引入后端服务，不经过第三方服务器处理正文内容
- 兼容 Chromium 系浏览器（File System Access API 要求）；Firefox 降级为 `<input type="file">`

## 整体架构

三条输入路径共享同一套解析与清洗层，输出统一的文章数据结构后交给阅读器渲染。

&#91;embedded content: 整体数据流 · 三条来源 → 解析层 → 阅读器\]

**统一的文章数据结构**（解析层输出）

```json
{
  "title": "文章标题",
  "byline": "作者",
  "content": "<p>清洗后的 HTML</p>",
  "excerpt": "摘要",
  "url": "来源地址",
  "readingTime": 8
}
```

解析层的每个模块独立，可以单独替换或扩展，不影响阅读器渲染侧。

## 本地文件接入

优先使用 File System Access API，拿到持久化文件句柄；不支持时退回 `<input type="file">`。

**读取单个文件**

```js
// 优先：File System Access API（Chromium）
async function openFile() {
  if ('showOpenFilePicker' in window) {
    const [handle] = await window.showOpenFilePicker({
      types: [{ description: '文章', accept: {
        'text/plain': ['.txt'],
        'text/html': ['.html', '.htm'],
        'text/markdown': ['.md'],
        'application/epub+zip': ['.epub'],
      }}]
    })
    const file = await handle.getFile()
    return { name: file.name, text: await file.text(), handle }
  }
  // 降级：普通 input
  return new Promise(resolve => {
    const input = document.createElement('input')
    input.type = 'file'
    input.accept = '.txt,.html,.htm,.md,.epub'
    input.onchange = async () => {
      const file = input.files[0]
      resolve({ name: file.name, text: await file.text(), handle: null })
    }
    input.click()
  })
}
```

**读取整个文件夹（File System Access API 专属）**

```js
async function openDirectory() {
  const dirHandle = await window.showDirectoryPicker()
  const files = []
  for await (const [name, handle] of dirHandle.entries()) {
    if (handle.kind === 'file' && isSupportedExt(name)) {
      files.push({ name, handle })
    }
  }
  return files  // 懒加载：点开某篇再 handle.getFile().then(f => f.text())
}

function isSupportedExt(name) {
  return /\.(txt|md|html?|epub)$/i.test(name)
}
```

**注意事项**

- `showDirectoryPicker` 在 Firefox / Safari 不支持，需判断后禁用入口
- 文件句柄（`handle`）可存入 IndexedDB 实现跨会话记忆，下次直接 `handle.requestPermission()` 而不用重新选择
- EPUB 需额外解析 ZIP 结构，推荐 `JSZip` + 提取 `content.opf` 再读 HTML 章节

## RSS 接入

直接 fetch 目标 URL，失败时回落到公共代理；用 DOMParser 原生解析 XML，同时支持 RSS 2.0 和 Atom。

**fetch 策略**

```js
const PROXY = 'https://api.allorigins.win/get?url='

async function fetchFeed(url) {
  // 先直接 fetch
  try {
    const res = await fetch(url)
    if (res.ok) return parseFeed(await res.text(), url)
  } catch (_) {}

  // 直接 fetch 失败（CORS 被拦）→ 走代理
  const res = await fetch(PROXY + encodeURIComponent(url))
  if (!res.ok) throw new Error('无法获取订阅源')
  const { contents } = await res.json()
  return parseFeed(contents, url)
}
```

**XML 解析（RSS 2.0 + Atom 适配）**

```js
function parseFeed(xml, sourceUrl) {
  const doc = new DOMParser().parseFromString(xml, 'text/xml')
  const isAtom = !!doc.querySelector('feed')

  if (isAtom) {
    return {
      title: text(doc, 'feed > title'),
      items: [...doc.querySelectorAll('entry')].map(e => ({
        title:   text(e, 'title'),
        link:    e.querySelector('link')?.getAttribute('href') ?? '',
        summary: text(e, 'summary') || text(e, 'content'),
        date:    text(e, 'published') || text(e, 'updated'),
        source:  sourceUrl,
      }))
    }
  }

  // RSS 2.0
  return {
    title: text(doc, 'channel > title'),
    items: [...doc.querySelectorAll('item')].map(e => ({
      title:   text(e, 'title'),
      link:    text(e, 'link'),
      summary: text(e, 'description'),
      date:    text(e, 'pubDate'),
      source:  sourceUrl,
    }))
  }
}

const text = (el, sel) => el.querySelector(sel)?.textContent?.trim() ?? ''
```

**公共代理选择**

| 代理 | 免费额度 | 备注 |
| --- | --- | --- |
| `api.allorigins.win` | 无限制 | 返回 `{ contents, status }` |
| `corsproxy.io` | 无限制 | 直接返回原始内容 |
| `cors.sh` | 需申请 key | 更稳定，适合长期依赖 |

优先使用 `allorigins`，作为默认兜底；用户可在设置中自定义代理地址。

**多订阅源管理**

订阅列表存入 `localStorage`，格式为 URL 数组；每次打开应用并行 fetch 所有源，合并后按时间排序。

```js
const FEEDS_KEY = 'reader:feeds'
const getFeeds = () => JSON.parse(localStorage.getItem(FEEDS_KEY) || '[]')
const saveFeeds = urls => localStorage.setItem(FEEDS_KEY, JSON.stringify(urls))
```

## 任意网页抓取

Bookmarklet 在目标页面上下文中执行，天然拥有同源权限；通过 BroadcastChannel 把抓取结果发回阅读器页面。

**工作原理**

用户在目标文章页点击书签 → Bookmarklet 代码在该页面执行（同源，无跨域限制）→ 抓取完整渲染后的 DOM → 通过 BroadcastChannel 发送给已打开的阅读器页面。

**阅读器侧：监听消息**

```js
// reader/index.html 页面加载时注册
const ch = new BroadcastChannel('local-reader')
ch.onmessage = ({ data }) => {
  if (data.type === 'ARTICLE') {
    openArticle(data.payload)  // 进入清洗流程
  }
}
```

**Bookmarklet 代码**

生成阶段（README 或设置页中）把 `READER_ORIGIN` 替换为实际地址：

```js
// 展开版，压缩后嵌入 href
(function () {
  // 动态加载 Readability（从阅读器所在地址）
  const READER = 'http://127.0.0.1:5500'  // 或 file:// 路径
  const s = document.createElement('script')
  s.src = READER + '/lib/Readability.js'
  s.onload = function () {
    const clone = document.cloneNode(true)  // 必须 clone，Readability 会修改 DOM
    const article = new Readability(clone).parse()
    if (!article) { alert('无法识别正文，请尝试其他页面'); return }
    const ch = new BroadcastChannel('local-reader')
    ch.postMessage({
      type: 'ARTICLE',
      payload: {
        title:   article.title,
        byline:  article.byline,
        content: article.content,  // 还需经过 sanitize
        excerpt: article.excerpt,
        url:     location.href,
      }
    })
    ch.close()
  }
  document.head.appendChild(s)
})()
```

**给用户的安装方式**

在 README 或设置页放一个可拖拽的链接，href 是压缩后的 Bookmarklet 代码：

```html
<a href="javascript:(function(){...压缩代码...})()"
   title="拖到书签栏以安装">
  📖 发送到阅读器
</a>
```

用户把这个链接拖到浏览器书签栏，之后在任意文章页点一下即可。

**局限性**

- 需要阅读器页面在另一个标签页中提前打开（BroadcastChannel 要求同浏览器）
- `file://` 协议运行时，`BroadcastChannel` 在部分浏览器受限；建议用 `npx serve .` 以 `localhost` 提供服务
- Bookmarklet 加载 `Readability.js` 需要阅读器服务允许跨域（本地开发时设 `Access-Control-Allow-Origin: *`）

## 数据清洗

Readability.js 负责提取正文，之后再经过白名单过滤去除残余脏标签，确保进入渲染器的 HTML 是安全、语义化的。

**两步流程**

```
Readability.parse()          →  去掉广告、侧边栏、导航等噪声
sanitize()（白名单过滤）    →  去掉剩余的脚本、样式、危险属性
```

**Readability.js 接入**

```js
// 通过 CDN 或本地文件引入
import { Readability } from './lib/Readability.js'

function extract(htmlString, url) {
  const doc = new DOMParser().parseFromString(htmlString, 'text/html')
  // 设置 baseURI，让相对路径图片能正确解析
  const base = doc.createElement('base')
  base.href = url
  doc.head.prepend(base)
  const reader = new Readability(doc)
  return reader.parse()  // 返回 { title, byline, content, excerpt, length, readingTime }
}
```

**sanitize 白名单过滤**

```js
const ALLOWED_TAGS = new Set([
  'p', 'br', 'hr',
  'h1', 'h2', 'h3', 'h4', 'h5', 'h6',
  'ul', 'ol', 'li',
  'blockquote', 'pre', 'code',
  'strong', 'em', 'del', 'ins', 'sup', 'sub',
  'a', 'img',
  'figure', 'figcaption',
  'table', 'thead', 'tbody', 'tr', 'th', 'td',
])

const ALLOWED_ATTRS = {
  a:   ['href', 'title'],
  img: ['src', 'alt', 'title', 'width', 'height'],
}

function sanitize(html) {
  const doc = new DOMParser().parseFromString(html, 'text/html')

  doc.querySelectorAll('*').forEach(el => {
    const tag = el.tagName.toLowerCase()

    if (!ALLOWED_TAGS.has(tag)) {
      // 去掉标签，保留子内容
      el.replaceWith(...el.childNodes)
      return
    }

    // 只保留白名单属性
    const allowed = ALLOWED_ATTRS[tag] || []
    ;[...el.attributes].forEach(attr => {
      if (!allowed.includes(attr.name)) {
        el.removeAttribute(attr.name)
      }
    })

    // 防止 javascript: 链接
    if (tag === 'a') {
      const href = el.getAttribute('href') || ''
      if (/^javascript:/i.test(href.trim())) {
        el.removeAttribute('href')
      }
    }
  })

  return doc.body.innerHTML
}
```

**完整清洗管道**

```js
export async function processArticle(raw) {
  const { title, byline, content, excerpt, readingTime } = extract(raw.html, raw.url)
  return {
    title:       title ?? raw.title,
    byline,
    content:     sanitize(content),  // 清洗后的 HTML 交给渲染器
    excerpt,
    url:         raw.url,
    readingTime: Math.ceil((readingTime ?? 0) / 60),  // Readability 返回秒
  }
}
```

**Readability 识别失败的场景**

| 场景 | 原因 | 建议处理 |
| --- | --- | --- |
| 返回 `null` | 正文内容太少或全是图片 | 提示用户，回退到显示原始 HTML |
| 内容为空 | SPA 未渲染（Bookmarklet 场景不会触发） | Bookmarklet 在 JS 执行后才运行，通常无此问题 |
| 图片相对路径断裂 | base href 未设置 | 在 `extract` 中 prepend `<base href>` 解决 |
