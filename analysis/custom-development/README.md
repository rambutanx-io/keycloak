# Keycloak 二次开发

[源码阅读总入口](../README.md) · [Provider 与 SPI 生命周期](../business-domains/24-provider-spi.md) · [应用流程](../application-flows/README.md) · [测试指南](../10-tests.md)

这里记录基于当前仓库进行产品定制时的技术选择，区分**现有配置、服务端扩展和需要维护的源码改造**。
每篇先从业务约束选择方案，再追踪实际调用链，最后列出兼容性、回退和验收要求。
文中的拟议接口与配置不是当前 Keycloak 已提供的功能。

## 专题索引

| 专题 | 适用需求 | 建议从哪里开始 |
| --- | --- | --- |
| [01｜自定义用户 ID 生成策略](01-user-id-generation.md) | 企业统一编号、历史账号迁移、指定渠道开户、统一新用户主键规则 | 先分清 `USER_ENTITY.ID`、OIDC `sub` 与企业 `uid` |

## 按改造范围选择方案

- **应用需要企业编号**：先看 [User Profile 与令牌映射](01-user-id-generation.md#business-id)，不更改主键。
- **已有用户迁移或 HR 代建账号**：比较[显式指定 ID 的两条路径](01-user-id-generation.md#explicit-id)，不要把导入 API 当作普通创建 API。
- **所有本地新用户都要改变生成策略**：评估[独立用户 ID 生成 SPI 提案](01-user-id-generation.md#generator-spi)，确认自主维护的范围。
- **外部目录继续管理身份**：结合[用户联邦](../15-user-federation.md)与[存储 ID 的约束](01-user-id-generation.md#constraints)，先判断是否存在本地用户记录。
