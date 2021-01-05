
| 接口名称  | 请求/响应  |官方文档|
| ------------ | ------------ | ------------ |
|  创建bucket |` qiniu.SendAsync<BucketCreateResponse>(new BucketCreateRequest("mybucket"))`| [七牛开发文档](https://developer.qiniu.com/kodo/1382/mkbucketv3)  | 
|  删除bucket |` qiniu.SendAsync<BucketRemoveResponse>(new BucketRemoveRequest("mybucket"))`| [七牛开发文档](https://developer.qiniu.com/kodo/1601/drop-bucket)  | 
|  获取Bucket列表 | `qiniu.SendAsync<BucketQueryResponse>(new BucketQueryRequest())`| [七牛开发文档](https://developer.qiniu.com/kodo/3926/get-service#4)  | 
|  设置bucket访问权限 |` qiniu.SendAsync<BucketAuthResponse>(new BucketAuthRequest("bucket",0))`| [七牛开发文档](https://developer.qiniu.com/kodo/3946/set-bucket-private)  | 
|  获取 Bucket 空间域名 |` qiniu.SendAsync<BucketDomainResponse>(new BucketDomainRequest("mybucket"))`| [七牛开发文档](https://developer.qiniu.com/kodo/3949/get-the-bucket-space-domain)  | 
| 查看空间标签 |`qiniu.SendAsync<BucketTaggingResponse>(new BucketTaggingRequest("myBucketName"))`| [七牛开发文档](https://developer.qiniu.com/kodo/6315/get-bucket-tagging)  |




