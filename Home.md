## ASP .NET Identity
> ASP .NET Identity是微软所贡献的开源项目，用来提供ASP.NET的验证、授权等等机制。在ASP .NET Identity里除了提供最基础的：用户注册、密码重设、密码验证等等基础功能之外，也提供了进阶的：Cookie登入、Facebook登入、Google登入等等进阶功能  
  
ASP .NET Identity具有以下优势：
1. 自定义用户信息
2. 可以轻松地整合到 ASP.NET 各种框架以及程序上
3. owin集成，Authentication（验证）基于owin中间件，可以再任何owin宿主上执行，不依赖system.web
4. 第三方账号接入
5. Nuget
6. 兼容多种数据库(默认是code first 访问sqlserver)
7. 自定义角色

ASP .NET Identity主要包括核心功能模块、EntityFramework模块以及OWIN模块。具体如下
>1. Microsoft.AspNet.Identity.Core 　　核心库，包含Identity的主要功能。
>2. Microsoft.AspNet.Identity.EntityFramework　　主要包括ASP .NET Identity 的EF 部分的实现。
>3. Microsoft.AspNet.Identity.OWIN　　ASP .NET Identity对OWIN 的支持。


### 添加ASP .NET Identity 包
Install-Package Microsoft.AspNet.Identity.EntityFramework  
Install-Package Microsoft.AspNet.Identity.OWIN  
Install-Package Microsoft.Owin.Host.SystemWeb
### 更新Web.config文件
指定的OWIN Startup启动项，用作初始化Middleware至Pipeline

```
<add key="owin:AppStartup" value="UsersManagement.IdentityConfig" />
```
### 创建用户实体



http://www.cnblogs.com/OceanEyes/p/thinking-in-asp-net-mvc-get-started-with-identity.html
```
//默认创建的IdentityModels.cs
public class ApplicationUser : IdentityUser
{    }
public class ApplicationDbContext : IdentityDbContext<ApplicationUser>
{
    public ApplicationDbContext()
        : base("DefaultConnection")
    {
    }
}
```
  
  
```
//自定义用户实体
public class ApplicationUser : IdentityUser
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public int Age { get; set; }
    public string City { get; set; }
}
//code first
public class ApplicationDbContext : IdentityDbContext<ApplicationUser>
{
    public ApplicationDbContext()
        : base("DefaultConnection"){}
    protected override void OnModelCreating(DbModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
 
        // 默认表名是AspNetUsers,我们可以把它改成任意我们想要的
        modelBuilder.Entity<IdentityUser>()
            .ToTable("Users");
        modelBuilder.Entity<ApplicationUser>()
            .ToTable("Users");
    }
} 
```
  
  
```
///初始化UserManager对象
public AccountController()
    : this(new UserManager<ApplicationUser>(new UserStore<ApplicationUser>(new ApplicationDbContext())))
{
}
public AccountController(UserManager<ApplicationUser> userManager)
{
    UserManager = userManager;
}
public UserManager<ApplicationUser> UserManager { get; private set; }

///登录
var user = await UserManager.FindAsync(model.UserName, model.Password);
if (user != null)
{
    await SignInAsync(user, model.RememberMe);
    return RedirectToLocal(returnUrl);
}

///注册
var user = new ApplicationUser() { UserName = model.UserName };
var result = await UserManager.CreateAsync(user, model.Password);
```

