# C# 编码规范 / C# Coding Conventions

[English](#english) | [中文](#中文)

---

## 中文

这是一份全面的 C# 编码规范与最佳实践指南，专为 Claude Code 设计为 skill 使用。

### 功能特点

- **命名约定** - 类、接口、方法、属性、字段等的命名规范
- **代码结构与组织** - 文件组织、类设计、属性 vs 字段
- **异步编程规范** - async/await 最佳实践，避免常见陷阱
- **错误处理** - 异常处理、空值处理、结果模式
- **LINQ 使用规范** - 可读性与性能平衡
- **注释规范** - 中英文双语注释格式
- **现代 C# 特性** - 模式匹配、记录类型、主构造函数等
- **常用编码约束** - 字符串处理、集合、条件判断、方法设计等
- **依赖注入** - 生命周期管理、注入方式、常见陷阱
- **避免"AI味"代码** - 识别和避免 AI 生成代码的典型问题

### 如何使用

将此 skill 安装到 Claude Code 中，当你编写、审查或重构 C# 代码时，Claude 会自动遵循这些规范。

#### 安装方法

将 `SKILL.md` 文件复制到你的 Claude Code skills 目录：

```bash
# Linux/macOS
mkdir -p ~/.claude/skills/csharp-conventions
cp SKILL.md ~/.claude/skills/csharp-conventions/

# Windows (PowerShell)
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\skills\csharp-conventions"
Copy-Item SKILL.md "$env:USERPROFILE\.claude\skills\csharp-conventions\"
```

### 规范概览

#### 命名约定

| 标识符 | 风格 | 示例 |
|--------|------|------|
| 类、接口、结构体、记录、枚举 | PascalCase | `CustomerOrder`, `IRepository` |
| 接口 | PascalCase + I 前缀 | `IUserService` |
| 公有方法、属性、事件 | PascalCase | `CalculateTotal()`, `FirstName` |
| 私有字段 | camelCase + _ 前缀 | `_customerRepository`, `_isEnabled` |
| 局部变量、参数 | camelCase | `orderCount`, `userName` |

#### 异步编程

```csharp
// 正确
public async Task<Order> GetOrderAsync(int orderId)
{
    var order = await _repository.FindAsync(orderId).ConfigureAwait(false);
    return order;
}

// 错误 —— 可能死锁
public Order GetOrder(int orderId)
{
    return _repository.FindAsync(orderId).Result;
}
```

#### 注释格式

```csharp
/// <summary>
/// 计算订单总价 / Calculate the total price of the order
/// </summary>
/// <param name="includeTax">是否包含税费 / Whether to include tax</param>
/// <returns>订单总金额 / The total amount of the order</returns>
public decimal CalculateTotal(bool includeTax)
{
    // ...
}
```

---

## English

A comprehensive C# coding conventions and best practices guide, designed as a skill for Claude Code.

### Features

- **Naming Conventions** - Standards for classes, interfaces, methods, properties, fields, etc.
- **Code Structure & Organization** - File organization, class design, properties vs fields
- **Async Programming** - Best practices for async/await, avoiding common pitfalls
- **Error Handling** - Exception handling, null handling, Result pattern
- **LINQ Guidelines** - Balancing readability and performance
- **Comment Standards** - Bilingual (Chinese/English) comment format
- **Modern C# Features** - Pattern matching, records, primary constructors, etc.
- **Common Coding Constraints** - String handling, collections, conditionals, method design
- **Dependency Injection** - Lifetime management, injection patterns, common traps
- **Avoiding "AI-flavored" Code** - Identifying and avoiding typical AI-generated code issues

### Installation

Copy `SKILL.md` to your Claude Code skills directory:

```bash
# Linux/macOS
mkdir -p ~/.claude/skills/csharp-conventions
cp SKILL.md ~/.claude/skills/csharp-conventions/

# Windows (PowerShell)
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\skills\csharp-conventions"
Copy-Item SKILL.md "$env:USERPROFILE\.claude\skills\csharp-conventions\"
```

### License

MIT License

---

**Author**: RabbitAn
**Created**: 2025-04-30
