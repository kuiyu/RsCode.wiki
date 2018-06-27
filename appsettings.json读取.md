例
appsettiongs.json

  //API资源配置

  "ApiResource": {

    //认证授权中心

    "Authority": "http://localhost:60001",

    //api名称
    "ApiName": "api1",

    //https

    "RequireHttpsMetadata": false

  },

获取节点例子

C#代码

using Rs.Config;

 string Authority = AppSettings.Get("ApiResource:Authority");

 string apiName = AppSettings.Get("ApiResource:ApiName");

 string RequireHttpsMetadata = AppSettings.Get("ApiResource:RequireHttpsMetadata");


bool RqueireHttps=Convert.ToBoolean(RequireHttpsMetadata);


