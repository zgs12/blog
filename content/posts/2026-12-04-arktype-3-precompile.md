---
title: "校验库快 15 倍是怎么来的：ArkType 3.0 的预编译，值不值得从 Zod 迁"
date: 2026-12-04T08:00:00+08:00
tags: ["前端", "ArkType", "Zod", "性能优化", "TypeScript"]
author: "张国盛"
---

## 一、先把「15×」的对照组摆清楚

你大概刷到过这张图：ArkType 3.0 发布，官方甩出一张基准表，标题写着「比 Zod 快 15 倍」，评论区的结论清一色是「Zod 可以退休了」。但把博客原文找出来读一遍，这句话的限定条件比结论长得多：

> "Precompiled ArkType was faster than Zod 4 in all 32 scenarios of our benchmark, by a median of 15×, and faster than Zod 4's z.compile in 32 of 32, by a median of 5.3×."

拆开看：15× 的对手是**未编译的 Zod 4**；对上 Zod 4.5 引入的 `z.compile` 产物，中位数掉到 5.3×；而这 32 个用例是 ArkType **自建的套件**，不是第三方跑的——基准页自己写着「The rule leaves our own benchmark out of every bar… since we wrote it」。同一页还有一张 27 场景、9 个库的几何均值表，用例数和「32」对不上，官方没有解释，引用时别把两张表混着说。

[为什么重要] 倍数是果不是因。对照组换一个、用例集换一套，数字就完全变了。所以这篇文章不争论 15× 还是 5×，只回答一个问题：加速到底从哪来，落到你的项目上还剩多少。

## 二、预编译到底改了什么

ArkType 平时的用法是动态模式：`type("...")` 在**运行时**解析 DSL 字符串，并在程序第一次使用它时把定义编译成校验函数（官方原话：a Type compiles when it's first used）。预编译做的事只有一件——用构建插件 `@ark/aot` 把这「解析 + 生成」整段搬到**构建期**：每个 Type 变成一个独立的 JS 校验函数，运行时只 import `arktype/runtime`，DSL 解析器不进包、不再生成任何代码。

带判别字段的 union 会被编成 switch 分派。这是 `@ark/aot@3.0.2` + esbuild 的真实产物（不是伪代码，变量名是内容哈希）：

```ts
// src/app.ts
export const Shape = type({ kind: "'circle'", radius: "number > 0" })
  .or({ kind: "'square'", side: "number > 0" });
```

```js
// dist/app.js（节选）
var unionc3ndt3145pwwsAllows = function (data, ctx) {
  switch (data?.kind) {
    case "circle": return intersectionmsi3o51170m1vAllows(data);
    case "square": return intersection1vbk1de1rjmb91Allows(data);
  }
  return false;
};
```

注意判别键 `kind` 是 ArkType 自己找出来的，定义里没写任何 discriminant，命中分支后也不再复查。构建期还顺带用集合论做了两件事：`number > 0` 交 `number >= 10` 只留后者；矛盾定义（`{ id: string }` 交 `{ id: number }`）直接让 `ark check` 把构建打挂，而不是发布一个恒假校验器。

[为什么重要] 这里藏着全文的题眼：**预编译几乎不加快「每一次校验」**。因为动态模式本来也会在首次使用时把自己编译一遍，稳态下两者跑的都是编译好的校验函数，性能在同一量级。官方自己的数据：moltar parseSafe 用例，预编译 184 条 CPU 指令、动态 200 条，只差 8%；我在本机（Node v26.12.1）对一个 6 字段表单实测，预编译 47–50ns、动态 42–49ns，没有稳定优势。谁要是告诉你「迁过去每次校验快 15 倍」，那是事实错误——省掉的是启动期的解析和代码生成，以及包里那个解析器。

## 三、基准怎么读：主动找反例

读厂商自建基准，我给自己立三条纪律：看用了哪套用例、看对照组是谁、看它有没有把自己的弱项列出来。用这三条过一遍 ArkType 的基准页：

- **它列了弱项**：报错路径（invalid input）那 15 行里，ajv 赢了 8 行——这句是官方自己写的，可信度反而加了分。我实测预编译在报错路径上对动态模式也毫无优势（123–136ns vs 122–144ns）。
- **两家厂商的基准互相打脸**：Zod 4.5 博客的 moltar parseSafe 图里 arktype 只有 152k ops/s、垫底；ArkType 基准页说同一用例自己指令数最少。谁都不是中立第三方，两边的图都别当结论。
- **15× 最站得住的地方其实是启动和体积**：官方登录表单，预编译启动 3.34ms、动态 31.7ms；我自测同一表单 3.4–4.0ms vs 51–70ms，量级一致。体积官方口径：预编译 917B、动态 98kB（gzip）——但那是单表单、默认裁剪的极端值，我带配置的真实表单产物是 72.8kB，规模不同别直接引用。

那换到真实业务呢？我把一个 6 字段的「新增用户」表单（下文第四节那套）分别用四种实现跑了 7 轮 × 20 万次取中位：预编译 ArkType 47–50ns，未编译 Zod 4 是 182–201ns——差距 **3.9× 左右，不是 15×**；而 Zod 的 `z.compile` 跑 52ns，直接追平。

[为什么重要] 用例选取权在厂商手上。15× 是 32 个精心挑选场景的中位数，换成你自己的 schema，倍数大概率缩水；Zod 一侧也不是「从来没优化」，`z.compile` 一行 import 就能把差距抹掉大半。

## 四、同一个「新增用户」表单写两版

语法对照网上一搜一堆，这里只放能跑的完整版（`zod@4.6.7` / `arktype@3.0.2`，均实测）：

```ts
// Zod 4.6.7
import { z } from "zod";

const ZodSignup = z.object({
  username: z.string().min(2, "用户名至少 2 个字符"),
  email: z.email("请输入有效邮箱"),
  password: z.string().min(8, "密码至少 8 位"),
  confirm: z.string(),
  role: z.enum(["admin", "member"]),
  remark: z.string().max(50).optional(),
}).refine((d) => d.password === d.confirm,
  { message: "两次密码不一致", path: ["confirm"] });
```

```ts
// ArkType 3.0.2
import { type } from "arktype";

const Signup = type({
  username: type.string.atLeastLength(2, "用户名至少 2 个字符"),
  email: type("string.email").message("请输入有效邮箱"),
  password: type.string.atLeastLength(8, "密码至少 8 位"),
  confirm: "string",
  role: "'admin' | 'member'",
  "remark?": "string <= 50",
}).narrow((d, ctx) => d.password === d.confirm ||
  ctx.reject({ message: "两次密码不一致", relativePath: ["confirm"] }));
```

真正会咬人的是三处行为差异，全部实测确认：

1. **未声明的键**：ArkType 默认**保留**（`onUndeclaredKey: "ignore"`），Zod `z.object` 默认 strip。要和 Zod 对齐，得 `configure({ onUndeclaredKey: "delete" })`，代价是输出要复制对象，实测慢约 10%（两轮：26.3/29.7ns → 29.1/32.7ns）。
2. **`{ remark: undefined }`**：Zod `.optional()` 收；ArkType 默认按 `exactOptionalPropertyTypes` 的读法**拒收**，报 `must be a string`。老代码里手动塞 undefined 的写法会当场挂掉。
3. **接 react-hook-form**：`@hookform/resolvers@7.0.10` 的 `standardSchemaResolver` 两边都能直接吃（Standard Schema 的 path 都是字符串键数组，形如 `["username"]`），errors 结构同形。但同一份非法输入，Zod 报 4 条、ArkType 只报 3 条——`.narrow()` 要等所有键都通过才跑，password 自己报错时「两次密码不一致」就不出现了。另外两边 error 的 `type` 字段都是空字符串，别指望拿它区分错误类型。

[为什么重要] 迁移的工作量不在改语法，而在这些默认值语义的缝里——用户看到的报错条数、表单联动提示的时机，都会变。

## 五、迁移代价清单

按「改起来最疼」排序，每条写清会怎么坏、怎么改：

1. **可选/undefined 语义**。坏：`{ remark: undefined }` 直接校验失败。改：在配置模块里设 `exactOptionalPropertyTypes: false`。
2. **校验变同步**。ArkType 没有 async schema，官方说法是「An async .refine() moves out of the schema」。更狠的是实测：往 `.narrow()` 里塞 `async (s) => false` 不报错、**恒通过**（Promise 是 truthy）——TS 签名能拦一部分，JS 项目里就是静默放行。改：异步检查（如「用户名是否已存在」）挪到 schema 之外两段式跑，迁移完把「本该失败的用例」全量回归一遍。
3. **跨字段 narrow 在所有键通过后才跑**。坏：报错变少、出现得更晚，RHF 里 confirm 的 error 整条消失。改：接受它，或在展示层补联动提示。
4. **默认文案换成 ArkType 的**（`must be an email address` vs Zod 的 `Invalid email address`）。改：展示层重写，或 `configure({ by code })` 按错误码做映射；自己传的 message 不受影响。

还有一个文档里写了、但极容易漏掉的坑：`configure()` 必须在创建任何 Type **之前**调用，否则抛 ParseError；预编译时光 import 配置模块还不够，得在 `ark.json` 里写 `precompile.config` 指过去，配置才会进产物（我第一次构建就静默没生效）：

```ts
// arktype.config.ts —— 被所有建 Type 的模块最先 import
import { configure } from "arktype/config";
configure({ onUndeclaredKey: "delete", exactOptionalPropertyTypes: false });
```

```json
{ "precompile": { "config": "./src/arktype.config.ts" } }
```

动手前还有三道硬门槛：**Node ≥ 22.12**（`engines` 写死，Node 16/18 的老项目连 CLI 都跑不起来）、**TypeScript ≥ 5.5**、`@ark/aot` peer 依赖**精确锁 `arktype@3.0.2`** 必须成对升级。webpack 是官方支持的（vite/rollup/rspack/esbuild/Bun 都有），但有三条军规：ts-loader 开 `transpileOnly`、tsconfig `module` 得是 `esnext`、**validator 不能定义在 `.vue` 组件里**——Vue2 项目要把 schema 全抽到 `.ts` 模块。

别忘了「换」是有汇率的：官方给的构建时间数据，1012 个 Type 的应用，Vite 冷生产构建从 414ms 涨到 7.3s，esbuild 改一行后的 watch 重建从 57ms 涨到 1.7s；92 个 Type 时额外开销约 1s 上下。schema 越多，每天在构建上多等的时间越多。

[为什么重要] 迁移成本的大头从来不是改 schema 语法，而是这些默认行为、工具链约束和构建链路上的隐性支出——它们决定的是团队半年后还愿不愿意维护这套东西。

最后一个现实数据：`@ark/aot` 周下载只有 1,761 次（arktype 本体 305 万、zod 4.4 亿）——3.0 刚发布，预编译这条路目前几乎没人走过。

## 六、结论：三条判据

不给「看情况」，给三条能直接套的规则：

1. **schema 在构建期完全静态，且校验在热路径上**（大表单、批量导入、高频接口入参、冷启动敏感的 CLI/Serverless）→ 值得迁，但预期收益主要是启动（10× 级）和包体积，稳态校验只快个位数百分比。
2. **schema 由运行时数据决定**（后端下发的表单规则、低代码配置、多租户自定义校验）→ 别迁，预编译的前提不成立，收益归零还白添一个构建步骤。
3. **Node 升不到 22.12 的老项目** → 先别动。如果校验真是瓶颈，最便宜的路是给现有 Zod 4（4.5+）上 `z.compile`——实测它和预编译 ArkType 只差 1.0–1.1×，改动只有一行 import。

一句话收尾：15× 是拿构建期的时间换运行时的时间——它换得到冷启动和包体积，换不到架构层面的问题；而你的表单卡不卡，多半也不是校验库决定的。

## 参考

- ArkType 3.0 发布博客（15×/5.3×/ajv 8-of-15 原始表述）：https://arktype.io/docs/blog/3.0
- ArkType 预编译概览（动态 vs 预编译、parseSafe 184 vs 200、917B vs 98kB、构建时间）：https://arktype.io/docs/precompile
- ArkType 基准页（32 用例、27 场景表、基准纪律，Standings 2026-11-19）：https://arktype.io/docs/precompile/benchmarks
- `@ark/aot` 安装与打包器支持矩阵（Node ≥ 22.12、webpack 三条坑、.vue 限制）：https://arktype.io/docs/precompile/setup
- ArkType 迁移指引（Defaults that differ、onUndeclaredKey 对应关系、同步校验）：https://arktype.io/docs/migrating
- ArkType 配置文档（onUndeclaredKey、exactOptionalPropertyTypes、configure 时机）：https://arktype.io/docs/configuration
- Zod AOT 编译（z.compile、import "zod/compile"）：https://zod.dev/compile
- Zod 4.5 博客（z.compile 引入与官方对比图）：https://zod.dev/blog/zod-4-5
- react-hook-form resolver：https://react-hook-form.com/docs/useform#resolver
- npm 周下载量 API（2026-11-26 ~ 12-02）：https://api.npmjs.org/downloads/point/last-week/arktype 等
- 本文所有「实测」数据在本机 Node v26.12.1 / Windows 下跑于 arktype@3.0.2、@ark/aot@3.0.2、zod@4.6.7、@hookform/resolvers@7.0.10，脚本随调研文档 verify/ 目录可复跑。
