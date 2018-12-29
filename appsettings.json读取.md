引用Microsoft.Extensions.Configuration
 
例
appsettiongs.json
````
  //API资源配置
  "ApiResource": {
    //认证授权中心
    "Authority": "http://localhost:60001",
    //api名称
    "ApiName": "api1",
    //https
    "RequireHttpsMetadata": false

  },
````

三种读取方式：

1.使用key读取

`Configuration["ApiResource:ApiName"]  //结果api1`
`Configuration["ApiResource:RequireHttpsMetadata"]  //结果false`

2.读取方式：GetValue<T>
需要安装Microsoft.Extensions.Configuration.Binder包

Configuration.GetValue<string>("ApiResource:ApiName")  //结果api1
Configuration.GetValue<bool>("ApiResource:RequireHttpsMetadata")  //结果false

获取节点例子

C#代码
````csharp
using Rs.Config;
 string Authority = AppSettings.Get("ApiResource:Authority");
 string apiName = AppSettings.Get("ApiResource:ApiName");
 string RequireHttpsMetadata = AppSettings.Get("ApiResource:RequireHttpsMetadata");
bool RqueireHttps=Convert.ToBoolean(RequireHttpsMetadata);

````

如果你使用.net core类库项目访问appsettiongs.json,你需要
在项目appsettings.json文件上右键——属性——将“复制到输出目录”项的值改为“始终复制”
