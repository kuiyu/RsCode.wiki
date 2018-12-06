1.自定义数据库上下文

   定义接口,继承自**IUnitOfWorkContext**，并实现它, 例：

````csharp
public interface ITestUnitOfWorkContext:IUnitOfWorkContext
    {
      ///TODO:你的定义
    }         
    public class TestUnitOfWorkContext : ITestUnitOfWorkContext, IUnitOfWorkContext
    {
        public void SaveChanges()
        {
            throw new NotImplementedException();
        }
    }
````

2.Startup.cs ConfigureServices()方法中添加上下文

````csharp
 services.AddUnitOfWork<ITestUnitOfWorkContext>(); 
````

3.在仓库层注入你的定义的数据库上下文
例 
````
public class TestRepository
{
     ITestUnitOfWorkContext db;
     public TestRepository(ITestUnitOfWorkContext _db)
     {
        db=_db;
     }
}
````