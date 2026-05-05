# TouchDesigner 中文 AI 助手

TouchDesigner 中文 AI 助手是一个面向 TouchDesigner 用户的中文问答与节点示例插件。它提供左侧 AI 对话、右侧中文示例库、当前节点诊断、长回复滚轮查看、作者链接、社群二维码和自愿打赏入口。

## 内容

- `release/TD中文助手V0.3.tox`：可直接拖入 TouchDesigner 使用的发布版组件。
- `data/`：中文节点示例库 CSV 数据。
- `docs/extraction.md`：示例库整理说明。

## 使用

1. 下载 `release/TD中文助手V0.3.tox`。
2. 把 `.tox` 拖入 TouchDesigner 工程。
3. 打开 `TDAssistant` 参数页，在 `API` 页面填写你自己的 API Key、API 地址和模型名称。
4. 在 `Actions` 页面点击 `打开问答面板`。
5. 左侧可以问答，右侧可以搜索中文示例库。
6. AI 回复很长时，把鼠标放在对话区，用滚轮上下查看历史内容。

## 注意

- 发布包已清空作者本机 API Key 和测试聊天记录。
- 用户必须填写自己的 API Key。
- 不要把私人 API Key 提交到公开仓库。
- `Links` 页面包含 B 站、小红书、社群二维码和自愿打赏入口。
- 本公开仓库不包含展开源码目录；源码请在私有仓库或本地备份中维护。

## 版本

当前版本：v0.3
