# 创作者权利 Agent 技术蓝图

[English](README.md) | 简体中文

这是一套平台无关的对话式工作流参考设计，用于帮助创作者整理创作主张、版本历史、支持材料、用户确认和提交准备情况。

本仓库只提供技术蓝图，不登记权利、不签发证书、不验证权属、不连接真实服务商，也不提供法律意见。

## 参考流程

1. 识别创作者目标和作品类别。
2. 收集最少必要的作品、申请主体和权利主体信息。
3. 创建可版本化的草稿。
4. 生成并确认用户声明。
5. 根据作品类型生成创作阶段材料清单。
6. 在对话工作流内接收和绑定材料。
7. 通过确定性工具计算费用输入。
8. 完整预览全部提交字段。
9. 提交前获取针对当前草稿版本的明确确认。
10. 只交付后端真实返回的结果。

## 仓库结构

- [`docs/architecture.zh-CN.md`](docs/architecture.zh-CN.md)：模型、策略、存储和适配器的责任分离。
- [`docs/workflow.zh-CN.md`](docs/workflow.zh-CN.md)：状态机和确认边界。
- [`prompts/system-policy.zh-CN.md`](prompts/system-policy.zh-CN.md)：最小编排策略。
- `schemas/rights-case.schema.json`：案件状态 Schema。
- `schemas/material.schema.json`：材料元数据与绑定 Schema。
- `examples/demo-case.json`：完全虚构的文字作品示例。
- [`tests/scenarios.zh-CN.md`](tests/scenarios.zh-CN.md)：功能与安全测试集。
- [`SECURITY.zh-CN.md`](SECURITY.zh-CN.md)：安全说明。
- [`CONTRIBUTING.zh-CN.md`](CONTRIBUTING.zh-CN.md)：中文贡献指南。

JSON Schema 的字段名保持英文，保证实现侧只有一套稳定契约。

## 设计原则

- 用户填写的权属信息属于用户主张，不等于已经验证的法律结论。
- 模型不能仅凭用户持有某个文件，就判断其拥有相关权利。
- 草稿创建、材料绑定、费用计算、提交和交付都必须是后端工具。
- 提交前必须展示完整预览，并获取针对当前版本的明确确认。
- 演示模式不得编造证书、摘要值、提交回执或处理状态。
- 生产环境应最小化处理敏感文件，并提供加密、权限、保留期限和删除机制。

## 不包含的能力

- 法律意见、争议解决或侵权判断。
- 自动公开用户的未发布作品。
- 未经单独明确同意，把用户作品用于模型训练。
- 连接特定登记、认证或权利服务平台。

## 许可证

MIT，详见 `LICENSE`。
