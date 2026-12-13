# Ingenious 工作流引擎（v2 · 已停止迭代）

> ⚠️ **重要声明：Ingenious v2 已停止迭代。**
> 本版本不再新增功能、不再跟进新特性需求，仅作为历史版本存档保留。
> 新项目请直接使用 **v3（Madong Workflow）**，仓库地址见下方「v3 迁移指引」。

<p align="center">
    <a href="https://gitee.com/ingenstream/ingenious/blob/master/LICENSE"><img src="https://img.shields.io/static/v1?label=License&message=Apache%202.0&color=blue"></a>
    <a href="#"><img src="https://compass.gitee.com/badge/sen9f094.svg" alt="OSS Compass Analyze" /></a>
    <a href="https://gitee.com/ingenstream/ingenious"><img src="https://img.shields.io/badge/Language-PHP8-orange?style=flat-square"></a>
    <a href="https://gitee.com/ingenstream/ingenious/stargazers"><img src="https://img.shields.io/gitee/stars/ingenstream/ingenious?theme=dark" alt="star"></a>
</p>

---

## 一、版本状态说明

| 项目 | 说明 |
| --- | --- |
| 当前状态 | 🛑 **停止迭代（End of Life）** |
| 维护范围 | 不新增功能、不跟进新需求；严重缺陷不保证修复 |
| 建议用途 | 仅在存量项目、历史学习、方案参考场景下使用 |
| 新项目选择 | 请使用 v3（Madong Workflow） |
| 分支说明 | `master` 为 v2 最终版，历史示例与在线演示不再维护 |

## 二、v3 迁移指引

v3 是本工作流引擎的后续版本，包名与命名空间已调整，**v2 与 v3 不兼容**，升级需按迁移文档改造。

| 项目 | v2（本仓库） | v3 |
| --- | --- | --- |
| 包名 | `madong/ingenious` | `madong/workflow` |
| 命名空间 | `madong\ingenious` | `madong\workflow` |
| PHP 要求 | PHP 8 | PHP 8.1+ |
| 仓库地址 | gitee.com/ingenstream/ingenious | Gitee：motion-code/workflow-engine<br>GitHub 镜像：madong-code/workflow-engine |
| 在线演示 | 已停止 | <https://v3.demo-flow.madong.tech/> |
| 状态 | 停止迭代 | 持续维护 |

**获取 v3 的官方入口：**

- 在线演示：<https://v3.demo-flow.madong.tech/>
- Gitee 仓库：<https://gitee.com/motion-code/workflow-engine>
- 官网：<https://www.madong.tech/>

> 说明：v1（`madong/ingenious`）与 v2 均为历史版本，早期仓库路径为 `ingenstream/ingenious`，已停止演进。

**迁移建议步骤：**

1. 在独立分支或新工程中引入 v3，先跑通最小流程（发起 → 审批 → 结束）。
2. 对照 v3 文档梳理差异点：包名/命名空间、流程定义存储结构、监听器与拦截器接口、权限配置方式。
3. 将业务侧对引擎的调用收敛到适配层，减少后续版本升级的改动面。
4. 存量流程数据迁移前先做备份与回滚预案，按流程定义分批灰度切换。

## 三、v2 项目介绍

Ingenious-v2 是基于 PHP 面向对象编程（OOP）设计的国产自研工作流引擎，面向企业级应用场景。设计上强调**轻量灵活**：各组件保持独立、职责清晰，同时可协同组合，具备良好的可扩展性，能够适配大型项目的复杂流程需求。

## 四、核心功能

**流程流转**

- 支持审批、回退、跳转、任意跳转等常规流转操作
- 支持任务转办与流程终止，流程可回到发起人手中

**会签**

- 串行会签与并行会签均支持，便于整合多参与方意见

**业务解耦**

- 业务项目可不依赖流程设计器独立开发，降低业务与流程的耦合度

**权限体系**

- 支持角色、部门、用户等多维度权限配置
- 支持动态权限

**扩展能力**

- 监听器、参数传递
- 互斥网关、并行网关等高级流程控制组件
- 自定义任务类型与前置/后置拦截器

**流程编排**

- 支持子流程与委托，提升流程可读性与可维护性

**调度与时限**

- 支持任务时限控制与超时自动处理
- 提供任务调度接口

**事件机制**

- 支持事件订阅，可在特定事件发生时执行自定义逻辑

**ORM 兼容**

- 可适配不同 ORM 框架，便于融入既有技术栈

## 五、技术特性

- **PHP 8 强类型**：采用严格模式开发，提升代码稳定性与可维护性
- **遵循 PSR 规范**：依赖版本跟随最新 PHP 开发标准
- **多框架适配**：ThinkPHP、Webman、Laravel、Hyperf 等
- **设计器兼容**：LogicFlow、AntV X6 等主流流程设计器

## 六、安装（v2，新项目不推荐）

```bash
composer require madong/ingenious
```

新项目请改用 v3：

```bash
composer require madong/workflow:^3.0
```

## 七、在线演示（v3）

> 🔗 体验地址：<https://v3.demo-flow.madong.tech/>
> 演示的是 **Ingenious v3（Madong Workflow）流程中心**，无需安装、无需本地部署，打开即可体验。

演示覆盖完整流程中心的业务场景：

- 工作台、发起申请
- 待办 / 已办 / 抄送
- 流程定义与流程设计
- 审批委托、流程监控

内置 5 条种子流程可直接试跑：请假、差旅报销、会签、并行分支、自定义节点。

**v3 安装与本地运行**

```bash
composer require madong/workflow:^3.0
```

包已发布至 Packagist，无需配置 VCS。Demo 目录提供开箱即跑的流程中心示例（PDO + 原生 SQL 存储、原生 PHP REST API、visual-flow 设计器直挂，无需 Node 构建链），具体启动命令以 v3 仓库 `README` 为准。

## 八、声明

- 开源协议：Apache License 2.0
- 严禁将本项目集成于任何违法违规程序，坚决抵制网络诈骗行为
- v2 停止迭代后，不再承诺响应新需求与功能类 Issue

如果本项目对你有帮助，欢迎在仓库右上角点亮 ⭐ Star 支持。

---

**相关链接**

- 在线演示（v3）：<https://v3.demo-flow.madong.tech/>
- v3 仓库：<https://gitee.com/motion-code/workflow-engine>
- 官网：<https://www.madong.tech/>
- 腾讯频道：<https://pd.qq.com/s/3edfwx2lm>
- 纷传圈子：<https://pc.fenchuan8.com/#/index?forum=84868&yqm=M9RJ>