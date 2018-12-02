1.自定义你的上下文
   定义接口,继承自IUnitOfWorkContext，并实现它
 例：
````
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

3.Startup.cs ConfigureServices()方法中定义
````csharp
 services.AddUnitOfWork<ITestUnitOfWorkContext>(); 
````

4.在仓库层注入你的定义的数据库上下文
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