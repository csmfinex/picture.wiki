<span id="php-读写-cookie"></span>
= PHP 读写 COOKIE =

<blockquote><code>在 PHP 中通过 setcookie()函数创建 Cookie。语法格式如下：</code>

<pre class="asp">bool setcookie ( string $name [, string $value [, int $expire = 0 [, string $path [, 

string$domain [, bool $secure = false [, bool $httponly = false ]]]]]])</pre></blockquote>
<span id="创建名称为-name-的-cookie值为-root"></span>
===== 创建名称为 name 的 cookie，值为 root =====

<syntaxhighlight lang="php"><?php

setcookie('name','root'); //设置名称为 name 的 cookie，值为 root

setcookie('xuegod','xueshen',time()+3600); //设置名称为 xuegod 的 cookie 的值为

xueshen，有效时间为 3600 秒

echo date('Y-m-d H:i:s'); //输出当前时间

?></syntaxhighlight>
<blockquote>注意：从图中可以看到 domain 没有设置默认为 当前站点域名，path 默认为 / ，也就是这个<br />
cookie 在整个站点内是有效的，第一个 cookie 没有设置过期时间 expire，默认为 Session ，说明当<br />
浏览器关掉后，会失效。第二个 cookie 过期时间为访问页面时开始 1 个小时候失效。
</blockquote>


<span id="读取-cookie"></span>
===== 读取 Cookie  =====

<blockquote>在 PHP 中可以直接通过超级全局数组$_COOKIE[]来读取浏览器端的 Cookie 值
</blockquote>
<pre class="">&lt;?php
echo $_COOKIE['name']; //读取名称为 name 的 cookie 的值并输出到当前页面
echo &quot;&lt;br/&gt;&quot;; //输出换行，为了显示更明显些，将两个 cookie 的值用 换行
间隔
echo $_COOKIE['xuegod']; //读取名称为 xuegod 的 cookie 的值并输出到当前页面
?&gt;</pre>
<span id="删除-cookie"></span>
===== 删除 Cookie =====

<span id="1）使用-setcookie函数删除-cookie"></span>
====== 1）．使用 setcookie()函数删除 Cookie ======

将 Cookie 的过期时间设置为当前时间减 1 秒，代码如下：

<syntaxhighlight lang="php">setcookie("name", null, time()-1);

 

<?php

 setcookie('xuegod',null,time()-1); //删除名称为 xuegod 的 cookie

?></syntaxhighlight>
 在上面的代码中，time()函数返回以秒表示的当前时间戳，把过期时间减 1 秒就会得到过去的时 间，从而删除 Cookie。

<span id="2）在浏览器中手动删除-cookie"></span>
====== 2）．在浏览器中手动删除 Cookie ======

