[中文](https://github.com/XS-MLVP/xcomm/wiki/zh-Home) · [源文档 / Source](https://github.com/XS-MLVP/xcomm/blob/master/docs/en/index.md)

# xcomm documentation

xcomm provides C++ components for hardware simulation: signal access, port collections, clock advancement, expression evaluation, temporal event matching, and functional coverage. The Python distribution is `uc-xcomm`, imported as `xspcomm`; bindings are also available for Java, Scala, Go, Lua, and JavaScript.

Start with [installation](https://github.com/XS-MLVP/xcomm/wiki/en-guides-installation) and [your first signal and event](https://github.com/XS-MLVP/xcomm/wiki/en-tutorials-first-simulation). The tutorial uses a small script to introduce wide signals, clocks, and event waits.

## Write tests and verification frameworks

| Task | Documentation |
| --- | --- |
| Wait for conditions, match sequences, and collect coverage | [Events and coverage](https://github.com/XS-MLVP/xcomm/wiki/en-guides-events-coverage) |
| Calculate with values wider than 64 bits | [Typed expressions](https://github.com/XS-MLVP/xcomm/wiki/en-guides-typed-expressions) |
| Execute language-level definitions in C++ | [Architecture and IR](https://github.com/XS-MLVP/xcomm/wiki/en-explanation-architecture) |
| Diagnose runtime errors | [Troubleshooting](https://github.com/XS-MLVP/xcomm/wiki/en-reference-troubleshooting) |
| Migrate existing code | [Interface migration](https://github.com/XS-MLVP/xcomm/wiki/en-reference-compatibility) |

## Look up an API

| Component | Purpose |
| --- | --- |
| [XData](https://github.com/XS-MLVP/xcomm/wiki/en-reference-xdata) | Four-state signals, values, bit slices, and wide data |
| [XPort](https://github.com/XS-MLVP/xcomm/wiki/en-reference-xport) | Named signal collections and batch refresh |
| [XClock](https://github.com/XS-MLVP/xcomm/wiki/en-reference-xclock) | Simulator execution callbacks, clocks, and edge callbacks |
| [ExprEngine](https://github.com/XS-MLVP/xcomm/wiki/en-reference-expressions) | Expression construction and evaluation |
| [XEngine](https://github.com/XS-MLVP/xcomm/wiki/en-reference-engine) | Simulation advancement, registered events, and coverage sampling |
| [Trigger](https://github.com/XS-MLVP/xcomm/wiki/en-reference-triggers) | Condition, Sequence, and FSM matching |
| [Coverage](https://github.com/XS-MLVP/xcomm/wiki/en-reference-coverage) | Points, bins, crosses, and hit counts |
| [Monitor](https://github.com/XS-MLVP/xcomm/wiki/en-reference-monitors) | Checkers run through clock callbacks |
| [XSignalCFG](https://github.com/XS-MLVP/xcomm/wiki/en-reference-signal-config) | Native signal binding from layout information |
| [Language bindings](https://github.com/XS-MLVP/xcomm/wiki/en-reference-bindings), [TLM](https://github.com/XS-MLVP/xcomm/wiki/en-reference-tlm) | Language interfaces and transaction communication |

See the [API index](https://github.com/XS-MLVP/xcomm/wiki/en-reference-api-index) for types and headers. For implementation changes and optimization, see [development and testing](https://github.com/XS-MLVP/xcomm/wiki/en-development-contributing) and [performance](https://github.com/XS-MLVP/xcomm/wiki/en-explanation-performance). [Documentation maintenance](https://github.com/XS-MLVP/xcomm/wiki/en-development-documentation) covers editing, site previews, and Wiki export.
