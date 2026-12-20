---
name: deepdivination-webmcp
description: Use DeepDivination's website tools from a compatible browser agent to look up a consented chart, prepare or run analyses, and read results. Use when the user asks to set up DeepDivination WebMCP or work with an authorized chart.
---

# DeepDivination WebMCP

DeepDivination 是用于探索不同命理体系及其统计结果的研究工具。这个 Skill 教 Agent 使用网站当前页面上公开给它的工具，不安装扩展、不提供远程 MCP 服务器、不要求把 API Key 写进提示词，也不承诺任何分析权限或免费额度。

## 第一次连接

1. 打开 [DeepDivination](https://www.deepdivination.com/) 的官方网页。使用支持网站 WebMCP 的浏览器及 Agent，并让 Agent 使用**同一个页面和同一个浏览器会话**。能打开网页、能点按钮，不等于能调用 WebMCP。
2. 在网页「系统设置 → WebMCP」查看注册状态。如果需要登录或开权限，请用户在官方网页完成。由用户亲自决定是否同意：建议首次用**指定档案**，只选一个合成测试档案或用户明确允许的档案；「当前选中人物」会随切换变化，「全部当前及未来档案」不是默认选择。
3. 如果网页提示全局 AI 工具未开启、某个工具未启用或缺少功能权限，请只提示用户检查对应设置。不要代开、扩大授权或假装已有权限。如果正式站未出现 WebMCP 菜单，不跳去测试站，也不承诺功能已部署。
4. 在该页面调用浏览器客户端的**网站工具发现功能**。以实际列出来的名称及参数为准。若网页显示已注册、客户端却列不出来或只列出部分，报告网页状态与客户端状态的区别；可在同一授权标签页重新发现一次。仍不行就停，不用隐藏接口、脚本、页面抓取或别的浏览器会话绕过去。
5. 首次只验证连接，不读档案：若已发现 `get_tool_capabilities`，可用 `{"tech":"bazi"}` 查看当前可用的八字工具说明。否则只报告能否发现工具，不替用户提交分析或读取档案。

## 按用户的请求选工具

| 想做什么 | 怎么用 |
| --- | --- |
| 查一个明确指定的人 | 已知并已授权的档案 ID 优先。需要按名字找时，用网页当前声明的档案查询工具；同名请用户选，不列出整个档案库来猜。 |
| 看盘面或问某个盘面事实 | 选对应体系的取盘工具。只取回答问题需要的档案与结果，不把私人数据贴到公共仓库或第三方服务。 |
| 准备可以编辑的条件 | 四大分析支持时用 `operation: "prepare"`。这只生成配置，不是计算结果，不保存预设。 |
| 真正统计、评分或检索 | 用户明确要求计算，且人物、时段和条件都清楚后，用对应的 `run_natal_analysis`、`run_single_profile_analysis`、`run_event_analysis` 或 `run_astro_search`，使用当前工具声明及权限。参数不确定时，才选用已发现的 `get_analysis_capabilities` 查询具体模式。 |
| 看结果细节 | 优先用 `run_*` 已返回的内容。只有信息不足时，用本页真实返回的结果引用和网页当前声明的明细工具；不要把它作为固定后续步骤，不要为了翻明细而重算。配置预览不是证据，部分覆盖时零命中不代表不存在。 |

## 停下来问用户的情况

- 要求登录、授予更多数据访问权、输入敏感资料、保存档案或预设、开通付费功能：先停，等用户明确同意。尤其是 `create_user_profile` 会真实新建并保存一份档案，不可拿来做连通性测试。
- 用户没有指定哪份档案，或只要求「连上」「看看怎么用」：只做工具发现或无档案验证。
- 启用 WebMCP 可能把本次调用的数据交给外部 AI 服务。不读取用户没有明确允许的资料，不提交账号密钥、登录验证码或私人备注。任务结束后提醒用户可以从原设置关闭授权。
- 不把命理分析当作科学预测或高风险决策依据。只报告实际观察到的工具、调用状态与限制，不编造输出。

## 参考

- [官网](https://www.deepdivination.com/)
- [Chrome 的 WebMCP 说明](https://developer.chrome.com/docs/ai/webmcp)
