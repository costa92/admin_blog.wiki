
# Contracts 接口文件

  在 `App\Repositories\Contracts` 目录下：
  
  `
    BaseInterface.php
  `
# Eloquents 实现接口文件

 在 `App\Repositories\Eloquents` 目录下：
 
  `
   BaseEloquent.php
  `

# 注册服务数据层的服务：
 
 在App\Providers 目录下创建 RepositoriesServiceProvider 文件

  ```
<?php
/**
 * RepositoriesServiceProvider.php
 *
 * Created by PhpStorm.
 * @author: longqiuhong<longqiuhong@163.com>
 * @ComputerAccount:costa92
 * createTime: 2019/6/22 2:50 PM
 * @copyright Copyright (c) blog (http://www.costalong.com)
 */
namespace App\Providers;

use Illuminate\Support\ServiceProvider;

class RepositoriesServiceProvider extends ServiceProvider
{
    /**
     * Indicates if loading of the provider is deferred.
     *
     * @var bool
     */
    protected $defer = false;


    /**
     * Bootstrap any application services.
     *
     * @return void
     */
    public function boot()
    {

    }


    /**
     * Register any application services.
     *
     * @return void
     */
    public function register()
    {
        $this->app->bind(
            \App\Repositories\Contracts\MenuInterface::class,  
            \App\Repositories\Eloquents\MenuEloquent::class
        );
    }
    /**
     * Get the services provided by the provider.
     *
     * @return array
     */
    public function provides()
    {
        return [];
    }
}
```


## 修改config/app.php 文件中的的 providers 数组添加：

```
   [
    //
    App\Providers\RepositoriesServiceProvider::class,  // 加载数据层
   ]
```



