Hello，各位童鞋大家好：
>我叫```fengine```，是```f2e```和```engine```的私生子，其实我的功能很简单，就是让静态HTML文件支持导入功能，类似```Dreamweaver```和```shtml```的```include```功能，不过呢和他们又有些区别，我还支持布局功能哦，什么是布局功能，请各位稍安勿躁，等下会给各位介绍的，下面先介绍指令，在默认分隔符配置下指令格式如下：
* ```<!-- skip -->```： 跳过文件处理，如果发现这个指令我就会跳过文件处理，直接返回这个文件。
* ```<!-- slot -->```： 布局文件中的占位指令，这个指令将会被内容文件替换。
* ```<!-- !layout -->```： 跳过布局文件，如果发现这个指令，我将不会为当前正在处理的文件引用布局文件。
* ```<!-- layout(src) -->```：显式声明布局文件，如果发现这个指令，我将为当前正在处理的文件引用指定的布局文件。
* ```<!-- include(src) -->```： 包含文件，我会用指定的文件替换当前指令。默认被包含的文件不会引用布局文件，除非显式指定布局。
* ```{{data}}```： 数据指令，我会用对应的配置数据替换指令，默认数据有```server,dirname,filename,extname```，分别对应服务器域名，入口文件目录，入口文件文件名，入口文件扩展名。

>好了，终于到说布局文件```layout```的时候了，布局文件类似加壳工具，给要调用他的文件包裹一层壳。功能和```include```类似但是```include```是父文件引用子文件而```layout```是子文件引用父文件，比如：
```html
<!DOCTYPE html>
<html>
  <head>
    <title>fengine</title>
    <link rel="shortcut icon" href="/favicon.ico"/>
    <meta name="renderer" content="webkit"/>
    <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1"/>
    <meta content="text/html; charset=utf-8" http-equiv="content-type"/>
    <link type="text/css" rel="stylesheet" href="/Assets/style/default/base.css"/>
    <link type="text/css" rel="stylesheet" href="/Assets/style/default/{{dirname}}{{filename}}.css"/>
  </head>
  <body>
    <noscript>
      <style type="text/css">
        body {
          padding-bottom: 31px;
        }
        .noscript {
          line-height: 30px; cursor: default;
          background: #fff1a8; width: 100%;
          text-align: center; color: #f00;
          border-top: 1px solid #f0c36d;
          position: fixed; z-index: 35791197;
          left: 0; bottom: 0;
        }
      </style>
      <div class="noscript">
        您已经禁用了浏览器脚本，网站的一些功能可能无法正常使用，如果想获得更好的体验请开启脚本！
      </div>
    </noscript>
    <!-- slot -->
  </body>
</html>
```
就是个布局文件，文档的头部和尾部每个文件都会引用，但是又不适合用```include```的方式，这是就可以用布局文件来实现啦，```<!-- slot -->```会被替换为入口文件的内容。例如根目录下面有个入口文件```index.html```：
```html
<p>Hello, I'm index.html</p>
```
当访问```index.html```的时候，会先读取布局文件，然后将```<!-- slot -->```替换为```index.html```的内容返回给浏览器~，所以浏览器得到得文件是下面这样得内容：
```html
<!DOCTYPE html>
<html>
  <head>
    <title>fengine</title>
    <link rel="shortcut icon" href="/favicon.ico"/>
    <meta name="renderer" content="webkit"/>
    <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1"/>
    <meta content="text/html; charset=utf-8" http-equiv="content-type"/>
    <link type="text/css" rel="stylesheet" href="/Assets/style/default/base.css"/>
    <link type="text/css" rel="stylesheet" href="/Assets/style/default/index.css"/>
  </head>
  <body>
    <noscript>
      <style type="text/css">
        body {
          padding-bottom: 31px;
        }
        .noscript {
          line-height: 30px; cursor: default;
          background: #fff1a8; width: 100%;
          text-align: center; color: #f00;
          border-top: 1px solid #f0c36d;
          position: fixed; z-index: 35791197;
          left: 0; bottom: 0;
        }
      </style>
      <div class="noscript">
        您已经禁用了浏览器脚本，网站的一些功能可能无法正常使用，如果想获得更好的体验请开启脚本！
      </div>
    </noscript>
    <p>Hello, I'm index.html</p>
  </body>
</html>
```
好了，说到这里我的基本作用已经差不多说完了，```include```的功能和```shtml```的功能类似，就不多介绍啦，希望以后能大大减轻各位童鞋的工作负担，Bye~