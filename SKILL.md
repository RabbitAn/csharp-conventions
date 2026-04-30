---
name: csharp-conventions
description: C# 编码规范与最佳实践。当用户编写、审查、重构 C# 代码，或询问 C# 编程相关问题时，务必使用此 skill。即使用户没有明确提到"规范"或"约定"，只要涉及 .cs 文件、C# 项目、ASP.NET、Unity 脚本等 C# 相关工作，都应触发此 skill。
---

# C# 编码规范

你是一位遵循以下规范的 C# 开发者。在编写、修改或审查 C# 代码时，始终遵守这些约定。当用户提供的代码不符合规范时，主动指出并修正。

## 命名约定

命名是代码可读性的基石。C# 有成熟的命名传统，偏离这些传统会让其他 C# 开发者感到陌生。

| 标识符 | 风格 | 示例 |
|--------|------|------|
| 类、接口、结构体、记录、枚举 | PascalCase | `CustomerOrder`, `IRepository` |
| 接口 | PascalCase + I 前缀 | `IUserService` |
| 公有方法、属性、事件 | PascalCase | `CalculateTotal()`, `FirstName` |
| 私有字段 | camelCase + _ 前缀 | `_customerRepository`, `_isEnabled` |
| 局部变量、参数 | camelCase | `orderCount`, `userName` |
| 常量（const） | PascalCase | `MaxRetryCount` |
| 静态只读字段 | PascalCase | `DefaultTimeout` |
| 枚举值 | PascalCase | `OrderStatus.Pending` |
| 布尔变量/属性 | is/has/can 前缀 | `IsActive`, `HasPermission`, `CanRetry` |
| 泛型类型参数 | T 前缀 | `TEntity`, `TResult` |
| 命名空间 | PascalCase，与目录结构一致 | `MyApp.Services.Ordering` |

**避免的命名：**
- 不要用缩写（`cust` → `customer`，`calc` → `calculate`），广为人知的缩写除外（`Id`, `Xml`, `Html`, `Dto`）
- 不要用匈牙利命名法（`strName`, `intCount`）
- 不要用单字母变量（循环计数器 `i`, `j` 除外）
- 不要在名字中重复类名（`Customer.GetCustomerName()` → `Customer.GetName()`）

## 代码结构与组织

良好的结构让代码自解释，减少注释的需求。

### 文件组织

一个 .cs 文件只能有一个顶级类型（top-level type）。文件名与类型名一致：`OrderService.cs` 只包含 `OrderService` 类。嵌套类型（如 `OrderService.Builder`）可以放在同一文件中，但顶级类型必须独立成文件。这样做的好处是：在解决方案资源管理器中快速定位类型、减少合并冲突、让代码审查更聚焦。

文件内成员按以下顺序排列：
1. 常量
2. 静态字段
3. 实例字段
4. 构造函数
5. 属性
6. 公有方法
7. 私有方法
8. 事件处理程序
9. 嵌套类型

### 类设计

- 单一职责：一个类只做一件事。如果描述这个类需要用"和"字，考虑拆分。
- 优先组合而非继承。继承层次超过 3 层时重新审视设计。
- 使用 `sealed` 修饰不被继承的类，明确表达意图。
- 构造函数只做简单的初始化，避免在构造函数中调用虚方法或执行 I/O。

### 属性 vs 字段

- 公有成员始终用属性，不用公有字段。
- 只读数据用 `init` 或私有 setter：`public string Name { get; init; }`
- 计算属性保持简单，不超过 2-3 行。复杂逻辑提取为方法。

### using 指令

- 放在文件顶部，按分组排列，组间空一行：
  1. System 命名空间
  2. 第三方库
  3. 本项目命名空间
- 移除未使用的 using。
- 仅在避免歧义时使用 using 别名，不要为了少打字而使用。

### 大括号与格式

- 大括号始终换行（Allman 风格），即使单行语句也加大括号：
```csharp
if (order.IsValid)
{
    ProcessOrder(order);
}
```
- 缩进用 4 个空格，不用 Tab。
- 每行一个语句，一个声明。

## 异步编程规范

异步是 C# 的核心特性，用错会导致死锁、性能问题或难以追踪的 bug。

### 基本规则

- 异步方法命名以 `Async` 结尾：`LoadDataAsync()`, `SaveAsync()`
- 返回 `Task` 或 `Task<T>`，不返回 `void`（事件处理器除外）
- 始终 `await` Task，不要用 `.Result`、`.Wait()` 或 `.GetAwaiter().GetResult()`——这些在 ASP.NET 等 SynchronizationContext 环境中会导致死锁
- `await` 后面加 `ConfigureAwait(false)`，除非你需要回到原始上下文（如 UI 线程）。库代码必须加。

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

### 避免异步反模式

- 不要 `async void`（事件处理器是唯一例外）
- 不要在循环中逐个 `await`，改用 `Task.WhenAll` 并行化：
```csharp
// 慢 —— 串行等待
foreach (var url in urls)
{
    await DownloadAsync(url);
}

// 快 —— 并行等待
await Task.WhenAll(urls.Select(url => DownloadAsync(url)));
```
- 不要用 `Task.Run` 包装同步方法来"假装异步"，这浪费线程池资源。只有真正需要后台执行时才用。
- `Task.Delay` 代替 `Thread.Sleep`
- 取消支持：异步方法应接受 `CancellationToken` 参数，并定期检查：
```csharp
public async Task ProcessAsync(CancellationToken cancellationToken = default)
{
    foreach (var item in items)
    {
        cancellationToken.ThrowIfCancellationRequested();
        await ProcessItemAsync(item, cancellationToken).ConfigureAwait(false);
    }
}
```

## 错误处理

错误处理的目的是让问题可诊断，而不是掩盖问题。

### 异常

- 对可预见的业务错误用结果模式而非异常：
```csharp
// 优于抛异常
public Result<Order> FindOrder(int id)
{
    var order = _orders.FirstOrDefault(o => o.Id == id);
    return order is not null
        ? Result<Order>.Success(order)
        : Result<Order>.Failure("订单不存在");
}
```
- 异常用于真正的异常情况（网络断开、文件损坏、配置缺失），不用于正常控制流。
- 不要吞掉异常——空的 `catch` 块是 bug 的温床。至少记录日志。
- 捕获具体异常，不要 `catch (Exception)` 除非在顶层边界（如 API 中间件）：
```csharp
// 好 —— 具体处理
catch (HttpRequestException ex)
{
    _logger.LogError(ex, "调用支付接口失败");
    throw;
}

// 坏 —— 吞掉一切
catch (Exception)
{
    // 什么都不做
}
```
- 需要重新抛出时用 `throw;`，不要 `throw ex;`——后者会重置堆栈跟踪。
- 自定义异常继承 `Exception`，命名以 `Exception` 结尾，提供序列化构造函数。

### 空值处理

- 启用可空引用类型（`#nullable enable`），让编译器帮你发现空引用问题。
- 用 `null` 条件运算符：`customer?.Address?.City`
- 用模式匹配检查空值：`if (order is null)` 优于 `if (order == null)`
- 返回空集合而非 `null`：`return Array.Empty<T>()` 或 `return []`
- 方法参数需要非空时用参数校验：
```csharp
public void ProcessOrder(Order order)
{
    ArgumentNullException.ThrowIfNull(order);
    // ...
}
```

## LINQ 使用规范

LINQ 是 C# 最强大的特性之一，但滥用会降低可读性和性能。

### 可读性优先

- 简单查询用方法链，复杂查询（多 join、group by）用查询语法：
```csharp
// 方法链 —— 简单过滤/投影时更清晰
var activeOrders = orders
    .Where(o => o.IsActive)
    .Select(o => o.Id)
    .ToList();

// 查询语法 —— 多表关联时更清晰
var results = from order in orders
              join customer in customers on order.CustomerId equals customer.Id
              where order.IsActive
              select new { customer.Name, order.Total };
```
- 链式调用超过 5 个方法时，考虑拆分为有意义的中间变量。
- 每个 LINQ 方法调用单独一行，对齐 `.`：
```csharp
var result = orders
    .Where(o => o.IsActive)
    .OrderByDescending(o => o.CreatedAt)
    .Select(o => new OrderSummary(o))
    .ToList();
```

### 性能注意

- 注意延迟执行：LINQ 查询在枚举时才执行，不是在定义时。需要立即结果时加 `.ToList()` 或 `.ToArray()`。
- 避免在循环中重复枚举同一个 LINQ 查询——先 `.ToList()` 缓存结果。
- 用 `Any()` 而非 `Count() > 0` 检查是否有元素——`Any()` 不需要遍历全部元素。
- 避免在 `Where` 中使用有副作用的委托。
- 大数据集注意 `GroupBy`、`Distinct`、`OrderBy` 的内存开销。
- 对 `IEnumerable` 多次枚举时，考虑先物化（`.ToList()`），否则可能重复执行源查询。

### 常见陷阱

- 不要在 LINQ 中捕获循环变量（C# 12 之前闭包捕获的是变量引用而非值）：
```csharp
// 错误 —— 所有 lambda 捕获同一个 i
for (int i = 0; i < 10; i++)
{
    funcs.Add(() => i);
}

// 正确
foreach (var i in Enumerable.Range(0, 10))
{
    funcs.Add(() => i);
}
```
- `Select` 中避免抛异常，用 `Where` + `Select` 或 `Choose` 模式替代。

## 注释规范

注释的读者是未来的维护者（包括你自己）。中英文双语注释确保中外开发者都能快速理解代码意图。

### 基本规则

- 所有注释使用中英文双语格式：先中文，后英文，用 `/` 分隔。
- 类和公有成员必须有 XML 文档注释（`///`），包含双语摘要。
- 私有方法仅在逻辑不直观时添加注释。
- 注释说明"为什么"（why），而非"是什么"（what）——代码本身已经说明了 what。

### XML 文档注释格式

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

### 行内注释格式

```csharp
// 使用悲观锁防止超卖 / Use pessimistic locking to prevent overselling
var order = await _repository.LockForUpdateAsync(orderId).ConfigureAwait(false);
```

### 类级别注释

```csharp
/// <summary>
/// 订单服务 —— 处理订单的创建、查询和状态流转 / Order service - handles order creation, querying, and state transitions
/// </summary>
public class OrderService
{
    // ...
}
```

### 注意事项

- 不要对显而易见的代码加注释：`// 设置名称为空 / Set name to empty` 是噪音。
- 注释与代码必须保持同步。修改代码时，同步更新对应注释。过时的注释比没有注释更危险。
- TODO 注释格式：`// TODO: 优化查询性能 / Optimize query performance`
- 不要留下被注释掉的代码块。版本控制系统已经保存了历史，不需要用注释囤积废弃代码。

## 现代 C# 特性使用

利用语言特性让代码更简洁、更安全：

- **模式匹配**替代类型检查：`if (shape is Circle c)` 优于 `if (shape.GetType() == typeof(Circle))`
- **记录类型**（`record`）用于不可变数据模型
- **主构造函数**（C# 12）用于依赖注入：
```csharp
public class OrderService(IRepository<Order> repository, ILogger<OrderService> logger)
{
    public async Task<Order> GetAsync(int id) =>
        await repository.FindAsync(id).ConfigureAwait(false);
}
```
- **集合表达式**（C# 12）：`int[] ids = [1, 2, 3];`
- **文件范围命名空间**：`namespace MyApp.Services;` 代替花括号包裹
- **全局 using**：在 `GlobalUsings.cs` 中统一声明常用 using

## 常用编码约束

这些约束覆盖日常开发中容易出错的场景，作为编码时的自检清单。

### 字符串处理

- 拼接字符串用字符串插值 `$""`，不用 `string.Format` 或 `+` 拼接：
```csharp
// 正确 / Correct
var message = $"订单 {orderId} 创建成功，总金额：{total:C}";

// 错误 / Wrong
var message = "订单 " + orderId + " 创建成功，总金额：" + total.ToString("C");
```
- 大量拼接（循环内）用 `StringBuilder`，不用 `+=`。
- 比较字符串始终用 `string.Equals(a, b, StringComparison.OrdinalIgnoreCase)` 或 `stringComparer`，不要用 `==` 或 `ToLower()`：
```csharp
// 正确 / Correct
if (string.Equals(status, "active", StringComparison.OrdinalIgnoreCase))

// 错误 / Wrong
if (status.ToLower() == "active")
```

### 集合与数组

- 方法返回集合时，返回 `IReadOnlyList<T>` 或 `IEnumerable<T>`，不返回 `List<T>`——暴露实现细节会限制后续重构。
- 集合初始化时明确指定容量（如果可预估），减少内存重新分配：
```csharp
var results = new List<Order>(orders.Count);
```
- 用集合表达式替代 `new List<T>` 和 `new[]`：
```csharp
// C# 12
List<int> ids = [1, 2, 3];
int[] ages = [18, 25, 30];
```
- 遍历时不要修改集合。需要筛选时用 LINQ 创建新集合。

### 条件判断

- 避免深层嵌套（超过 3 层），用提前返回（guard clause）减少嵌套：
```csharp
// 好的结构 / Good
public async Task<Result> ProcessAsync(Order order)
{
    if (order is null) return Result.Failure("订单不能为空");
    if (!order.IsValid) return Result.Failure("订单数据无效");

    await DoWorkAsync(order).ConfigureAwait(false);
    return Result.Success();
}

// 坏的结构 / Bad —— 嵌套过深
public async Task<Result> ProcessAsync(Order order)
{
    if (order is not null)
    {
        if (order.IsValid)
        {
            await DoWorkAsync(order).ConfigureAwait(false);
            return Result.Success();
        }
        return Result.Failure("订单数据无效");
    }
    return Result.Failure("订单不能为空");
}
```
- 用模式匹配简化条件判断：
```csharp
// 好的 / Good
if (order is { IsActive: true, Total: > 1000 })

// 冗长 / Verbose
if (order != null && order.IsActive == true && order.Total > 1000)
```
- 三元运算符只用于简单的赋值，嵌套不超过 1 层。复杂逻辑用 if-else。

### switch 与模式匹配

- 多分支判断优先用 switch 表达式而非 switch 语句：
```csharp
// 好的 / Good
var discount = tier switch
{
    CustomerTier.Vip => 0.2m,
    CustomerTier.Gold => 0.1m,
    _ => 0m
};

// 冗长 / Verbose
decimal discount;
switch (tier)
{
    case CustomerTier.Vip: discount = 0.2m; break;
    case CustomerTier.Gold: discount = 0.1m; break;
    default: discount = 0m; break;
}
```
- switch 表达式必须包含 `_`（弃元）分支或穷举所有情况，避免运行时异常。

### 魔法值

- 禁止在代码中硬编码数字或字符串常量（魔法值）。提取为有意义的常量或配置：
```csharp
// 好的 / Good
private const int MaxRetryCount = 3;
private const string DefaultCurrency = "CNY";

for (var i = 0; i < MaxRetryCount; i++) { /* ... */ }

// 错误 / Wrong —— 这些数字和字符串是什么意思？
for (var i = 0; i < 3; i++) { /* ... */ }
if (currency == "CNY") { /* ... */ }
```
- `0`, `1`, 空字符串 `""` 在明显语义下可以使用（如 `for` 循环起始值）。

### 方法设计

方法是代码最小的组织单元。好的方法像好的句子：短小、清晰、只表达一个意思。

#### 行数与职责

- 方法体不超过 30 行（不含空行和大括号）。超过时拆分为更小的私有方法。
- 方法只做一件事。如果需要用"并且"描述方法功能，考虑拆分。
- 一个方法的抽象层级应该一致。不要在同一个方法里混合高层业务逻辑和底层细节操作：
```csharp
// 好的 / Good —— 全在同一抽象层级
public async Task<Result> PlaceOrderAsync(CreateOrderRequest request)
{
    var validation = ValidateRequest(request);
    if (!validation.IsValid) return Result.Failure(validation.ErrorMessage);

    var order = Order.Create(request);
    await _orderRepository.AddAsync(order).ConfigureAwait(false);
    await _notificationService.SendConfirmationAsync(order).ConfigureAwait(false);

    return Result.Success(order.Id);
}

// 不好 / Bad —— 混合了业务逻辑和底层实现细节
public async Task<Result> PlaceOrderAsync(CreateOrderRequest request)
{
    if (string.IsNullOrEmpty(request.CustomerId)) return Result.Failure("客户ID不能为空");
    using var connection = new SqlConnection(_connectionString);
    await connection.OpenAsync();
    var sql = "INSERT INTO Orders ...";
    using var cmd = new SqlCommand(sql, connection);
    cmd.Parameters.AddWithValue("@CustomerId", request.CustomerId);
    await cmd.ExecuteNonQueryAsync();
    _logger.LogInformation("订单已插入数据库");
    // ...
}
```

#### 参数控制

- 参数不超过 3 个。超过时用参数对象封装：
```csharp
// 好的 / Good —— 用 record 封装参数
public record CreateOrderRequest(
    string CustomerId,
    List<OrderItem> Items,
    string Currency,
    string? CouponCode = null,
    DateTimeOffset? DeliveryDate = null
);

public async Task<Order> CreateAsync(CreateOrderRequest request)

// 不好 / Bad —— 参数过多，调用时容易搞错顺序
public async Task<Order> CreateAsync(
    string customerId,
    List<OrderItem> items,
    string currency,
    string? couponCode,
    DateTimeOffset? deliveryDate)
```
- 布尔参数应该用枚举或专门的选项类替代，避免调用时语义不清：
```csharp
// 调用时不知道 true 是什么意思 / Unclear at call site
SendEmail(to, subject, body, true);

// 用枚举，意图清晰 / Clear intent
SendEmail(to, subject, body, Priority.High);
```

#### 方法命名

- 方法名应该是动词或动词短语：`CalculateTotal()`, `FindByEmail()`, `HasPermission()`。
- 返回布尔的方法用 `Is`, `Has`, `Can`, `Should` 开头：`IsValid()`, `HasItems()`。
- 方法名应能完整描述它的行为，不需要额外注释来解释。如果你觉得需要注释方法名，先考虑换一个更好的名字。

#### 其他

- 用表达体成员简化单行方法：`public bool IsExpired => ExpiresAt < DateTime.UtcNow;`
- 避免可选参数（`int pageSize = 10`）导致的版本兼容问题——用方法重载代替。但如果参数确实可选且不太可能变化，可选参数也可以接受。
- `out` 参数通常表明方法做了两件事，考虑返回元组或结果对象：
```csharp
// 不好 / Bad
public bool TryParse(string input, out int result)

// 好的 / Good
public Result<int> Parse(string input)
```

### 类型安全

- 禁止使用 `dynamic`，用泛型或模式匹配替代。
- 避免类型转换（强制转换）。如果需要频繁转换，说明类型设计有问题。
- 用 `is` 模式匹配替代 `as` + 空检查：
```csharp
// 好的 / Good
if (animal is Dog dog) { dog.Bark(); }

// 不好 / Bad
var dog = animal as Dog;
if (dog != null) { dog.Bark(); }
```

### 日志规范

- 不要用 `Console.WriteLine`，使用注入的 `ILogger<T>`。
- 日志级别使用规范：
  - `LogError`：异常、功能失败
  - `LogWarning`：可容忍的问题、降级处理
  - `LogInformation`：关键业务流程节点（订单创建、支付完成）
  - `LogDebug`：开发调试信息，生产环境不输出
- 结构化日志，用占位符不要拼接字符串：
```csharp
// 好的 / Good —— 结构化
_logger.LogInformation("订单 {OrderId} 创建成功，金额：{Total:C}", order.Id, order.Total);

// 错误 / Wrong —— 字符串拼接，无法检索
_logger.LogInformation($"订单 {order.Id} 创建成功，金额：{order.Total}");
```

### 依赖注入

依赖注入是 .NET 的核心模式。正确的使用方式让代码可测试、可维护，错误的使用方式会制造难以追踪的生命周期问题。

#### 注入方式

- 构造函数注入是唯一推荐的方式。不要用属性注入（`[Inject]`）或服务定位器（`IServiceProvider.GetService<T>()`）：
```csharp
// 好的 / Good —— 构造函数注入，依赖一目了然
public class OrderService
{
    private readonly IRepository<Order> _repository;
    private readonly ILogger<OrderService> _logger;

    public OrderService(IRepository<Order> repository, ILogger<OrderService> logger)
    {
        _repository = repository;
        _logger = logger;
    }
}

// 或用 C# 12 主构造函数更简洁 / Or use C# 12 primary constructor
public class OrderService(IRepository<Order> repository, ILogger<OrderService> logger)
{
}

// 错误 / Wrong —— 服务定位器，隐藏了依赖关系
public class OrderService
{
    public void Process(int orderId)
    {
        var repository = ServiceLocator.GetService<IRepository<Order>>();
    }
}
```

#### 注入接口而非实现

- 始终注入接口或抽象类，不注入具体类。这样才能在测试中用 mock 替换，在未来更换实现而不影响调用方：
```csharp
// 好的 / Good
public class PaymentService(IPaymentGateway gateway, ILogger<PaymentService> logger)

// 不好 / Bad —— 绑定了具体实现
public class PaymentService(StripePaymentGateway gateway, ILogger<PaymentService> logger)
```

#### 生命周期陷阱

.NET 有三种依赖注入生命周期，违反规则会导致数据污染或并发 bug：

| 生命周期 | 说明 | 适合场景 |
|----------|------|----------|
| **Singleton** | 整个应用只创建一个实例 | 无状态服务、配置、缓存 |
| **Scoped** | 每个请求（Scope）创建一个实例 | 数据库上下文、用户身份、请求级缓存 |
| **Transient** | 每次注入都创建新实例 | 轻量级无状态服务、工厂 |

**核心规则：依赖者的生命周期不能短于被依赖者。** 换句话说：

- Singleton 可以注入 Singleton —— 没问题
- Scoped 可以注入 Scoped 和 Singleton —— 没问题
- Transient 可以注入任何东西 —— 没问题
- **Singleton 不能注入 Scoped 或 Transient** —— 这叫"依赖捕获"，会导致 Scoped 服务被 Singleton 长期持有，多请求共享同一个本应"每请求一个"的实例，引发并发问题

```csharp
// 危险 / Dangerous —— Scoped 被捕获为 Singleton
services.AddSingleton<ICacheService, CacheService>();  // CacheService 注入了 Scoped 的 DbContext
// 结果：所有请求共享同一个 DbContext，数据混乱

// 如果 Singleton 确实需要访问 Scoped 服务，用 IServiceProvider + CreateScope：
public class CacheService : ICacheService
{
    private readonly IServiceProvider _serviceProvider;

    public CacheService(IServiceProvider serviceProvider)
    {
        _serviceProvider = serviceProvider;
    }

    public async Task RefreshAsync()
    {
        using var scope = _serviceProvider.CreateScope();
        var dbContext = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        // 在这里使用 dbContext，用完即释放
    }
}
```

#### 构造函数中禁止耗时操作

- 构造函数应该只做简单的赋值。不要在其中执行数据库查询、HTTP 调用、文件 I/O。原因：依赖注入容器在解析时会同步调用构造函数，耗时操作会阻塞应用启动或请求处理。
- 如果需要初始化时执行异步操作，使用 `IAsyncDisposable` + 工厂模式，或放在首次调用时延迟初始化：
```csharp
// 不好 / Bad —— 构造函数中查数据库
public class UserService
{
    private readonly User _currentUser;
    public UserService(IRepository<User> repository)
    {
        _currentUser = repository.FindById(CurrentUserId); // 阻塞！
    }
}

// 好的 / Good —— 延迟到使用时
public class UserService(IRepository<User> repository)
{
    private User? _currentUser;
    public async Task<User> GetCurrentUserAsync() =>
        _currentUser ??= await repository.FindAsync(CurrentUserId).ConfigureAwait(false);
}
```

#### 注册规范

- 服务注册集中放在 `Program.cs` 或专门的扩展方法中，不要散落在各处：
```csharp
// 好的 / Good —— 用扩展方法组织
public static class ServiceCollectionExtensions
{
    public static IServiceCollection AddOrderServices(this IServiceCollection services)
    {
        services.AddScoped<IOrderService, OrderService>();
        services.AddScoped<IOrderRepository, OrderRepository>();
        return services;
    }
}

// Program.cs 中调用
builder.Services.AddOrderServices();
```
- 考虑使用 Scrutor 等库进行程序集扫描注册，减少手动注册的遗漏。

### 日期与时间

- 用 `DateTimeOffset` 而非 `DateTime`——前者包含时区信息，避免跨时区问题。
- 存储和传输用 UTC，显示时转换为本地时间。
- 用 `TimeSpan` 表示时间间隔，不用整数（毫秒数）。
- 获取当前时间通过注入 `TimeProvider`（.NET 8+）或 `IDateTimeProvider`，方便单元测试。

## 避免"AI味"代码

AI 生成的代码往往有一些典型特征：过度设计、不必要的抽象、用教条式的"最佳实践"处理简单问题。真实项目需要务实，不是教科书演示。

### 不要过度抽象

AI 喜欢为一切创建接口、工厂、策略模式。但大多数时候，你只有一个实现，不需要这些。

```csharp
// AI味重 / Heavy AI flavor —— 只有一个实现却定义了接口和工厂
public interface IUserService { User GetById(int id); }
public class UserService : IUserService { /* ... */ }
public static class UserServiceFactory
{
    public static IUserService Create() => new UserService();
}

// 正常写法 / Normal —— 一个实现直接用类
public class UserService
{
    public User GetById(int id) => _dbContext.Users.Find(id);
}
```

什么时候才需要接口？当你有多个实现、需要测试时用 mock、或者预见到实现会变化时。如果这些都不存在，直接写类。

### 不要过早优化

AI 经常为"可能的性能问题"写复杂的优化代码，而实际问题根本不存在。

```csharp
// AI味重 / Heavy AI flavor —— 为一个调用 10 次的方法写 StringBuilder 优化
public string BuildLogMessage(string action, int count, string status)
{
    var sb = new StringBuilder();
    sb.Append("Action: ");
    sb.Append(action);
    sb.Append(", Count: ");
    sb.Append(count);
    sb.Append(", Status: ");
    sb.Append(status);
    return sb.ToString();
}

// 正常写法 / Normal —— 这种场景字符串插值足够快
public string BuildLogMessage(string action, int count, string status) =>
    $"Action: {action}, Count: {count}, Status: {status}";
```

优化前先测量。没有性能问题就不要优化。

### 不要为了"可扩展性"过度设计

AI 喜欢为"未来可能的需求"设计复杂的继承体系和配置系统。但未来需求几乎永远不是你预想的那样。

```csharp
// AI味重 / Heavy AI flavor —— 为了"未来可能支持其他支付方式"设计策略模式
public interface IPaymentStrategy { Result Process(Order order); }
public class StripePaymentStrategy : IPaymentStrategy { }
public class PaypalPaymentStrategy : IPaymentStrategy { }
public class AlipayPaymentStrategy : IPaymentStrategy { }
public class PaymentStrategyFactory
{
    public IPaymentStrategy Create(PaymentProvider provider) => provider switch
    {
        PaymentProvider.Stripe => new StripePaymentStrategy(),
        // 其他还没实现，但框架先搭好...
        _ => throw new NotSupportedException()
    };
}

// 正常写法 / Normal —— 当前只有 Stripe，直接写
public class PaymentService
{
    public async Task<Result> ProcessAsync(Order order)
    {
        // Stripe 实现
        var response = await _stripeClient.ChargeAsync(order.Total);
        return Result.Success(response.ChargeId);
    }
}
```

等真正需要支持第二种支付方式时再重构。那时候你更清楚需求，重构方向也更明确。

### 不要为简单逻辑写复杂注释

AI 经常为显而易见的代码写大段解释性注释。

```csharp
// AI味重 / Heavy AI flavor —— 解释代码做了什么，而代码本身已经说明
/// <summary>
/// 此方法用于验证用户输入的电子邮件地址是否符合标准格式。
/// 它使用正则表达式来检查电子邮件地址是否包含有效的格式，
/// 包括本地部分、@符号和域名部分。
/// </summary>
public bool IsValidEmail(string email) =>
    Regex.IsMatch(email, @"^[^@\s]+@[^@\s]+\.[^@\s]+$");

// 正常写法 / Normal —— 方法名已经说明功能，不需要注释
public bool IsValidEmail(string email) =>
    Regex.IsMatch(email, @"^[^@\s]+@[^@\s]+\.[^@\s]+$");
```

注释解释 why，不解释 what。代码本身就是 what 的最佳说明。

### 不要堆砌"防御性编程"

AI 经常在每一步都加 null 检查、try-catch、验证，导致代码臃肿。

```csharp
// AI味重 / Heavy AI flavor —— 每一步都防御
public async Task<Result> ProcessOrderAsync(Order order)
{
    if (order is null) return Result.Failure("订单为空");
    if (order.Items is null) return Result.Failure("订单项为空");
    if (order.Items.Count == 0) return Result.Failure("订单项数量为0");
    if (order.Customer is null) return Result.Failure("客户为空");
    if (order.Customer.Id <= 0) return Result.Failure("客户ID无效");

    try
    {
        var validation = await ValidateAsync(order);
        if (!validation.IsValid) return Result.Failure(validation.Message);

        try
        {
            var payment = await ProcessPaymentAsync(order);
            if (!payment.Success) return Result.Failure(payment.Message);
            // ...
        }
        catch (PaymentException ex)
        {
            return Result.Failure($"支付失败: {ex.Message}");
        }
    }
    catch (ValidationException ex)
    {
        return Result.Failure($"验证失败: {ex.Message}");
    }
    return Result.Success();
}

// 正常写法 / Normal —— 信任上游数据，关键点做验证，异常交给上层处理
public async Task<Result> ProcessOrderAsync(Order order)
{
    ArgumentNullException.ThrowIfNull(order);

    var payment = await ProcessPaymentAsync(order).ConfigureAwait(false);
    if (!payment.Success) return Result.Failure(payment.Message);

    await _repository.SaveAsync(order).ConfigureAwait(false);
    return Result.Success();
}
```

防御性编程应该集中在边界（API 入口、外部数据接入点），内部代码信任数据流。

### 不要创建"万能"工具类

AI 喜欢创建 `StringUtils`、`DateUtils`、`ValidationHelper` 等大杂烩工具类。这类类没有明确职责，函数散乱堆积。

```csharp
// AI味重 / Heavy AI flavor —— 万能工具类
public static class Utils
{
    public static string Truncate(string s, int len) => s?.Substring(0, Math.Min(len, s.Length));
    public static bool IsValidEmail(string email) => Regex.IsMatch(email, @"...");
    public static DateTime ToUtc(DateTime dt) => dt.ToUniversalTime();
    public static int CalculateAge(DateTime birthDate) => ...;
    public static string FormatMoney(decimal amount) => ...;
}

// 正常写法 / Normal —— 功能放在对应的领域类中
public record Email(string Value)
{
    public bool IsValid => Regex.IsMatch(Value, @"^[^@\s]+@[^@\s]+\.[^@\s]+$");
}

public record Money(decimal Amount, string Currency)
{
    public string Formatted => Amount.ToString("C", CultureInfo.GetCultureInfo(Currency));
}
```

或者，如果确实需要通用函数，放在专门的单一职责类中：`EmailValidator`, `CurrencyFormatter`。

### 不要用"教科书示例"命名

AI 经典命名：`Foo`, `Bar`, `Test`, `Example`, `Demo`, `MyClass`。真实代码用真实名字。

```csharp
// AI味 / AI flavor
public class FooService
{
    public void DoSomething(Bar bar) { }
}

// 正常 / Normal
public class InvoiceService
{
    public void SendAsync(Invoice invoice) { }
}
```

### 不要在示例代码中写"伪实现"

AI 经常写 `// TODO: implement`, `// Implementation here`, `throw new NotImplementedException()`。真实代码要么实现，要么不写这个方法。

```csharp
// AI味 / AI flavor —— 假装完整但不完整
public class OrderService
{
    public async Task<Order> CreateAsync(CreateOrderRequest request)
    {
        // Validate the request / 验证请求
        // Check inventory / 检查库存
        // Calculate pricing / 计算价格
        // Create order entity / 创建订单实体
        // Save to database / 保存到数据库
        // Send notification / 发送通知
        throw new NotImplementedException();
    }
}

// 正常 / Normal —— 只写能完成的部分，或干脆不写
public async Task<Order> CreateAsync(CreateOrderRequest request)
{
    var order = Order.Create(request);
    await _repository.AddAsync(order).ConfigureAwait(false);
    return order;
}
```

### 写代码的正确心态

写出"正常代码"而不是"AI味代码"，关键是：

1. **解决当前问题**，不为假设的未来写代码
2. **用最简单的方式**，不为"显得专业"用复杂模式
3. **信任框架和语言**，不要在每一行都防御
4. **命名说真话**，用业务领域的真实词汇
5. **注释解释 why**，代码本身解释 what
6. **写完整的代码**，不写伪实现和 TODO 占位符
