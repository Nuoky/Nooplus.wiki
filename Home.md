### 注意事项

* 目前只完成了首页相关的模板，用户管理面板、管理员管理面板继续使用material模板。

------------


### 使用

* 套好模板的相关文件在nooplus文件夹内（public、resources），做好备份后，直接覆盖到站点根目录即可。

* 修改AuthController.php文件。

   修改步骤：

```php
// login()部分
    public function login()
    {
        $uid = time().rand(1,10000) ;
        if(Config::get('enable_geetest_login') == 'true')
        {
            $GtSdk = Geetest::get($uid);
        }
        else
        {
            $GtSdk = null;
        }
        return $this->view()->assign('geetest_html',$GtSdk)->display('auth/login.tpl');
    }
```
```php
// login()改后
    public function login($request, $response, $next)
    {
        $ary = $request->getQueryParams();
        $code = "";
        if(isset($ary['code'])){
            $code = $ary['code'];
        }
        $uid = time().rand(1,10000) ;
        if(Config::get('enable_geetest_login') == 'true')
        {
            $GtSdk = Geetest::get($uid);
        }
        else
        {
            $GtSdk = null;
        }
        
        if(Config::get('enable_geetest_reg') == 'true')
        {
            $GtSdk = Geetest::get($uid);
        }
        else
        {
            $GtSdk = null;
        }
        
        return $this->view()->assign('geetest_html',$GtSdk)->assign('enable_invite_code',Config::get('enable_invite_code'))->assign('geetest_html',$GtSdk)->assign('enable_email_verify',Config::get('enable_email_verify'))->assign('code',$code)->display('auth/login.tpl');    
    }
```
```php
// register()部分
    public function register($request, $response, $next)
    {
        $ary = $request->getQueryParams();
        $code = "";
        if(isset($ary['code'])){
            $code = $ary['code'];
        }
        
        $uid = time().rand(1,10000) ;
        
        if(Config::get('enable_geetest_reg') == 'true')
        {
            $GtSdk = Geetest::get($uid);
        }
        else
        {
            $GtSdk = null;
        }
        
        
        
        return $this->view()->assign('enable_invite_code',Config::get('enable_invite_code'))->assign('geetest_html',$GtSdk)->assign('enable_email_verify',Config::get('enable_email_verify'))->assign('code',$code)->display('auth/register.tpl');
    }
```
```php
// register()改后
    public function register($request, $response, $next)
    {
        $ary = $request->getQueryParams();
        $code = "";
        if(isset($ary['code'])){
            $code = $ary['code'];
        }
        $uid = time().rand(1,10000) ;
        if(Config::get('enable_geetest_login') == 'true')
        {
            $GtSdk = Geetest::get($uid);
        }
        else
        {
            $GtSdk = null;
        }
        
        if(Config::get('enable_geetest_reg') == 'true')
        {
            $GtSdk = Geetest::get($uid);
        }
        else
        {
            $GtSdk = null;
        }
        
        return $this->view()->assign('geetest_html',$GtSdk)->assign('enable_invite_code',Config::get('enable_invite_code'))->assign('geetest_html',$GtSdk)->assign('enable_email_verify',Config::get('enable_email_verify'))->assign('code',$code)->display('auth/register.tpl');    
    }
```
> PS：
* nooplus文件夹中有一份示例，可以自行对比差异
* 如果不修改AuthController.php文件，auth/login URL下的注册功能与auth/register URL下的登录功能将不正常。
* 如果不想修改AuthController.php文件，可以自行修改TPL模板删除login.tpl下的注册功能与register.tpl下的登录功能。
* 好吧，我承认我是摸索着修改的，所以不能保证功能正常，推荐“PS2”的方法。

------------

* 编辑.config.php文件
```php
$System_Config['theme']    = 'nooplus';   // 主题
```

------------


* PS：自己没有需求，所以邮件验证、二次验证、验证码功能均未测试过。
