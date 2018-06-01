开发中定义的接口，我们称其为业务服务

在RsCode里使用Ioc,分二步：

1.注册服务

2.使用服务

实例：
假设你了ITest接口，并且Test实现了接口ITest

**场景一：控制台应用(.NET Core)中使用ServiceHelper**

1.引用RsCode

2.注册服务

`ServiceHelper.Register<ITest,Test>();`

`ServiceHelper.Build();`

3.使用接口提供的服务

`var service=ServiceHelper.GetService<ITest>();`

`service.ff();` //ITest中的自定义方法ff()

**场景二：ASP.NET Core Web 应用程序中使用**

引用RsCode

注册服务

`public IServiceProvider ConfigureServices(IServiceCollection services)`

        `{ `

            `services.AddMvc();  `

            `ServiceHelper.Register<ITest,Test>();`

            `return services.Build();`

        `}`

使用

`ServiceHelper.GetService<IService>().ff();`