1.webapi项目引用RsCode.AspNetCore.dll后

2.webapi项目Startup文件 ConfiguratureService()添加
`public void ConfigureServices(IServiceCollection services)`
        `{`
          
            `services.AddMvc(opt =>`
            `{`
                `//统一的消息返回格式`
                `opt.Filters.Add<Rs.AspNetCore.RsApiResultAttribute>();`
            `}).AddJsonOptions(o => {`
                `o.SerializerSettings.DateFormatString = "yyyy-MM-dd HH:mm:ss";`
            `}).SetCompatibilityVersion(CompatibilityVersion.Version_2_1); `
        `}`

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