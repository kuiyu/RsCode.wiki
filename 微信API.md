``
 services.AddHttpClient();

//微信公众号

services.AddWeChat(options=>
{ 
   Configuration.GetSection("Tencent:WeChat").Bind(options);
});

  //小程序

services.AddWeMp(option =>
 {
    Configuration.GetSection("Tencent:WeMp").Bind(option);
 });

 app.UseWeChat();
``