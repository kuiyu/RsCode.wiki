
| 接口名称  | 请求/响应  |官方文档|
| ------------ | ------------ | ------------ |
|  创建bucket | qiniu.SendAsync(new BucketCreateRequest("mybucket"))| [七牛开发文档](https://developer.qiniu.com/kodo/1382/mkbucketv3)  | 
|  删除bucket | qiniu.SendAsync(new BucketRemoveRequest("mybucket"))| [七牛开发文档](https://developer.qiniu.com/kodo/1601/drop-bucket)  | 
|  获取 Bucket 空间域名 | qiniu.SendAsync(new BucketDomainRequest("mybucket"))| [七牛开发文档](https://developer.qiniu.com/kodo/3949/get-the-bucket-space-domain)  | 
| 设置 Bucket 访问权限 | qiniu.SendAsync(new BucketAuthRequest("mybucket", 1));| [七牛开发文档](https://developer.qiniu.com/kodo/3946/set-bucket-private)  |




