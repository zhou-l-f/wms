# 项目指令

## 后端技能文档索引

先读总入口 [backend-engineering](./docs/agents/backend-engineering.md)，再按任务只读对应专项文档：

| 任务 | 文档 | 用途 |
| --- | --- | --- |
| 任务分流、通用要求、已有能力复用 | [backend-engineering](./docs/agents/backend-engineering.md) | 后端总入口，判断任务类型和必读规则 |
| 新增标准单表 CRUD，补全 entity/bo/vo/mapper/service/controller | [backend-crud](./docs/agents/backend-crud.md) | 分层结构、默认方法、查询与接口约定 |
| 修改 `system`、`workflow` 等已有复杂模块 | [backend-module-enhancement](./docs/agents/backend-module-enhancement.md) | 增量增强，保留权限、事务、缓存、导入导出与校验 |
| MPJ 联表、`@DataPermission`、复杂分页、数据范围控制 | [backend-query-permission](./docs/agents/backend-query-permission.md) | 联表写法、数据权限与复杂查询约定 |
| 修改 `ruoyi-common` 公共能力（mybatis、translation、json、excel、oss、redis、web、encrypt） | [backend-common-infrastructure](./docs/agents/backend-common-infrastructure.md) | 公共 API 兼容与模块内风格一致 |
| 仅补充或修正 JavaDoc | [backend-javadoc](./docs/agents/backend-javadoc.md) | 注释范围、风格、常见错注释 |

使用要点：

- 文档中引用的 `.claude/agents/...` 在本仓库对应 `docs/agents/...`。
- 规则、generator 模板与真实代码冲突时，以当前模块真实代码为准，其次公共基础设施，最后 generator 模板。
- 修改前先读当前模块最近似实现；新增工具类或通用辅助方法前，先完成总入口的“已有能力复用”流程。
- 需同步前端时，先确认目标工程为 Vue 还是 React，并核对其现有 API、types、页面及 generator 模板，保持路由、返回结构和日期范围参数一致。
