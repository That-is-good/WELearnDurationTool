# WELearn 助手 — 挂时长 / 自动答题

基于 Python + Tkinter 的 WELearn（随行课堂 / sflep）桌面工具，包含两个独立功能：

- **挂时长**：纯 HTTP 心跳，只更新学习时长，不写答案、不动分数。
- **自动答题**：用 Playwright 打开真实课程页，注入脚本自动作答并提交，可按设定正确率随机改错。

---

## 功能特性

### 通用

- **三种登录方式**
  - Playwright 弹出真实浏览器登录（可手动处理滑块）
  - 读取本地 `cookies.json` / `welearn_cookie.txt`
  - 手动粘贴 Cookie 字符串
- **自动探测** `uid` / `classid`
- **自动抓取课程 SCO 结构**（解析 `StudyCourse.aspx`，按 Unit 分组并缓存到 `scos_cache.json`）
- **按单元或全部** 执行
- **实时日志 + 一键停止**

### 挂时长

- 只发送心跳 `keepsco_with_getticket_with_updatecmitime` 更新 `total_time`
- **不写 `setscoinfo` / `interactions` / `score`**，避免污染答题记录
- 可设置每 SCO 停留时间、随机抖动
- **多账号并发**：不同账号之间并发，同一账号内部严格串行
- 风控检测：`isPausing`（账号锁定）、`checkNoCaptcha`（滑块）

### 自动答题

- 浏览器**零点击、零输入**：只负责加载课件，答案与提交由注入脚本完成
- 在课程 SPA 内部切页（`pathInfo` / `apiService.goto`），不重新加载页面
- 自动处理提交确认框，监听 `setscoinfo` 确认提交成功
- **正确率可调**：按跨页累计误差控制错题比例
- 视频 / 听力页自动跳过

---

## 依赖安装

```bash
pip install requests

# 浏览器登录 + 自动答题需要
pip install playwright
playwright install chromium
```

> 若使用 Edge 通道登录，需要系统已安装 Microsoft Edge；否则可把源码里的 `channel="msedge"` 改成 `channel="chrome"`，或删掉该参数使用 Playwright 自带 Chromium。
>
> Release 版主要面向 Windows。

---

## 快速开始

```bash
python main.py
```

![示例](./exampleImg/main.png)

界面从上到下依次为：**① 登录**、**② 课程参数**、**功能标签页**、**进度 / 停止**、**日志**。

### ① 登录

| 按钮 | 说明 |
|------|------|
| **浏览器登录** | 弹出浏览器，自动填账号密码并提交；出现滑块请手动完成。成功后保存 `cookies.json` 并回填 Cookie |
| **读取本地 Cookie** | 从 `cookies.json` 或 `welearn_cookie.txt` 读取 |
| **验证登录** | 验证 Cookie 有效性，探测 uid/classid 并抓取 SCO 结构 |

> 使用「自动答题」前必须先点一次「验证登录」，拿到真实的 SCO 列表。

### ② 课程参数（两种模式共用）

| 字段 | 说明 |
|------|------|
| **Unit** | 选择单元（登录后自动更新为实际抓到的单元），或选「全部」 |
| **课程 ID (cid)** | 见下方「如何获取 cid」 |
| **班级 ID (classid)** | 一般自动探测，可留默认 |
| **用户 ID (uid)** | 单账号时可留空自动探测；多账号模式各自自动探测 |

### ⏱ 挂时长

| 字段 / 按钮 | 说明 |
|------|------|
| **每 SCO 停留(秒)** | 每个 SCO 挂机时长，默认 90 |
| **抖动(秒)** | 每个 SCO 额外随机 0~N 秒，降低规律性，默认 5 |
| **并发** | 多账号模式下**同时运行的账号数**；单账号时强制为 1 |
| **多账号 Cookie** | 每行一个账号 Cookie；留空则使用上方单个 Cookie |
| **开始挂机** | 开始执行 |
| **列出 SCO / 重抓 SCO** | 查看或重新抓取当前课程结构 |

### 📝 自动答题

| 字段 / 按钮 | 说明 |
|------|------|
| **正确率(%)** | 0~100，默认 100 |
| **开始自动答题** | 逐个 SCO 自动作答并提交 |

---

## 正确率怎么算

采用**跨页误差扩散**，不按单页题量做 `floor`：

```
累计误差 += (1 - 正确率)
累计误差 >= 1 时 → 本题答错，累计误差 -= 1
```

- 95%：前 19 题左右全对，累计到约第 20 题才错 1 题；10 题的小页通常全对
- 100%：全对
- 0%：全错
- 长期答错比例精确等于 `1 - 正确率`

这样避免出现「10 道判断题 + 95% → 每页强制错 1 题 → 整组 0 分」的问题。

---

## 自动答题的原理与范围

每个 SCO 的流程：

1. 用 Cookie 构造登录态
2. Playwright 打开 `StudyCourse.aspx?...&sco=第一个 SCO`
3. 在课程 SPA 内用 `pathInfo` / `apiService.goto` 切到目标 SCO
4. 找到包含 `et-item` 的课件帧，注入答题脚本
5. 读取题目 key → 填充 → `handleStatusChange` → `item.submit()`
6. 父页面发出 `setscoinfo`，完成提交
7. 处理下一个 SCO

### 适用范围（重要）

- 目前适配**新版视听说这类 `et-*` Angular 课件**（`et-choice` / `et-blank` / `et-tof` / `et-select` / `et-matching`）
- 其他教材或视频 / 听力页会提示「非 et-* 课件，跳过」
- 调度层（登录、抓 SCO、切页、提交监控、正确率）是通用的；换教材只需新增一个**课件适配器**，不用改调度逻辑

---

## 如何获取 cid

1. 登录 WELearn，进入目标课程页面。
2. 查看地址栏：

   ```
   https://welearn.sflep.com/course/courseinfo.aspx?cid=810
   ```

   ![示例](./exampleImg/uid.png)

3. `cid=` 后的数字即课程 ID。

> 默认 `cid=294`（全新版大学英语视听说教程 4），请按自己的课程替换。

---

## 如何获取 uid

1. 点击任意用户头像进入个人主页。
2. 查看地址栏：

   ```
   https://welearn.sflep.com/User/StuProfile.aspx?uid=114514
   ```

   ![示例](./exampleImg/cid.png)

3. `uid=` 后的数字即用户 ID。

> ⚠️ **只填写你自己的 uid。**
>
> 填写他人 uid 属于冒用身份，可能给他人账号带来异常记录或封禁风险，也可能牵连你自己。
>
> 正常情况下「验证登录」会自动探测，无需手动填写。

---

## 文件说明

| 文件 | 用途 |
|------|------|
| `main.py` | 主程序（GUI + 挂时长 + 自动答题调度） |
| `main.js` | 课件前端脚本，用于分析题目结构 / 编写适配器，不参与运行 |
| `WELearn Auto Fill.user.js` | Tampermonkey 单页答题脚本（旧版 / 备用） |
| `cookies.json` | Playwright 登录后保存的 Cookie（自动生成） |
| `welearn_cookie.txt` | 手动放置的 Cookie 字符串（可选） |
| `scos_cache.json` | 抓取到的课程 SCO 结构缓存（自动生成，按 cid 分组） |
| `exampleImg/` | README 截图 |

---

## 常见问题

**Q：验证登录失败？**
A：Cookie 可能过期，重新用「浏览器登录」获取，或更新 `cookies.json`。

**Q：抓不到 SCO？**
A：可能是课程结构特殊（没有 Unit 标记），脚本会把 SCO 归到 unit 0；也可点「重抓 SCO」查看日志。

**Q：提示「需要滑块验证」/「账号被锁定」？**
A：平台风控触发。降低并发、增大抖动，休息一段时间再试。多账号模式下只有触发的那个账号停止。

**Q：挂时长会清掉分数吗？**
A：挂时长不写 `setscoinfo` / `interactions`，理论上不影响分数。若有异常，请检查是否同时使用了其他会写分数的脚本。

**Q：自动答题提示「非 et-* 课件，跳过」？**
A：该页不是当前适配器支持的课件类型（视频、听力或其他教材）。需要为该教材新增适配器。

**Q：自动答题时手动操作了浏览器？**
A：脚本会尝试恢复（检测页面被切走会重新打开、执行上下文失效会重试），但建议运行期间不要手动点课程树或提交按钮。

---

## 免责声明

本工具仅供学习与个人账号的自动化实践使用。请勿用于：

- 冒用他人账号（包括填写他人的 uid）
- 代刷、售卖挂机或代做服务等商业用途
- 任何违反学校或平台规定的行为

使用本工具所产生的一切后果由使用者自行承担。
