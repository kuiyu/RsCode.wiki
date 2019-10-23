1.webapi项目引用RsCode.AspNetCore.dll后

2.webapi项目Startup文件 ConfiguratureService()添加
````csharp
public void ConfigureServices(IServiceCollection services)
        {
          
            services.AddMvc(opt =>
            {
                //统一的消息返回格式
                opt.Filters.Add<Rs.AspNetCore.RsApiResultAttribute>();
            }).AddJsonOptions(o => {
                o.SerializerSettings.DateFormatString = "yyyy-MM-dd HH:mm:ss";
            }).SetCompatibilityVersion(CompatibilityVersion.Version_2_1); 
        }

````
3. api的消息将统一返回如下格式 

```
{
  "success":true
  ,"code":200
  ,"msg":"操作成功"
  ,"targetUrl":null
  ,"result":"2018-06-01 10:32:31"
}

```

仅对请求是/api/开头的路径有效


POST请求，服务端参数定义[FormBody]Class model

客户端要保证 header中"Content-Type"："application/json;charset=utf-8"
```
$.ajax({
            url: '/api/password/change',
                type: 'put',
                data: JSON.stringify(data.field), //转字符，否则可能出现400
                contentType: 'application/json',  //不写可能出现415
                success: function(ret) {
                    if (ret.success)
                    {
                        layer.msg(ret.msg, { icon: 1,time: 3000})
                    }
                    else
                    {
                        layer.msg(ret.msg, { icon: 2, time: 3000 });
                    }
                },
                error: function(err) { }
            });
```
客户端的参数如果是json，要转成字符串后发送到服务器，例var d=JSON.stringify(data); 
