# 後端測試範本（xUnit）

各分層對應的測試骨架。命名慣例：`Method_Scenario_ExpectedResult`。

## 測試專案建立
```bash
dotnet new xunit -n <Proj>.Tests
dotnet add <Proj>.Tests reference <Proj>.Services <Proj>.Infrastructure <Proj>.Core
dotnet add <Proj>.Tests package Moq
dotnet add <Proj>.Tests package Microsoft.EntityFrameworkCore.InMemory
dotnet add <Proj>.Tests package Microsoft.AspNetCore.Mvc.Testing   # Web API 整合測試
dotnet sln add <Proj>.Tests
```

## 1. Service 單元測試（Mock Repository）
```csharp
public class UserServiceTests
{
    private readonly Mock<IUserRepository> _repo = new();
    private readonly UserService _sut;

    public UserServiceTests() => _sut = new UserService(_repo.Object);

    [Fact]
    public async Task GetByIdAsync_UserExists_ReturnsDto()
    {
        _repo.Setup(r => r.GetByIdAsync(1))
             .ReturnsAsync(new User { Id = 1, Name = "Ada" });

        var result = await _sut.GetByIdAsync(1);

        Assert.Equal("Ada", result.Name);
    }

    [Fact]
    public async Task GetByIdAsync_NotFound_ThrowsBusinessException()
    {
        _repo.Setup(r => r.GetByIdAsync(It.IsAny<int>()))
             .ReturnsAsync((User?)null);

        await Assert.ThrowsAsync<BusinessException>(() => _sut.GetByIdAsync(99));
    }
}
```

## 2. Repository 整合測試（EF Core InMemory）
```csharp
public class UserRepositoryTests
{
    private static MyDbContext NewContext(string db) =>
        new(new DbContextOptionsBuilder<MyDbContext>()
            .UseInMemoryDatabase(db).Options);

    [Fact]
    public async Task GetByIdAsync_ReturnsSeededUser()
    {
        var ctx = NewContext(nameof(GetByIdAsync_ReturnsSeededUser));
        ctx.Users.Add(new User { Id = 1, Name = "Ada" });
        await ctx.SaveChangesAsync();

        var user = await new UserRepository(ctx).GetByIdAsync(1);

        Assert.NotNull(user);
        Assert.Equal("Ada", user!.Name);
    }
}
```
> 需真實 SQL 行為（交易、關聯、唯一鍵）時改用 SQLite in-memory，避免 InMemory Provider 的行為落差。

## 3. Web API Controller 整合測試（WebApplicationFactory）
```csharp
public class UsersApiTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;
    public UsersApiTests(WebApplicationFactory<Program> f) => _client = f.CreateClient();

    [Fact]
    public async Task Get_ExistingId_Returns200AndDto()
    {
        var res = await _client.GetAsync("/api/users/1");

        res.EnsureSuccessStatusCode();
        var body = await res.Content.ReadFromJsonAsync<WebResult<UserDto>>();
        Assert.NotNull(body?.Data);
    }

    [Fact]
    public async Task Get_MissingId_Returns404()
    {
        var res = await _client.GetAsync("/api/users/999999");
        Assert.Equal(HttpStatusCode.NotFound, res.StatusCode);
    }
}
```
> 若 `Program.cs` 為 top-level statements，需在 `Program` 類別可見（加 `public partial class Program { }` 於檔尾）才能被 `WebApplicationFactory<Program>` 引用。
