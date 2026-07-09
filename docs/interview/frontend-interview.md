# 前端面试题精选（含答案·2026 版）

> 收藏本页，前端面试查漏补缺。系统学习 → [古法编程 · React](https://www.gufacode.com/react/index.html) · [Vue 3](https://www.gufacode.com/vue/index.html) · [TypeScript](https://www.gufacode.com/typescript/index.html)

精选高频前端面试题，覆盖 JavaScript、CSS、框架、工程化、浏览器原理。每题附简明答案，帮你快速回顾。

---

## 一、JavaScript 基础

**1. `var`、`let`、`const` 的区别？**
- `var` 函数作用域、有变量提升、可重复声明；`let`/`const` 块级作用域、有暂时性死区、不可重复声明。
- `const` 声明后不可重新赋值，但对象内部属性可变。

**2. 什么是闭包？有什么用途？**
闭包是函数与其词法作用域的组合，使内部函数能访问外部函数的变量。用途：数据私有化、函数柯里化、模块化、保持状态（如防抖节流）。

**3. `==` 和 `===` 的区别？**
`==` 会进行类型转换后比较；`===` 严格比较，类型和值都要相等。开发中优先用 `===`。

**4. 解释事件循环（Event Loop）。**
JS 是单线程，通过事件循环处理异步。执行栈清空后，先取完所有**微任务**（Promise.then、queueMicrotask），再取一个**宏任务**（setTimeout、setInterval、I/O），如此循环。

**5. Promise、async/await 的关系？**
`async/await` 是 Promise 的语法糖，让异步代码写得像同步。`await` 会暂停函数执行直到 Promise resolve，`async` 函数总是返回 Promise。

## 二、CSS

**6. 盒模型是什么？`box-sizing` 有何影响？**
盒模型 = content + padding + border + margin。`content-box`（默认）宽度只算 content；`border-box` 宽度包含 padding 和 border，布局更直观。

**7. 如何实现水平垂直居中？**
- Flex：`display:flex; justify-content:center; align-items:center`
- Grid：`display:grid; place-items:center`
- 绝对定位：`top:50%; left:50%; transform:translate(-50%,-50%)`

**8. `position` 的取值与区别？**
`static`（默认）、`relative`（相对自身偏移）、`absolute`（相对最近定位祖先）、`fixed`（相对视口）、`sticky`（滚动到阈值后固定）。

## 三、框架（React / Vue）

**9. React 中 key 的作用？**
key 帮助 React 识别列表中哪些元素变化、增删，从而高效更新虚拟 DOM。不要用数组索引作 key（顺序变化会导致渲染错误）。

**10. React 的 useEffect 依赖数组说明？**
- 空数组 `[]`：仅挂载和卸载时执行一次。
- 有依赖 `[a,b]`：a 或 b 变化时执行。
- 不传数组：每次渲染都执行。

**11. Vue3 相比 Vue2 的主要变化？**
Composition API、响应式从 `Object.defineProperty` 改为 `Proxy`（可监听新增属性和数组索引）、更好的 TS 支持、性能提升、多根节点支持。

**12. 虚拟 DOM 的原理与优势？**
用 JS 对象描述 DOM 结构，状态变化时先在内存 diff 出最小变更，再批量更新真实 DOM，减少昂贵的 DOM 操作。

## 四、工程化与浏览器

**13. 从输入 URL 到页面显示发生了什么？**
DNS 解析 → 建立 TCP 连接（三次握手）→ TLS 握手（HTTPS）→ 发送 HTTP 请求 → 服务器响应 → 浏览器解析 HTML 构建 DOM/CSSOM → 渲染树 → 布局 → 绘制 → 合成。

**14. 防抖和节流的区别？**
- 防抖（debounce）：事件停止触发后 n 秒才执行，如搜索框输入。
- 节流（throttle）：n 秒内最多执行一次，如滚动、resize。

**15. 常见的前端性能优化手段？**
资源压缩与合并、图片懒加载、CDN、HTTP 缓存、代码分割（code splitting）、Tree Shaking、减少重排重绘、使用 Web Worker。

---

📖 **想系统建立前端知识体系、真正理解框架原理？** 别停留在背题，看完整教程：

👉 [React/TypeScript](https://www.gufacode.com/react/index.html) · [Vue 3/Nuxt](https://www.gufacode.com/vue/index.html) · [TypeScript 完全指南](https://www.gufacode.com/typescript/index.html)（均免费，含详细名词解释）

更多免费中文编程教程 → [www.gufacode.com](https://www.gufacode.com)
