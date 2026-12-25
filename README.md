# dsh-checkin-workbuddy

WorkBuddy + Trae 每日签到快捷按钮（DSH bundle 插件，纯客户端）。

在输入框下方工具行（`conversation.input.left` 座位）常驻一个「签到」按钮。
点击后并行完成：

- WorkBuddy 国内版：POST 到 [dsh-connect-workbuddy](https://github.com/dingminhua/dsh-connect-workbuddy)
  的 `POST /plugins/dsh-connect-workbuddy/checkin?region=cn`
- Trae 国内版：经 [dsh-connect-trae](https://github.com/dingminhua/dsh-connect-trae)
  的账号刷新、签到和账号状态路由完成签到（未安装 Trae 连接器或没有国内版账号时自动跳过）

结果合并显示在按钮旁，WorkBuddy 在前、Trae 在后。

English: a one-click daily check-in button for WorkBuddy and Trae pinned to the DSH composer tool row. It calls the check-in routes provided by dsh-connect-workbuddy and, when installed, dsh-connect-trae, and shows the combined result next to the button.

## 功能

- 「签到」按钮常驻输入框下方工具行，无需打开插件设置页
- 一次点击并行签到 WorkBuddy + Trae（均为国内版），逐项显示结果
- WorkBuddy 结果显示已签/积分/连签天数；Trae 结果显示已签/加分/失败
- **已签状态跨会话保留**：退出 DSH、切换对话后按钮仍显示「已签到」，次日自动复位（本地日期戳 + 上游状态对账）
- 未安装 Trae 连接器或没有国内版账号时，自动跳过 Trae，不影响 WorkBuddy 签到
- 纯客户端插件：不改宿主行为、不存任何持久配置

## 安装

前提：

- 已安装 [DSH](https://github.com/deepseek-ai/DeepSeek-Harness) 桌面版
- 必装 [dsh-connect-workbuddy](https://github.com/dingminhua/dsh-connect-workbuddy)（提供 WorkBuddy 签到路由）
- 可选 [dsh-connect-trae](https://github.com/dingminhua/dsh-connect-trae)（提供 Trae 签到路由；不装则只签 WorkBuddy）

在 DSH 插件页「添加插件」中填入本仓库地址：

```
github:Andyfree-98/dsh-checkin-workbuddy
```

或使用 CLI：

```
dsh plugin add github:Andyfree-98/dsh-checkin-workbuddy
```

安装后重启 DSH，按钮出现在输入框下方工具行。

## 配置

- 区域：仅支持国内版 `cn`。WorkBuddy 签到固定请求 `cn`；Trae 会选取账号列表中已选中的国内版账号（否则取第一个国内版账号）。
- 国际版账号不参与本插件签到。WorkBuddy 签到活动未开启（409）时会在结果中提示「签到活动未开启」。
- 按钮的「已签到」禁用状态依据 WorkBuddy 的当日签到状态；Trae 的签到结果会在消息中单独显示。

## 工作原理

- 插件注册到 `conversation.input.left` 座位（composer 工具行），渲染一个 React 按钮
- 点击后并行请求：
  - WorkBuddy：`POST /plugins/dsh-connect-workbuddy/checkin?region=cn`，读取
    `{alreadyCheckedIn, claim: {credit}, checkin: {streakDays, ...}}`
  - Trae：`POST /plugins/dsh-connect-trae/accounts/refresh?region=cn` 取得国内版账号后，
    调用 `POST /plugins/dsh-connect-trae/checkin?region=cn`，再用
    `GET /plugins/dsh-connect-trae/account-status?region=cn&accountId=...` 读取加分
- 所有请求都是同源 loopback 请求，直接带当前页面 Origin

## 卸载

在插件页停用/移除即可，无任何持久配置残留。

## License

MIT
