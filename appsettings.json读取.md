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

RsCode提供的读取方式：

 using Rs.Config;

`AppSettings.Get("父节点:子节点")`

 `AppSettings.GetValue<bool>("节点名")`



其它的读取方式：

1.使用key读取

`Configuration["ApiResource:ApiName"]  //结果api1`
`Configuration["ApiResource:RequireHttpsMetadata"]  //结果false`

2.读取方式：GetValue<T>

需要安装Microsoft.Extensions.Configuration.Binder包

`Configuration.GetValue<string>("ApiResource:ApiName")  //结果api1`
`Configuration.GetValue<bool>("ApiResource:RequireHttpsMetadata")  //结果false`

`Configuration.GetValue<string>("ApiResource:ApiName","key不存在时的值")  //结果api1`
`Configuration.GetValue<bool>("ApiResource:RequireHttpsMetadata","true")  //结果false`

GetValue方法的泛型形式有两个重载，一个是GetValue("key")，另一个可以指定默认值，GetValue("key",defaultValue)。如果key的配置不存在，第一种的结果为default(T)，第二种的结果则为指定的默认值。

3.使用Options

这种方式需要安装Microsoft.Extensions.Options.ConfigurationExtensions包。

调用AddOptions()添加使用Options需要的服务。

services.AddOptions()

**文件变化自动重新加载配置**

IOptionsSnapshot支持配置文件变化自动重新加载配置。使用IOptionsSnapshot也很简单，AddJsonFile有个重载，指定reloadOnChange:true即可。
`var builder = new ConfigurationBuilder()`
    `.SetBasePath(Directory.GetCurrentDirectory())`
    `.AddJsonFile("configs/appsettings.json", optional: false, reloadOnChange: true);`




如果你使用.net core类库项目访问appsettiongs.json,你需要
**在项目appsettings.json文件上右键——属性——将“复制到输出目录”项的值改为“始终复制”**