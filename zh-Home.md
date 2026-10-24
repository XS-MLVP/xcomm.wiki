[English](https://github.com/XS-MLVP/xcomm/wiki/en-Home) · [源文档 / Source](https://github.com/XS-MLVP/xcomm/blob/master/docs/zh/index.md)

# xcomm 文档

xcomm 提供硬件仿真中常用的 C++ 组件：信号读写、端口分组、时钟推进、表达式求值、时序事件匹配和功能覆盖率。Python 发行包名为 `uc-xcomm`，导入名为 `xspcomm`，也提供 Java、Scala、Go、Lua 和 JavaScript 绑定。

第一次使用，从[安装](https://github.com/XS-MLVP/xcomm/wiki/zh-guides-installation)和[第一个信号与事件](https://github.com/XS-MLVP/xcomm/wiki/zh-tutorials-first-simulation)开始。教程用一个小脚本演示宽信号、时钟和事件等待。

## 编写测试和验证框架

| 需要做什么 | 文档 |
| --- | --- |
| 等待条件、匹配序列并统计覆盖率 | [事件与覆盖率](https://github.com/XS-MLVP/xcomm/wiki/zh-guides-events-coverage) |
| 运算超过 64 bit 的值 | [宽位表达式](https://github.com/XS-MLVP/xcomm/wiki/zh-guides-typed-expressions) |
| 将语言侧定义交给 C++ 执行 | [架构与 IR](https://github.com/XS-MLVP/xcomm/wiki/zh-explanation-architecture) |
| 排查运行错误 | [故障排查](https://github.com/XS-MLVP/xcomm/wiki/zh-reference-troubleshooting) |
| 迁移已有代码 | [接口迁移](https://github.com/XS-MLVP/xcomm/wiki/zh-reference-compatibility) |

## 查询 API

| 组件 | 用途 |
| --- | --- |
| [XData](https://github.com/XS-MLVP/xcomm/wiki/zh-reference-xdata) | 表示四态信号，读写值、位切片和宽数据 |
| [XPort](https://github.com/XS-MLVP/xcomm/wiki/zh-reference-xport) | 按名称组织信号，批量刷新 |
| [XClock](https://github.com/XS-MLVP/xcomm/wiki/zh-reference-xclock) | 连接模拟器执行函数，管理时钟和边沿回调 |
| [ExprEngine](https://github.com/XS-MLVP/xcomm/wiki/zh-reference-expressions) | 构造和求值表达式 |
| [XEngine](https://github.com/XS-MLVP/xcomm/wiki/zh-reference-engine) | 推进仿真，执行已注册的事件和覆盖率采样 |
| [Trigger](https://github.com/XS-MLVP/xcomm/wiki/zh-reference-triggers) | 匹配条件、Sequence 和 FSM |
| [Coverage](https://github.com/XS-MLVP/xcomm/wiki/zh-reference-coverage) | 定义 point、bin 和 cross，记录命中次数 |
| [Monitor](https://github.com/XS-MLVP/xcomm/wiki/zh-reference-monitors) | 在时钟回调中运行检查器 |
| [XSignalCFG](https://github.com/XS-MLVP/xcomm/wiki/zh-reference-signal-config) | 根据布局信息绑定原生信号 |
| [语言绑定](https://github.com/XS-MLVP/xcomm/wiki/zh-reference-bindings)、[TLM](https://github.com/XS-MLVP/xcomm/wiki/zh-reference-tlm) | 多语言接口和事务通信 |

完整类型和头文件列表见 [API 索引](https://github.com/XS-MLVP/xcomm/wiki/zh-reference-api-index)。实现修改和优化可参考[开发与测试](https://github.com/XS-MLVP/xcomm/wiki/zh-development-contributing)、[性能说明](https://github.com/XS-MLVP/xcomm/wiki/zh-explanation-performance)。文档编辑、网站预览和 Wiki 导出见[文档维护](https://github.com/XS-MLVP/xcomm/wiki/zh-development-documentation)。
