抽象类ServiceHelper 默认使用autofac来实现注入，CreateServiceProvider()方法己自动完成接口与实现的注册

定义一个类名为AutofacServiceHelper.cs,继承ServiceHelper

定义自己的业务接口，可以继承以单独一个接口来选择生命周期

ITransientDependency  瞬时（Transient）生命周期服务在它们每次请求时被创建。

ISingletonDependency  单例（Singleton）生命周期服务在它们第一次被解析时创建，并且每个后续解析将使用相同的实例

IScopedDependency  作用域（Scoped）生命周期服务在每个作用域内被创建一次

如果不继承，生命周期为单例

在Startup.cs中
````csharp
 public IServiceProvider ConfigureServices(IServiceCollection services)
        {
            services.AddMvc();

            ServiceHelper service = new AutofacServiceHelper();          
            return service.CreateServiceProvider(services); 
        }
````
请求服务
方式一：通过类构造函数请求类所需的类型

方式二：来自 HttpContext 的 ASP.NET Core 请求中可用的服务通过 HttpContext.RequestServices 集合公开。
请求服务表示作为应用的一部分配置和请求的服务。 当对象指定依赖关系时，RequestServices（而不是 ApplicationServices）中的类型将满足这些要求。
通常，应用不应直接使用这些属性。 相反，通过类构造函数请求类所需的类型，并允许框架注入依赖关系。 这样生成的类更易于测试。
 备注

与访问 RequestServices 集合相比，以构造函数参数的形式请求依赖项是更优先的选择。