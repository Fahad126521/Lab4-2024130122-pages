# 🔬 科研经历

## 开源项目贡献：HIT-ReFreSH/PyMobileSuit

**2026 年 12 月**

在阅读 PyMobileSuit（一个 Python 命令行应用框架）源码时，发现参数解析装饰器 `SuitArgParser` 的 bug：

- 装饰器把解析器信息写到了错误的属性（`suit_alias` 而不是 `suit_parser`），导致自定义参数解析器不生效；
- `CreateConverterFactory` 返回的是解析器信息对象本身，而不是其中的转换函数。

本人提交 Issue #50，并提交 PR #51 修复问题，新增 13 个单元测试，`SuitArgParser.py` 覆盖率达到 100%。

[返回首页](index.md)
