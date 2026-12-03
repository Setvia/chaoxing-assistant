# 超星学习通助手（大模型版）

基于 [超星学习通满分助手](https://greasyfork.org/zh-CN/scripts/436994) 改造的 Tampermonkey 用户脚本：**去掉题库授权码与第三方付费接口，改为调用你自己的大模型 API 答题**，无广告、无付费、无内置题库。

> 本项目仅为个人技术学习而对开源脚本所做的**二次修改**，作者**不提供任何大模型服务、账号、API Key、题库或代答服务**，也不对使用者的学业诚信问题承担责任。仅供学习交流，请遵守所在学校的学术规范。**使用者应在完成学习研究后 24 小时内卸载本脚本，并清除其在 Tampermonkey 中保存的配置（含 API Key）；不得将其用于实际课程考核或长期留存。** 使用前请阅读文末[免责声明与责任限制](#免责声明与责任限制)。

---

## 特性

- **大模型答题**：题目直接发给自配的模型接口，不再请求任何题库服务，也不需要购买授权码。
- **多协议支持**：OpenAI Chat Completions、OpenAI Responses、Anthropic Messages、Google Gemini、Ollama 本地模型。
- **提供方预设**：填写 `deepseek` / `openai` / `moonshot` / `qwen` / `zhipu` / `siliconflow` / `ollama` 等标识，接口地址可自动补全。
- **题型适配**：单选、多选、判断、填空、简答/名词解释/论述/计算，自动把模型输出转换成页面能识别的格式（选项文本、正确/错误、多空拆分）。
- **可视化配置**：页面右侧浮层面板，改完自动保存，无需改代码。
- **自动任务**：章节测验、作业、考试页面自动答题；视频/音频静音倍速播放、任务点自动跳转、可选自动提交。
- **失败可见**：请求出错时在「模型返回」里直接显示原因（HTTP 状态码、超时等），不会静默失败。

## 与原版的区别

| 项目 | 原版 2.1.7 | 本版 3.0.0 |
| --- | --- | --- |
| 答案来源 | 题库海、一之题库、言溪题库、muketool 等第三方题库 | 仅你自己配置的大模型接口 |
| 授权码 | 需购买题库秘钥，未填则全部“暂无答案” | 已移除，无任何秘钥概念 |
| 广告 / 付费 | 声明含第三方广告与付费接口 | 已删除相关声明与入口 |
| 自动更新 | `@downloadURL` 指向 Greasyfork，会覆盖本地改动 | 已禁用，改动不会被覆盖 |
| 网络权限 | 仅放行 4 个题库域名 | `@connect *`，支持任意自建或中转地址 |

## 安装

1. 浏览器安装 [Tampermonkey](https://www.tampermonkey.net/)（Chrome / Edge 等 Chromium 内核浏览器）。
2. 任选一种方式安装：
   - **一键安装**：点击 [chaoxing-assistant.user.js](https://raw.githubusercontent.com/Setvia/chaoxing-assistant/main/chaoxing-assistant.user.js)，Tampermonkey 会弹出安装页，点「安装」即可；
   - **手动安装**：打开 Tampermonkey 管理面板 →「添加新脚本」，把 `chaoxing-assistant.user.js` 的内容全部粘贴进去并保存；
   - **拖拽安装**：把仓库里的 `chaoxing-assistant.user.js` 直接拖进 Tampermonkey 管理面板。
3. 打开学习通（`*.chaoxing.com`）任意课程页面，右侧出现「满分助手」浮层即安装成功。

## 配置

点击浮层右上角 **大模型设置** →「大模型接口 / 基础」，填写以下字段，修改后自动保存，刷新页面生效。

| 字段 | 说明 |
| --- | --- |
| 通用间隔(秒) | 脚本任务之间、页面切换的等待时间，默认 3 |
| 答题间隔(秒) | 每题之间的停顿，太快容易触发风控，默认 3 |
| 提供方 ID | 标识兼预设，如 `deepseek`、`openai`、`moonshot`、`qwen`、`zhipu`、`siliconflow`、`ollama`、`lmstudio`；接口地址留空时按此补全 |
| 接口地址 | 如 `https://api.deepseek.com`；只写到 `/v1` 也可以，脚本会自动补齐协议路径 |
| API KEY | 仅保存在本地 Tampermonkey 存储中，不会上传；Ollama 等本地模型可留空 |
| 调用协议 | `openai`、`openai-responses`、`anthropic`、`gemini`、`ollama`；留空则按接口地址自动推断 |
| 模型名称 | **必填**，填厂商文档中的当前模型 ID，如 `deepseek-flash`、`gpt-6.2-astra`、`glm-5.4` |

### 常见服务商配置示例

> 各厂商的模型 ID 迭代很快，旧 ID 会下线并返回 `model not found`。下表**于 2026-12-03 逐个核对过官方文档**，但仅作起步参考；实际使用前请先看一眼对应厂商的模型列表。

| 提供方 ID | 接口地址 | 调用协议 | 模型名称（2026-12 核实） | 官方模型列表 |
| --- | --- | --- | --- | --- |
| `deepseek` | `https://api.deepseek.com` | `openai` | `deepseek-flash`、`deepseek-v4-pro` | [Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing) |
| `openai` | `https://api.openai.com/v1` | `openai` | `gpt-6.2-astra`、`gpt-6.2-sol`、`gpt-6-luna` | [Models](https://platform.openai.com/docs/models) |
| `anthropic` | `https://api.anthropic.com` | `anthropic` | `claude-opus-5-5`、`claude-sonnet-5-5`、`claude-haiku-5-5` | [Models overview](https://docs.claude.com/en/docs/about-claude/models/overview) |
| `gemini` | `https://generativelanguage.googleapis.com` | `gemini` | `gemini-3.8-flash` | [Models](https://ai.google.dev/gemini-api/docs/models) |
| `moonshot` | `https://api.moonshot.cn/v1` | `openai` | `kimi-k3.1-pro`、`kimi-k3` | [模型与定价](https://platform.moonshot.cn/docs/pricing/chat) |
| `qwen` | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `openai` | `qwen4-max`、`qwen3.8-flash` | [Model Studio 模型列表](https://www.alibabacloud.com/help/en/model-studio/models) |
| `zhipu` | `https://open.bigmodel.cn/api/paas/v4` | `openai` | `glm-5.4` | [模型概览](https://docs.bigmodel.cn/cn/guide/start/model-overview) |
| `siliconflow` | `https://api.siliconflow.cn/v1` | `openai` | 以官网模型广场为准 | [模型广场](https://cloud.siliconflow.cn/models) |
| `ollama` | `http://localhost:11434` | `ollama` | 以 `ollama list` 为准（本地已拉取的模型） | [Library](https://ollama.com/library) |

> 自建中转或聚合站：提供方 ID 随便填，接口地址写完整地址，调用协议按中转站兼容的格式选 `openai` 即可；模型名直接用中转站文档里的 ID。

## 使用

1. 进入「章节测验 / 作业 / 考试」页面，脚本会自动读取题目并开始作答。
2. 浮层「运行状态」显示进度，「模型返回」可展开查看每题的模型原始答案与是否写入成功。
3. 「章节」页签里可开关：自动答题、自动视频、自动切换、自动提交、最低正确率（正确率低于该值时不自动提交）。
4. 「作业/考试配置」里可开关考试自动切换。

答题流程：读取 DOM 中的题干与选项 → 组装提示词 → 调用配置的接口 → 解析返回的 JSON → 按题型写入页面（点击选项 / 写入 UEditor）→ 视开关决定是否提交。

## 常见问题

**一直显示「未填写接口地址」**
接口地址与提供方 ID 都为空。至少填一个，或写一个能识别的提供方 ID。

**HTTP 401 / 403**
API KEY 错误、未开通该模型，或中转站要求额外的自定义头。

**请求超时**
默认超时 60 秒。国内访问官方接口可能需要代理或换用中转地址。

**模型返回为空 / 解析失败**
部分模型不遵守 JSON 输出要求。换一个指令跟随能力更强的模型，或改用 `openai` 协议并选择支持 JSON 输出的模型。

**简答题没有写入**
编辑器（UEditor）尚未加载完成，或该题 textarea 数量与答案数量不一致；可提高「答题间隔」后重试。

**页面加载了但浮层不出现**
确认脚本已启用，且当前域名在 `@match` 列表中；部分学校使用自有域名（如 `*.edu.cn`）已包含在内。

## 目录结构

```
chaoxing-assistant/
├── chaoxing-assistant.user.js   # 用户脚本本体（.user.js 后缀，可被 Tampermonkey 直接识别安装）
├── README.md
└── LICENSE
```

## 更新日志

### 3.0.0
- 移除全部第三方题库接口、授权码与付费入口
- 新增「提供方 ID / 接口地址 / API KEY / 调用协议 / 模型名称」配置项
- 实现 OpenAI、OpenAI Responses、Anthropic、Gemini、Ollama 五种调用协议
- 单选/多选答案支持字母与选项原文两种形式；判断题归一化为“正确/错误”；多空填空按 `|` 拆分
- 请求失败原因回显到面板
- 禁用脚本自动更新，删除广告与付费声明

## 致谢

- 原脚本：[超星学习通满分助手](https://greasyfork.org/zh-CN/scripts/436994) by shushoujiu
- 界面基于 Vue 3 + Pinia + Element Plus（CDN 引入）

## 免责声明与责任限制

**一、项目性质**
本项目是对第三方开源脚本「超星学习通满分助手」（作者 shushoujiu）的二次修改版本（derivative work）。修改内容仅限于：移除原脚本内置的第三方题库接口、授权码与广告入口，改为由使用者自行配置的大模型接口。本项目与原脚本作者、超星学习通及其运营方均无隶属、合作或授权关系，未获得其认可或背书。

**二、不提供任何服务**
作者不提供、不代理、不转售任何大模型 API、账号、API Key、算力、网络代理、题库或代答服务，也不从中收取任何费用。脚本运行时的全部模型调用均由使用者自行填写的第三方服务完成，相关费用、服务条款与合规义务由使用者与该服务商之间解决，与作者无关。

**三、学业诚信**
本项目仅用于浏览器脚本技术的学习与研究。使用者应自行确认其使用行为符合所在学校、考试机构或课程平台的学术规范与考试纪律。因使用本工具或本工具生成的答案而产生的任何学术不端认定、成绩作废、纪律处分、学籍处理或其他后果，均由使用者自行承担，作者不承担任何责任。

**四、合法使用**
使用者不得将本项目用于任何违反法律法规的用途，并应遵守目标网站的服务条款与 robots 协议。因违反上述规定导致的账号封禁、数据丢失、民事或行政责任，由使用者自行承担。

**五、无担保**
本项目按 MIT 协议「AS IS」提供，不附带任何明示或默示担保，包括但不限于可用性、准确性、适销性与特定用途适用性。大模型生成的答案可能错误或过时，作者不对答案质量、评分结果负责。

**六、责任限制**
在适用法律允许的最大范围内，作者不对因使用或无法使用本项目而产生的任何直接、间接、偶然、特殊或后果性损失（包括但不限于成绩损失、数据丢失、账号封禁、第三方索赔）承担赔偿责任。

**七、权利归属**
「超星」「学习通」等名称、商标及相关内容归其权利人所有。本项目仅为技术示例，若权利人认为内容侵犯其合法权益，可通过仓库 Issue 联系，作者将及时处理（包括删除相关内容）。

**八、声明效力**
本声明不构成法律意见。若本声明的任何条款被认定无效，不影响其余条款的效力。

## 许可

[MIT](LICENSE)
