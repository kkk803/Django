# Django4.2LTS框架

## 01 Django入门

#### Django简介

官网：[The web framework for perfectionists with deadlines | Django](https://www.djangoproject.com/)

文档：[Django 文档 | Django 文档 | Django](https://docs.djangoproject.com/zh-hans/5.2/)

Django是一个开放源代码的web应用框架，由python写成。采用了MTV框架模式，即模型M，视图V和模板T。

建议使用**LTS版本**

#### 1.创建虚拟环境（virtualenv和virtualenvwrapper）

```
#先打开cmd

#安装virtualenv(Windows操作系统)
pip install virtualenv virtualenvwrapper-win

#workon 查看虚拟环境
workon

#mkvirtualenv 创建新的虚拟环境
mkvirtualenv env

#rmvirtualenv 删除虚拟环境
rmvirtualenv  env

#进入虚拟环境
workon env
```

##### 创建虚拟环境

```
#创建虚拟环境
mkvirtualenv django4env

#进入虚拟环境
workon django4env
```

#### 2.安装django

pip install django==4.2 -i https://pypi.douban.com/simple       （报错了，应该是镜像问题，删去-i以及后面网址）



```
测试是否安装成功
pip show django
```

#### 3.创建一个Django项目

方式一：进入到指定要存放项目的目录，执行django-admin startproject HelloDjango 来创建一个名字为Hello Django 的工程

方式二：专业版

方式一遇到问题终端没有内容只有光标且无法输入内容，**解决：powershell的path路径问题，添加path**

但是后来发现专业版更方便，下载了专业版

**项目目录和配置文件setting详解**

<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510222301090.png" alt="image-20251022230133848" style="zoom: 50%;" />

<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510231144103.png" alt="image-20251023114426024" style="zoom: 67%;" />

<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510231148458.png" alt="image-20251023114850409" style="zoom: 80%;" />

#### 4.测试服务器的启动

**python manage.py runserver[ip:port]**

改端口的话直接写其他端口，改IP的话写端口+IP，一般不改IP（改也是0.0.0.0，可以让局域网其他电脑访问）

**0.0.0.0（自己访问方式）：**

1、127.0.0.1:8000

2、localhost:8000

3、自己电脑IP:8000

```
可以直接进行服务器运行，默认执行起来的端口号是8000

也可以自己指定IP和端口：
1.监听机器所有可用 ip （电脑可能多个内网/外网ip）：
    python manage.py runserver 0.0.0.0:8000(ip+端口)
2.同时在settings.py中将
	ALLOWED_HOSTS=['*'] #允许其他电脑访问（局域网），上线后可以指定其他哪些服务器来访问我
3.在其他局域网电脑可以通过在浏览器输入Django项目所在的电脑的IP:8000来访问
```

**CTRL+C退出**

#### 5.数据迁移

迁移：将模型映射到数据库的过程

**生成迁移文件：python manage.py makemigrations**

**执行迁移：python manage.py migrate**



> 不需要初始化迁移文件夹。每个应用默认有迁移文件夹migrations
>

database：右侧数据库+sqlite,然后在文件中打开该文件的db.sqlite3

models表结构一旦发生改变就需要重新数据迁移

#### 6.创建应用

**python manage.py startapp App**

创建名称为App的应用

使用应用前需要将应用配置到项目中，在settings.py中将应用加入到INSTALLED_APPS选项中

<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510232019452.png" alt="image-20251023201955278" style="zoom: 67%;" />

#### 7.基本视图

写视图函数Views需要在urls(路由)中加入path('index/', index)，所以在启动服务器点开网址之后网址需要加/index，渲染模板render需要html，在应用app中新建目录templates新建html文件，之后就可以打开对应网页

<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510232050874.png" alt="image-20251023205021714" style="zoom: 67%;" />



<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510232050367.png" alt="image-20251023205056223" style="zoom:67%;" />



<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510232051445.png" alt="image-20251023205130398" style="zoom: 80%;" />

#### **HTTP前后端交互**

<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510232057721.png" alt="image-20251023205755524" style="zoom: 50%;" />

#### Django框架流程

有模板（模板渲染）就经过，没有的话直接视图到浏览器

<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510232104790.png" alt="image-20251023210444726" style="zoom: 50%;" />

#### Django路由器Route的基本使用

<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510240922222.png" alt="image-20251024092215155" style="zoom: 80%;" />



![image-20251024092125616](https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510240921699.png)

![image-20251024092318013](https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510240923143.png)

#### 8.基本模板

```
模板实际上就是用HTML写成的页面
创建模板文件夹templates，在模板文件夹中创建模板文件即HTML文件
在views中加载渲染模板，使用render函数：return render(request,'xxx.html')
```

#### 9.定义模型

在models.py中引入models

```
from django.db import models
```

创建自己的模型类，一定要继承自models.Model

案例驱动：使用模型定义班级，并在模板中显示班级列表

```
# 班级tables：grade
# columns:
班级名称-name
成立时间-date
女生个数-girlnum
男生个数-boynum
是否删除-is_delete
```

**一定要注意python缩进问题**

**views.py新增**

```
from user.models import *

def get_users(request):
# 模型操作：获取所有user
    users=UserModel.objects.all()
    return render(request,'users.html',{'users':users})
```

**users.html**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>所有用户</title>
</head>
<body>
    <h2>所有用户</h2>
    <hr>
    <ul>
        {% for user in users %}
            <li>{{ user.name }},{{ user.age }}</li>
        {% endfor %}
        
    </ul>

</body>
</html>
```

**user/urls.py**

```
from django.urls import path
from user.views import *


#子路由
urlpatterns = [
    path('index/', index,name='index'),
    path('index2/', index2,name='index2'),
    path('users/', get_users, name='users'),
]
```

**models.py**

```
from django.db import models

# 模型Model      <==>            表结构
# 类属性         <==>             表字段
# 对象           <==>             表的一行记录
class UserModel(models.Model):
    name=models.CharField(max_length=30,unique=True)  #对应的SQL:name varchar(30)
    age=models.IntegerField(default=18)  #对应SQL: age int default 18
    sex = models.CharField(max_length=20) #对应SQL:sex varchar(20)
    is_delete = models.BooleanField(default=False)


#注意数据迁移，models表结构一旦发生改变就需要重新数据迁移

#迁移：将模型映射到数据库的过程

#生成迁移文件：python manage.py makemigrations

#执行迁移：python manage.py migrate
```

#### 10.Admin 后台管理系统

在admin.py中将model加入后台管理：

**admin.site.register(Grade)**（文件中）

**增删改查**

创建超级用户：**python manage.py createsuperuser**（终端） 

访问admin后台：http://127.0.0.1:8000/admin/

**后台管理系统中文模式（settings.py）**

```
LANGUAGE_CODE = 'zh-hans'  # en-us 英语，zh-hans 中文
```

**数据显示基本信息，而不是默认的user model1（models.py）**

```
def __str__(self):
    return f'{self.name} - {self.age}'
```

## 02 Django路由Router详解

### 1、路由router

在实际开发过程中,一个Django项目会包含很多的app,这时候如果我们只在主路由里进行配置就会显得杂乱无章,所以通常会在每个app里,创建各自的urls.py路由模块,然后从根路由出发,将app所属的url请求,全部转发到相应的urls.py模块中。而这个从主路由转发到各个应用路由的过程叫做**路由的分发**

##### 路由匹配

```
# 使用url给视图函数传参数
path('index/', index)
path('detail/<int:id>/', detail)

#给ur1取别名,那么在使用此url的地方可以使用别名。比如:
path('index/', index, name='index')
path('detail/<int:id>/', detail, name='detail')

#reverse 在视图函数里面用
reverse('index')='index/'
```

<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510261638040.png" alt="image-20251026163818951" style="zoom:67%;" />



<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510261640839.png" alt="image-20251026164025774" style="zoom: 80%;" />

##### 命名空间

每个应用程序都可能有自己的路由模块。为了防止路由冲突,Django提供了命名空间(**namespace**)的概念。命名空间是一种将路由命名为层次结构的方式,使得在查询路由时可以限定在该命名空间内。

```
#在跟路由中设置命名空间
path('app/',include(('App.urls',"App"),namespace='App'))
```

##### 反向解析

路由反向解析可以在代码中使用路由别名代替URL路径，在修改URL时避免代码中的硬代码依赖，同时提高可读性和可维护性

```
#在视图函数中,反向解析url:
from django.shortcuts import render, redirect, reverse

def buy(request):
	return redirect(reverse('index'))
	return redirect(reverse('detail', args=[2]))
	return redirect(reverse('detail', kwargs={"id": 2}))

# 在templates中,使用别名:
	{% url 'detail' stu.id %}

# 使用命名空间:
# 指定命令空间后,使用反向解析时需要加上命名空间,比如:
# 1. 在视图函数中:
# return redirect(reverse('App:index'))
# 2. 在templates中:
   {% url 'App:index' %}
```

##### 路由传递多个参数

```
 path('userab/<int:a>/<int:b>/',user_ab_view,name='userab'),
```

```
#要和路由中参数名一致，名字对应赋值
def user_ab_view(request,a,b):
    return HttpResponse(f'a:{a} - b:{b}')
```

<img src="C:/Users/k/AppData/Roaming/Typora/typora-user-images/image-20251028162851696.png" alt="image-20251028162851696"  />



**路由正则写法**

```
#正则写法：以前写法
re_path(r'userba/(?P<a>\d+)/(?P<b>d+)/', user_ba_view, name='userba'),
```

##### 重定向Redirect

***导入***

```
from django.shortcuts import render, redirect, reverse
```

```
def buy(request):
	return redirect(reverse('index'))  #return redirect('index/')一样可以跳转
	return redirect(reverse('detail', args=[2]))  #传参数，位置传参
	return redirect(reverse('detail', kwargs={"id": 2}))  #关键字传参，给左边id传值
```

redirect页面跳转，其实就是视图函数之间跳转

## 03 Django模板

### 模板Template

```
在Django框架中,模板是可以帮助开发者快速生成呈现给用户页面的工具
模板的设计方式实现了我们MVT中VT的解耦(M:Model,V:View,T:Template),VT有着N:M的关系,一个V可以调用
任意T,一个T可以供任意V使用           （MVC:Model数据库,View界面,Controller控制器）

模板处理分为两个过程
     加载HTML
     渲染数据  render()
模板主要有两个部分
     HTML静态代码
     模板语言,动态插入的代码段(挖坑,填坑)   {{name}}挖坑
模板中的动态代码段除了做基本的静态填充,还可以实现一些基本的运算,转换和逻辑

静态页面:页面数据是本地固定的
动态页面:页面数据来源于后台服务器

模板中的变量:视图传递给模板的数据,遵守标识符规则
     语法: {{ var }}
     如果变量不存在,则插入空字符串
     
方法不能有参数。
	{{ str }}
	{{ str.upper }}        也就是不可以{{ str.upper() }}  
	{{ str.isdigit }}
	{{ dict.key }}
列表,使用索引,不允许负索引
	items= ['apples', 'bananas', 'carrots' ]
	{{ items.2 }}

模板中的标签
语法 {% tag %}      for if 等
作用
	1. 加载外部传入的变量
	2. 在输出中创建文本
	3.控制循环或逻辑
if 语句:
	格式:
	if单分支
		{% if 表达式 %}
			语句
		{% endif %}

	if双分支
		{% if 表达式 %}
			语句
		{% else %}
			语句
		{% endif %}

	if多分支
		{% if 表达式 %}
			语句
		{% elif 表达式 %}
			语句
		{% else %}
			语句
		{% endif %}
	判断true或false
		{% if today_is_weekend %}
			<p>Welcome to the weekend !< /p>
		{% endif %}

	使用 and or not
		{% if athlete_list and coach_list %}
			<p>Both athletes and coaches are available .< /p>
		{% endif %}

		{% if not athlete_list %}
			<p>There are no athletes .< /p>
		{% endif %}

		{% if athlete_list or coach_list %}
			<p>There are some athletes or some coaches .< /p>
		{% endif %}

	使用 in和not in,
		{% if "bc" in "abcdef" %}
			This appears since "bc" is a substring of "abcdef"
		{% endif %}
		{% if user not in users %}
			If users is a list, this will appear if user isn't an element of the list.
		{% endif %}
```

```
	for 语句:
		{% for 变量 in 列表 %}
			语句1
		{% empty %}
			语句2
		{% endfor %}
		当列表为空或不存在时,执行empty之后的语句

		{{forloop.counter }}表示当前是第几次循环,从1数数
		{% for item in todo_list %}
			<p>{{ forloop.counter }}: {{ item }}</p>
		{%endfor %}

		{{forloop.counter0}}表示当前是第几次循环,从0数数
		{{forloop.revcounter}}表示当前是第几次循环,倒着数数,到1停
		{{forloop.revcounter0}}表示当前第几次循环,倒着数,到0停
		{{forloop.first}}是否是第一个 布尔值
		
		{% for object in objects %}
			{% if forloop.first %}
				<li class="first">
			{% else %}
				<li>
			{% endif %}
			{{ object }}</li>
		{% endfor %}

		{{ forloop.last}}是否是最后一个 布尔值
		{% for link in links %}
			{{ link }}% if not forloop.last %} | {% endif %}
		{% endfor %}
		
		
		forloop.parentloop
		{% for country in countries %}
		<table>
			{% for city in country.city_list %}
			<tr>
				<td>Country #{{ forloop.parentloop.counter }}</td>
				<td>City #{{ forloop.counter }}</td>
				<td>{{ city }}</td>
			</tr>
			{% endfor %}
		</table>
		{% endfor %}
		
		
注释:             CTRL+/
	单行注释
	{# 被注释掉的内容 #}

	多行注释
	{% comment %}
		内容
	{% endcomment %}

过滤器:
	{{ var|过滤器 }}
	作用:在变量显示前修改

	add {{ value|add:2 }}
	没有减法过滤器,但是加法里可以加负数
		{{ value|add :- 2 }}
	lower
		{{ name|lower }}   小写
	upper
		{{ my_list|first|upper }}	变量的第一个值变成大写
	截断:
		{{ bio|truncatechars:30 }}
	过滤器可以传递参数,参数需要使用引号引起来
	比如join:{{ students|join:'='}}

	默认值:default,格式{{var|default:value}}
	如果变量没有被提供或者为False,空,会使用默认值

	根据指定格式转换日期为字符串,处理时间的
	就是针对date进行的转换	
	
HTML转义
	将接收到的数据当成普通字符串处理还是当成HTML代码来渲染的一个问题
	渲染成html:
		{{ code | safe }}

	关闭自动转义
		{% autoescape off%}
			code
		{% endautoescape %}
	打开自动转义转义
		{% autoescape on%}
			code
		{% endautoescape %}
		
模板继承
	block:      #写在父模板中，相当于挖一个坑，让子模版继承之后再填坑
		{% block XXX%}
			code
		{% endblock %}

	extends 继承,写在开头位置  #子模版继承对应父模板
		{% extends'父模板路径'%}

	include:加载模板进行渲染    #引入其他模板文件
		{% include'模板文件'%}

	{{ block.super }}:获取父模板中block中的内容   #继承时，也使用父模板中内容；不写默认子模版会将父模板中替代掉
```

### 模板语法

#### 变量

stars嵌套列表

![image-20251030112356378](C:/Users/k/AppData/Roaming/Typora/typora-user-images/image-20251030112356378.png)

#### 标签

##### if语句

```
{# 标签 #}

<h3>if语句</h3>
<h4>if单分支</h4>
{% if age >= 18 %}   {# 注意:不能是age>=18,需要加空格！！！！ #}
    <p>{{ name }} 成年</p>
{% endif %}

<h4>if双分支</h4>
{% if age < 18 %}     {# 注意:也是需要加空格！！！ #}
    <p>{{ name }} 未成年 </p>
{% else %}
    <p>{{ name }} 成年了！</p>
{% endif %}

<h4>if多分支</h4>
{% if age < 18 %}     {# 注意:也是需要加空格！！！ #}
    <p>{{ name }} 未成年 </p>
{% elif age < 60 %}
    <p>{{ name }} 壮年 </p>
{% else %}
    <p>{{ name }} 老年人 </p>
{% endif %}


<h4>结合运算符</h4>
{% if age >= 18 and age < 60 %}
    <p>{{ name }} 是壮年，风华正茂，小年轻！</p>
{% elif age < 18 or age >= 60 %}
    <p>{{ name }} 未成年或者是老年人！ </p>
{% endif %} 

{% if 'movie' in likes  %}
    <p>{{ name }} 喜欢movie </p>
{% endif %}

<br><br>
```

##### for循环

```
<h3>for循环语句</h3>
{% for like in likes %}
    <p>{{ like }}</p>
{% endfor %}

<h4>empty</h4>
{% for like in likes2 %}
    <p>{{ like }}</p>
{% empty %}
    <p>likes2 为空或不存在</p>
{% endfor %}


<h4>下标</h4>
{% for like in likes %}
    <p>
        counter0:{{ forloop.counter0 }},
        counter:{{ forloop.counter }},
        revcounter0:{{ forloop.revcounter0 }},
        revcounter:{{ forloop.revcounter }},

    {% if forloop.first %}
        <b>- first</b>
    {% endif %}
    {% if forloop.last %}
        <b>- last</b>
    {% endif %}
    </p>
{% endfor %}

<h4>循环嵌套</h4>
<table border="1" width="500">
    {% for star in stars %}
        <tr>
            {# 一行，多少次循环，多少个tr,多少行 #}
            {% for s in star %}{# 遍历star里面的名字，列 #}
                <td>
                {{ s }}-
                {{ forloop.parentloop.counter }}- {# forloop是当前循环，即当前循环的父循环 #}
                {{ forloop.counter }} {# 当前循环的位次 #}
                </td>
            {% endfor %}
            
        </tr>
    {% endfor %}
    

</table>
```

<img src="C:/Users/k/AppData/Roaming/Typora/typora-user-images/image-20251030121830478.png" alt="image-20251030121830478" style="zoom:67%;" />  

#### 过滤器

```
<h4>过滤器</h4>
<p>age = {{ age }}</p>
<p>age|add:2 = {{ age|add:2 }}</p>
<p>age|add:-2 = {{ age|add:-2 }}</p>  {# 减 #}

<p>name = {{ name }}</p>
<p>name|first|upper = {{ name|first|upper }}</p> {# 名字需要是拼音，名字的第一个字母大写 #}
<p>name|last|lower = {{ name|last|lower }}</p> {# 小写 #}
<p>name|title = {{ name|title }}<p/> {# {{ name|title }} 的作用是将字符串 name 转换为 标题格式（每个单词的首字母大写，其余字母小写） #}
<p>name|truncatechars:4 = {{ name|truncatechars:4 }}</p> {# 显示多少字符 #}


<p>likes = {{ likes }}</p>
<p>likes = {{ likes|join:'+' }}</p> {# 拼接，用+连接 #}

<p>likes2 = {{ likes2 }}</p>
<p>likes = {{ likes|default:'swim'}}</p>
<p>likes2 = {{ likes2|default:'swim'}}</p>

<p>dt = {{ dt }}</p>
<p>dt = {{ dt|date:'y-m-d' }}</p> {# year,month,date #}
<p>dt = {{ dt|date:'Y-m-d' }}</p> {# y是后两位年份，Y是完整年份 #}

<h5>html解析</h5>
<p>code = {{ code }}</p>
<p>code = {{ code|safe }}</p> {# 代码是安全的，HTML解析出来，也就是加粗 #}
<p>code2 = {{ code2 }}</p>
{#  <p>code2 = {{ code2|safe }}</p>#}{# 会死循环跳出弹窗，所以不安全 #}

{% autoescape off %} {# off相当于safe,on则相反 #}
    {{ code }}
{% endautoescape %}
```

**视图函数**

<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510302055020.png" alt="image-20251030205548906" style="zoom:67%;" />

**问题**：视图函数中code2中JavaScript代码在html解析后无法跳出弹窗
**解决**：这段代码中误将；写成，，但无报错，Python不会检查字符串是否符合JavaScript语法，只会检查Python语法



#### 继承

<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510302142074.png" alt="image-20251030214235964" style="zoom:67%;" />



<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510302143686.png" alt="image-20251030214331581" style="zoom:67%;" />

<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510302144045.png" alt="image-20251030214435955" style="zoom:67%;" />

**child_include**

```
<ol>
    <li>前锋</li>
    <li>Python</li>
    <li>Django</li>
</ol>
```

#### Django项目集成Jinja2 模板引擎

jinja2宣称比Django默认模板引擎快10-20倍，性能更好，功能更全（可以使用函数）

**1.安装jinja2模块**

```
pip install jinja2
```

**2.在settings.py所在目录中创建jinja2_env.py文件,并写入以下内容**

```
from django.templatetags.static import static
from django.urls import reverse
from jinja2 import Environment

def environment( ** options):
	env = Environment( ** options)
	env.globals.update({
		'static': static,
		'url': reverse,
})
	return env
```

**3.在settings.py中配置Jinja2模板引擎**

**同时配置`Jinja2` 和 `DjangoTemplates`**

<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202510311551514.png" alt="image-20251031155148401" style="zoom:67%;" />

```
#这里要添加environment,并指定到jinja2_env文件中的environment
'environment': 'DjangoPro2.jinja2_env.environment',
```



**区别：**

```
<p>name:{{ name }}</p>
{% for n in name %}
    <b>{{ n }}</b>
{% endfor %}
<hr>
{% for n in name %}
    <div>{{ loop.index }}:{{ n }}</div>{# 就不能用forloop.counter #}
{% endfor %}
<hr>
{# Jinja2 是可以使用函数调用的 Django不能调用有参数的函数，不能打括号 #}
{% for i in range(1,4) %}
    <div>{{ i }}</div> 1-3
{% endfor %}
```

## 04 Django模型基础

### 一、models 字段类型

```
# 概述
django根据属性的类型确定以下信息
	·当前选择的数据库支持字段的类型
	·渲染管理表单时使用的默认html控件
	·在管理站点最低限度的验证
django会为表增加自动增长的主键列,每个模型只能有一个主键列,如果使用选项设置某属性为主键列后,
则django不会再生成默认的主键列

# 属性命名限制
·遵循标识符规则
·由于django的查询方式,不允许使用连续的下划线
	定义属性时,需要字段类型,字段类型被定义在django.db.models.fields目录下,为了方便使用,
被导入到django.db.models中

# 使用方式
·导入from django.db import models
·通过models.Field创建字段类型的对象,赋值给属性

#逻辑删除和物理删除
对于重要数据都做逻辑删除,不做物理删除,实现方法是定义is_delete属性,类型为BooleanField,
默认值为False
is_delete = models. BooleanField(default=False)

# 常用字段类型:
. AutoField
·一个根据实际ID自动增长的IntegerField,通常不指定,如果不指定,主键字段id将自动添加到模型中

·CharField(max_length=字符长度)
·字符串,默认的表单样式是 Input

. TextField
·大文本字段,一般超过4000使用,默认的表单控件是Textarea

.IntegerField
·整数

.DecimalField(max_digits=None, decimal_places=None)
·使用python的Decimal实例表示的十进制浮点数
·参数说明
. DecimalField.max_digits
·位数总数
.DecimalField.decimal_places
·小数点后的数字位数

.FloatField
·用Python的float实例来表示的浮点数

.BooleanField
·True/False 字段,此字段的默认表单控制是CheckboxInput

.DateField([auto_now=False, auto_now_add=False])
·使用Python的datetime.date实例表示的日期
·参数说明
	.DateField.auto_now
		·每次保存对象时,自动设置该字段为当前时间,用于“最后一次修改”的时间戳,它总是使用当前日期,
默认为false
	.DateField.auto_now_add
		·当对象第一次被创建时自动设置当前时间,用于创建的时间戳,它总是使用创建时的日期,默认为false
注意:auto_now_add,auto_now, and default 这些设置是相互排斥的,
	他们之间的任何组合将会发生错误的结果

.TimeField
·使用Python的datetime.time实例表示的时间,参数同DateField

.DateTimeField
·使用Python的datetime.datetime实例表示的日期和时间,参数同DateField

.FileField
·一个上传文件的字段

. ImageField
·继承了FileField的所有属性和方法,但对上传的对象进行校验,确保它是个有效的image
需要安装Pillow:"pip install Pillow"

```

### 二、常用字段参数

```
#常用字段选项(通过字段选项,可以实现对字段的约束):
1. null=True
	数据库中字段是否可以为空
2. blank=True
	django的Admin 中添加数据时是否可允许空值

一般null=True & blank=True 搭配着用,出现null=True就用上blank=True

3. primary_key = True
	主键,对AutoField设置主键后,就会代替原来的自增 id 列
4. auto_now 和 auto_now_add
	auto_now 自动创建 --- 无论添加或修改,都是当前操作的时间
	auto_now_add 自动创建 --- 永远是创建时的时间
5、choices (后台admin下拉菜单)
	USER_TYPE_LIST = (
		(1,‘超级用户'),
		(2,‘普通用户'),
	)
	user_type = models.IntegerField(choices=USER_TYPE_LIST,
								default=1,
								verbose_name='用户类型')
6、mak_length 最大长度
7. default	默认值
8. verbose_name	Admin(后台显示的名称)中字段的显示名称
9. name| db_column	数据库中的字段名称
10. unique=True	不允许重复
11. db_index = True	数据库索引,例如:如果你想通过name查询的更快的话,给他设置为索引即可
12、editable=True 在Admin里是否可编辑,不可编辑则不显示
13、设置表名
	class Meta:
		db_table = 'person'
```



### 三、models基本操作

```
一般的数据库操作流程:
	1. 创建数据库,设计表结构和字段
	2. 连接Mysq1数据库,并编写数据访问层代码
	3. 业务逻辑层去调用数据访问层执行数据库操作

	Django通过Model操作数据库,不管你数据库的类型是MySql或者Sqlite,Django自动帮你生成相应数据库类型的
SQL语句,所以不需要关注SQL语句和类型,对数据的操作Django帮我们自动完成。只要会写Model就可以了。
	django使用对象关系映射(Object Relational Mapping,简称ORM)框架去操控数据库。
	ORM(Object Relational Mapping)对象关系映射,是一种程序技术,用于实现面向对象编程语言里不同类型系
统的数据之间的转换。
```

#### 增删改查

```
# ORM:
	模型   < = >  表
	类结构  ->   表结构
	对象    ->  表的一条数据
	类属性  ->   表的字段

# models基本操作
#增:
	1)创建对象实例,然后调用save方法:
		obj = Author()
		obj.first_name = 'zhang'
		obj.last_name = 'san'
		obj. save()
	2)创建对象并初始化,再调用save方法:
		obj = Author(first_name='zhang', last_name='san')
		obj.save()
	3)使用create方法
		Author.objects.create(first_name='li', last_name='si')
	4)使用get_or_create方法,可以防止重复
		Author.objects.get_or_create(first_name='zhang', last_name='san')
#删:				
   使用Queryset的delete方法:
	#删除指定条件的数据
	Author.objects.filter(first_name='zhang').delete()
	#删除所有数据
	Author.objects.all().delete()
	注意:objects不能直接调用delete方法。

   使用模型对象的delete方法:
	obj = Author.objects.get(id=5)
	obj.delete()
	
#改:
	Author.objects.filter(last_name='dfdf').update(last_name='san')
	模型没有定义update方法,直接给字段赋值,并调用save,能实现update的功能,比如:
		obj = Author.objects.get(id=3)
		obj.first_name = 'zhang'
		obj.save()
	save更新时会更新所有字段。如果只想更新某个字段,减少数据库操作,可以这么做:
		obj.first_name ='li'
		obj.save(update_fields=['first_name'])
		
#查:
	get():获取单条数据:
			Author.objects.get(id=123)
			如果没有找到符合条件的对象,会引发模型类.DoesNotExist异常
			如果找到多个,会引发模型类.MultipleObjectsReturned 异常
	first():返回查询集(QuerySet)中的第一个对象
	last():返回查询集中的最后一个对象
	count():返回当前查询集中的对象个数
	exists():判断查询集中是否有数据,如果有数据返回True没有反之
	all():获取全部数据:
		Author.objects.all()
	values():获取指定列的值,可以传多个参数!返回包含字典的列表(保存了字段名和对应的值)
		Author.objects.all().values('password')
	values_list():获取指定列的值,可以传多个参数!返回包含元组列表(只保存值)
		Author.objects.all().values_list('password')


# select * from Author where id > 1

进阶操作:
	#获取个数
	Author.objects.filter(name='seven').count()

	Author.objects.filter(id__gte=1)#获取id大于1的值
	# select * from Author where id >= 1

	Author.objects.filter(id__gt=1)#获取id大于或等于1的值
	# select * from Author where id > 1

	Author.objects.filter(id__lt=10)#获取id小于10的值
	# select * from Author where id < 10

	Author.objects.filter(id__lte=10)#获取id小于或等于10的值
	# select * from Author where id <= 10

	Author.objects.filter(id__lt=10, id__gt=1)#获取id大于1且 小于10的值
	# select * from Author where id < 10 and id > 1

	Author.objects.filter(id__in=[11, 22, 33])	#获取id在11、22、33中的数据
	# select * from Author where id in (11,22,33)
	
	Author.objects.exclude(id__in=[11, 22, 33]) # not in
	# select * from Author where id not in (11,22,33)

	Author.objects.filter(name__contains="ven")#contains(和数据库中1ike语法相同)
	# select * from Author where name like '%ven%'

	Author.objects.filter(name__icontains="ven")#icontains大小写不敏感

	Author.objects.filter(name__regex="^ven") # 正则匹配
	Author.objects.filter(name__iregex="^ven")#正则匹配,忽略大小写
	
	Author.objects.filter(age__range=[10,20]#范围bettwen and

	# startswith, istartswith, endswith, iendswith:
	# 以什么开始,以什么结束,和上面一样带i的是大小写不敏感的,其实不带i的也忽略大小写

	Author.objects.filter(name='seven').order_by('id')# asc升序
	Author.objects.filter(name='seven').order_by('-id')# desc降序

	Author.objects.all()[10:20] #切片,取所有数据的10条到20条,分页的时候用的到,
									#下标从0开始,不能为负数,可以实现分页
	
#手动分页
page 页码
per_page 每页数量 =5
第1页(page=1):0-4 =>[0:5]
第2页(page=2):5-9 => [5:10]
第3页(page=3):10-14 =>[10:15]
第4页(page=4):15-19 =>[15:20]
....
每一页数据范围:
[(page-1)*per_page: page*per_page]

# 聚合
使用aggregate()函数返回聚合函数的值
	Avg:平均值
	Count:数量
	Max:最大
	Min: 最小
	Sum:求和
from django.db.models import Count, Min, Max, Sum
Author.objects.aggregate(Max('age'))

```

## 05 Django模型进阶

### 一、配置MySQL

```
1,安装mysq1

2,MTSQL驱动
使用mysqlclient
pip install mysqlclient

(如果上面的命令安装失败,则尝试使用国内豆瓣源安装:
pip install -i https://pypi.douban.com/simple mysqlclient
)
(Linux Ubuntu下需要先安装:apt install libmysqld-dev
				  再安装:apt install libmysqld-dev
)

2,在Django中配置和使用mysq1数据库
使用mysq1数据库,settings中配置如下:

#MySQL数据库配置
#DATABASES = {
#     'default': {
#         'ENGINE': 'django.db.backends.mysql',
#         'NAME': 'modeldb1',#数据库名字
#         'USER': 'root',
#         'PASSWORD': '123456',
#         'HOST': '127.0.0.1',#IP，主机
#         'PORT': '3306',#端口PORT
#     }
# }
```

### 二、多模块关联关系



```
多个模块关联
    关联分类
        ·ForeignKey:一对多,将字段定义在多的端中
        ·ManyToManyField:多对多,将字段定义在两端的任意一端中
        ·OneToOneField:一对一,将字段定义在任意一端中

一对多关系,举例说明(一对一,多对多类似):
    一个班级可以有多个学生,一个学生只能属于一个班级
    class Grade(models.Model):
    	name = models.CharField(max_length=20)
    class Student(models.Model):
    	name = models.CharField(max_length=20)
    	grade = models. ForeignKey(Grade,on_delete=)

        对象的使用:
        	正向(在Student这边,有grade属性的这一边):
            	获取学生所在班级(对象):stu.grade
            	获取学生所在班级的属性:stu.grade.name
            反向(在Grade这边):
            	获取班级的所有学生(获取Manager对象):grade.student_set
            	获取班级的所有学生(获取QuerySet查询集):grade.student_set.all()

        filter(),get()等操作中的使用:
        	正向(在Student这边,有grade属性的这一边):
       			Student.objects.filter(属性__name='1')
        	如: Student. objects. filter(grade__name='1')
        	反向(在Grade这边):
                Grade.objects.filter(类名小写__id=7)
            如: Grade.objects.filter(student__id=7)
```



<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202511041938937.png" alt="image-20251104193831771" style="zoom:80%;" />

<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202511041939330.png" alt="image-20251104193947167" style="zoom:80%;" />



### 三、Model连表结构

```
一对多:models.ForeignKey(其他表)
多对多:models.ManyToManyField(其他表)
一对一:models.OneToOneField(其他表)
应用场疆:
	一对多:当一张表中创建一行数据时,有一个单选的下拉框(可以被重复选择)
		例如:创建用户信息时候,需要选择一个用户类型【普通用户】【金牌用户】【铂金用户】
	多对多:在某表中创建一行数据时,有一个可以多选的下拉框。(猫眼App,淘票票,格拉瓦电影)
		例如:创建用户信息,需要为用户指定多个爱好。
	一对一:在某表中创建一行数据时,有一个单选的下拉框(下拉框中的内容被用过一次就消失了)
		例如:有个身份证表,有个person表。每个人只能有一张身份证,一张身份证也只能对应一个人,这就是一对一关系。
```

#### 一对多关联

```
一对多关系,即外键
	为什么要用一对多。先来看一个例子。有一个用户信息表,其中有个用户类型字段,存储用户的用户类型。如下:
      class UserInfo(models.Model):
        username = models.CharField(max_length=32)
        age = models. IntegerField()
        user_type = models.CharField(max_length=10)
	不使用外键时用户类型存储在每一行数据中。如使用外键则只需要存储关联表的id即可,能够节省大量的存储空间。同时使用外键有利于维持数据完整性和一致性。
	当然也有缺点,数据库设计变的更复杂了。每次做DELETE 或者UPDATE都必须考虑外键约束。

	刚才的例子使用外键的情况:单独定义一个用户类型表:
    class UserType(models.Model):
        caption = models.CharField(max_length=32)

    class UserInfo(models.Model):
        user_type = models. ForeignKey('UserType')
        username = models.CharField(max_length=32)
        age = models. IntegerField()

我们约定:
    正向操作:ForeignKey在UserInfo表里,如果根据UserInfo去操作就是正向操作。
    反向操作:ForeignKey不在UserType里,如果根据UserType去操作就是反向操作。
    
一对多的关系的增删改查:
    正向操作:
   		 增
            1)创建对象实例,然后调用save方法:
                obj = UserInfo(name='li', age=44, user_type_id=2)
                obj.save()
            2)使用create方法
                UserInfo.objects.create(name='li', age=44, user_type_id=2)
            3)使用get_or_create方法,可以防止重复
            	UserInfo.objects.get_or_create(name='li', age=55, user_type_id=2)
            4)使用字典。
                dic = {'name' :'zhangsan','age' :18,'user_type_id':3}
                UserInfo.objects.create( ** dic) 
            5)通过对象添加
                usertype = UserType.objects.get(id=1)
                UserInfo.objects.create(name='li', age=55, user_type=usertype)
                
            删
           	 和普通模式一样删除即可。如:
                UserInfo.objects.filter(id=1).delete()

            改
			 和普通模式一样修改即可。如:
                UserInfo.objects.filter(id=2).update(user_type_id=4)
            查
             正向查找所有用户类型为钻石用户的用户,使用双下划线:
                users = UserInfo.objects.filter(user_type_caption_contains='钻石')
                正向获取关联表中的属性可以直接使用点.语法,比如:
                		获取users查询集中第一个用户的caption:
                users[0].user_type.caption
                
                
                
                


        反向操作:
        	增(一般使用正向增即可)
        		通过usertype来创建userinfo
        		1) 通过userinfo_set的create方法
                    #获取usertype实例
                    ut = UserType.objects.get(id=2)
                    #创建userinfo
                    ut.userinfo_set.create(name='smith',age=33)

            删
                删除操作可以在定义外键关系的时候,通过on_delete参数来配置删除时做的操作。
                on_delete参数主要有以下几个可选值:
                	models.CASCADE	默认值(Django1.11),表示级联删除,即删除UserType时,相关联的UserInfo也会被删除。
                	models. PROTECT	保护模式,阻止级联删除。
                    models.SET_NULL 置空模式,设为null,null=True参数必须具备
                    models.SET_DEFAULT 置默认值 设为默认值,default参数必须具备
                    models.SET()	删除的时候重新动态指向一个实体访问对应元素,可传函数
                    models.DO_NOTHING	什么也不做。(Django1.11)
                    注意:修改on_delete参数之后需要重新同步数据库,如果使用

            改

                和普通模式一样,不会影响级联表。

            查

                通过usertype对象来查用户类型为1的用户有哪些
                obj=SserType.objects.get(id=1)
                obj.userinfo_set.all()

                可以通过在定义foreignkey时指定related_name来修改默认的userinfo_set,
                比如指定related_name为info
                	user_type = models. ForeignKey('UserType', related_name='info' )
                指定related_name之后,反向查的时候就变成了:
                	obj.info.all()
                获取用户类型为1且用户名为shuaige的用户
                	obj.info.filter(username='shuaige')
                外键关系中,django自动给usertype加了一个叫做userinfo的属性。使用双下划线,
                可以通过userinfo提供的信息来查usertype(了解)
                    user_type_obj = UserType.objects.get(userinfo_username='zs')
```

#### 多对多关联

```
多对多关系
    针对多对多恶系django会自动创建第三张表。也可以通过through参数指定第三张表。
    用户和组是典型的多对多关系:
        class Group(models.Model):
            name = models.CharField(max_length=20)

            def _str_(self):
                return self.name

        class User(models.Model):
            name = models.CharField(max_length=64)
            password = models.CharField(max_length=64)
            groups = models.ManyToManyField(Group)

            def _str_(self):
                return self.name

操作:
    增:

        先分别创建user和group,再使用add关联
            u = User(name='aa', password='123' )
            u.save()
            g = Group(name='g5')
            g . save ()
        通过Manager对象使用add()方法
            u.groups.add(g) 或 g.user_set.add(u)

    删:
    	和一对多类似,删除user或group会级联删除user_groups表中的关联数据
    改:
        和一对多类似,只修改当前表
    查:
		正向:
            查询id=2的用户所在的所有组group
            u = User.objects.get(id=2)
            u.groups.all()
        反向:
            查询id=1的组中包含的所有用户
            g = Group.objects.get(id=1)
            g.user_set.all()
            
```

#### 一对一关联

```
一对一关系
	一对一不是数据库的一个连表操作,而是Django独有的一个连表操作。一对一关系相当于是特殊的一对多关系,只是相当于加了unique=True。
	一个人只能有一张身份证,一张身份证对应一个人,是一个典型的一对一关系。
        class IdCard(models.Model):
            idnum = models.IntegerField()
            def _str_(self):
                return str(selfidnum)

        class Person(models.Model):
            idcard = models.OneToOneField(IdCard)
            name = models.CharField(max_length=20)
            def _str_(self):
                return self.name

    一对一关系比较简单。两种表互相都有对方。比如:
        >>> lisi = Person.objects.get(id=3)
        >>> lisi.idcard

        <IdCard: 123456>
        >>> ids = IdCard.objects.get(id=3)
        >>> ids.person
        <Person:lisi>
```

## 06 Django图书馆综合项目

### 图书馆项目

```
创建一个项目,用来说明出版社,书籍和作者的关系。
假定关系:作者:书籍=>1:n(一本书由一个作者完成,一个作者可以创作多本书)
		出版社:书籍=>n:n (一个出版社可以出版多本书,一本书可以由多个出版社出版)
要求：
    1.在书籍的book_index.html中有一个“查看所有书籍”的超链接按钮,点击进入书籍列表book_list.htm1页面.
    2.在书籍的book_list.html中显示所有书名,点击书名可以进入书籍详情book_detail.html(通过书籍id)
    3.在书籍book_detail.html中可以点击该书的作者和出版社,进入作者详情的author_detail.html和出版社详情的publisher_detail.html页面

# 作者
class Author(models.Model):
    first_name = models.CharField(max_length=30)
    last_name = models.CharField(max_length=30)
    email = models. EmailField()
    gender = models. BooleanField(default=True)

    def _str_(self):
        return self.first_name + self.last_name
        
# 出版社
class Publisher(models.Model):
    name = models.CharField(max_length=30)
    address =models.CharField(max_length=100)
    city = models.CharField(max_length=30)
    state_province = models.CharField(max_length=30)
    country = models.CharField(max_length=20)
    website = models.URLField()

    def _str_(self):
        return self.name        
        
# 书籍
class Book(models.Model):
    title =models.CharField(max_length=100, verbose_name='书名')
    publish_date =models.DateField(verbose_name='出版时间')
    #外键,book:author =N:1
    # on_delete=models.CASCADE:级联删除
    author = models. ForeignKey(Author, on_delete=models. CASCADE, verbose_name='(F')
    #多对多关系,book:publisher=N:N
    publishers = models.ManyToManyField(Publisher, verbose_name='出版社')

    def__str__(self):
        return self.title

```



## 07 Django 视图Views

### Views视图

#### HttpRequest和HttpResponse

```
Django中的视图主要用来接受Web请求,并做出响应。
视图的本质就是一个Python中的函数
视图的响应分为两大类
    1)以Json数据形式返回 (JsonResponse)
    2)以网页的形式返回
        2.1)重定向到另一个网页 (HttpResponseRedirect)
        2.2)错误视图(4XX,5XX)(HttpResponseNotFound, HttpResponseForbidden,
        HttpResponseNotAllowed等)
视图响应过程:
    浏览器输入->urls 路由匹配->视图响应->回馈到浏览器
视图参数:
    1)一个HttpRequest的实例,一般命名为request
    2)通过ur1正则表达式传递过来的参数
位置:
    通常在应用下的views.py中定义
    错误视图:
        404视图(页面没找到)
        400视图(客户操作错误)
        500视图(服务器内部错误)
```

#### HttpRequest

服务器在接收到Http请求后,会根据报文创建HttpRequest对象
视图中的第一个参数就是HttpRequest对象
Django框架接收到http请求之后会将http请求包装为HttpRequest对象,之后传递给视图。



```
request常用属性和方法:
    属性:			path        请求的完整路径
                 method   	请求的方法,常用GET,POST
                  GET 	 	类似字典的参数,包含了get的所有参数
                  POST	 	类似字典的参数,包含了post所有参数
                  FILES  	类似字典的参数,包含了上传的文件
                  COOKIES 	字典,包含了所有COOKIE
                  session         类似字典,表示会话
                  META['REMOTE_ADDR' ]
    方法:	is_ajax()			判断是否是ajax(),通常用在移动端和JS中
		 get_full_path(}	  返回包含参数字符串的请求路径.

QueryDict:	类字典的对象
    类似字典的数据结构。与字典的区别:可以存在相同的键。
    QueryDict中数据获取方式
        dict['uname']或 dict.get('uname)
        获取指定key对应的所有值
        dict.getlist('uname')

```

#### HttpResponse

```
服务器返回给客户端的数据
HttpResponse由程序员自己创建:
    1)不使用模板,直接调用HttpResponse(),返回HttpResponse对象。
    2)调用模板,进行渲染。
        使用render
        	 render(request, template_name[, context])
			 request		请求体对象
             template_name 	模板路径
             context    	字典参数,用来填坑
             
             
属性:content		 返回的内容
	charset		  编码格式
	status_code	  响应状态码(2xx,3xx,4xx,5xx)

方法:
	write(xxx)			直接写出文本
	flush()				冲刷缓冲区
	set_cookie(key,value='xxx',max_age=None)		设置cookie
	delete_cookie(key)	删除cookie
	
HttpResponse子类
    HttpResponseRedirect
        响应重定向:可以实现服务器内部跳转
        return HttpResponseRedict('/grade/2030')
        使用的时候推荐使用反向解析
    JsonResponse
        返回Json数据的请求,通常用在异步请求上
            JsonResponse (dict)
            返回json数据时,Content-type是application/json
```

## 08 Django会话技术 Cookie & Session

### Cookie 和 Session

#### Cookie

```
	理论上,一个用户的所有请求操作都应该属于同一个会话,而另一个用户的所有请求操作则应该属于另一个会话,二者不能混淆,而Web应用程序是使用HTTP协议传输数据的。HTTP协议是无状态的协议。一旦数据交换完毕,客户端与服务器端的连接就会关闭,再次交换数据需要建立新的连接。这就意味着服务器无法从连接上跟踪会话。要跟踪该会话,必须引入一种机制。
	Cookie就是这样的一种机制。它可以弥补HTTP协议无状态的不足。在Session出现之前,基本上所有的网站都采用Cookie来跟踪会话。
	Cookie实际上是一小段的文本信息。客户端请求服务器,如果服务器需要记录该用户状态,就使用response向客户端浏览器颁发一个Cookie。客户端浏览器会把Cookie保存起来。当浏览器再请求该网站时,浏览器把请求的网址连同该Cookie一同提交给服务器。服务器检查该Cookie,以此来辨认用户状态。服务器还可以根据需要修改Cookie的内容。
	由于HTTP是一种无状态的协议,服务器单从网络连接上无从知道客户身份。怎么办呢?就给客户端们颁发一个通行 证吧,每人一个,无论谁访问都必须携带自己通行证。这样服务器就能从通行证上确认客户身份了。这就是Cookie的工作原理。
	cookie本身由服务器生成,通过Response将cookie写到浏览器上,下一次访问,浏览器会根据不同的规则携带cookie过来。
	注意:cookie不能跨浏览器,一般不跨域

    设置cookie(使用response设置):
        response.set_cookie(key,value[,max_age=None,expires=None])
            max_age:整数 单位为秒,指定cookie过期时间
                    设置为None:浏览器关闭失效,默认值
        expires:指定过期时间,还支持datetime或timedelta,可以指定一个具体日期时间
            expires=datetime.datetime(2030, 1, 1, 2, 3, 4)
            或 datetime.datetime.now() + datetime.timedelta(days=10)

        注意:max_age和expries两个选一个指定
        # response.set_cookie('username', username, max_age=10)
        # response.set_cookie("username", username1, expires=d)

    获取cookie(使用request获取):
        request.COOKIES.get('username')
    删除cookie(使用response删除):
        response.delete_cookie('username')

    cookie存储到客户端
    优点:
        数据存在在客户端,减轻服务器端的压力,提高网站的性能。
    缺点:
        安全性不高:在客户端机很容易被查看或破解用户会话信息
```



<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202511080023228.png" alt="image-20251108002327055" style="zoom:67%;" />

#### Session

```
服务器端会话技术,依赖于cookie.
    django中启用SESSION
        settings
            INSTALLED_APPS:
                'django.contrib.sessions'
            MIDDLEWARE:
				'django.contrib.sessions.middleware.SessionMiddleware'
基本操作
    设置Sessions值(使用request设置)
        request.session['user_id'] = user.id
        request.session.set_expiry(86400)#设置过期时间

    获取Sessions值
        get(key,default=None)根据键获取会话的值
        username = request.session.get("user_id")
        #或 session_name =request.session["session_name"]
        
    删除Sessions值
        #获取当前请求的session的key
        session_key = request.session.session_key
        del request.session[session_key]
        # request.session.delete(session_key)
        flush()删除当前的会话数据并删除会话的cookie
    
    clear()清除所有会话

    数据存储到数据库中会进行编码,使用的是Base64
每个HttpRequest对象都有一个session属性,也是一个类字典对象.

```



### CSRF

CSRF全拼为Cross Site Request Forgery,跨站请求伪造。
CSRF指攻击者盗用了你的身份,以你的名义发送恶意请求
	包括:以你名义发送邮件,发消息,盗取你的账号,甚至于购买商品,虚拟货币转账…
造成的问题:个人隐私泄露以及财产安全。

<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202511092314547.png" alt="image-20251109231404351" style="zoom: 50%;" />

#### 防止CSRF

Django下的CSRF预防机制
	django第一次响应来自某个客户端的请求时,会在服务器端随机生成一个token,把这个token放在cookie
	里。然后每次POST请求都会带上这个token,这样就能避免被CSRF攻击。

在Post请求时,表单中添加{% csrf_token%}

```
<form action="" method="post">
    {% csrf_token %}
    ......
</form>
```





## 09 Django静态文件&媒体文件&文件上传

### 一、静态文件和媒体文件

```
媒体文件:用户上传的文件,叫做media
静态文件:存放在服务器的css,js,image等 叫做static
```



#### 1.在django中使用静态文件



```
1)首先确保django.contrib.staticfiles在 INSTALLED_APPS中
2)在settings中定义 STATIC_URL
    STATIC_URL = '/static/'
3)在你app的static目录中存放静态文件,比如:
    App/static/example.jpg.
4)如果有别的静态资源文件,不在app下的static目录下,可以通过 STATICFILES_DIRS来指定额外的静态文件搜索目录。
    STATICFILES_DIRS = [
    os:path.join(BASE_DIR, "static"),
	...
	]
5)在模板中使用load标签去加载静态文件
    {% load static %}
    <img src="{% static "App/example.jpg" %}" />
```

#### 2.在django中使用媒体文件

```
在settings中配置 MEDIA_ROOT
    MEDIA_ROOT = os.path.join(BASE_DIR, "media")
```



### 二、文件上传

```
文件上传要求form表单存在enctype="multipart/form-data"属性,并且提交方法是post。
    <form enctype="multipart/form-data" action="/uploadFile/" method="post">
        <input type="file" name="myfile" />
        <br/>
        <input type="submit" value="upload"/>
    </form>

最简单的文件上传:
    def file_upload(request):
        if request.method == 'POST':
            #获取上传的文件,如果没有文件,则默认为None
            myFile = request.FILES.get('myfile', None)
            if not myFile:
            return HttpResponse("no files for upload")

            file_path = os.path.join(settings.MEDIA_ROOT, '1.jpg')
            with open(file_path, 'ab') as fp:
                for part in myFile.chunks():
                    fp.write(part)
            return HttpResponse(“上传成功!”)

        else:
            return render(request, 'index.html')
```

# 前后端分离

#### 1、新建目录utils,文件requ.txt

```
asgiref==3.7.2
certifi==2024.2.2
cffi==1.17.1
charset-normalizer==3.3.2
coreapi==2.3.3
coreschema==0.0.4
cryptography==42.0.2
Django==4.2.10  # 升级到最新 LTS
django-cors-headers==4.1.0
django-filter==23.5
djangorestframework==3.14.0
djangorestframework-simplejwt==5.3.0  # 替代 djangorestframework-jwt
drf-yasg==1.21.7
idna==3.6
inflection==0.5.1
itypes==1.2.0
Jinja2==3.1.3
MarkupSafe==2.1.5
openapi-codec==1.3.2
packaging==24.0
pycparser==2.21
PyJWT==2.8.0  # 升级到最新版
PyMySQL==1.1.0
pytz==2023.4
PyYAML==6.0.1
requests==2.31.0
simplejson==3.19.2
sqlparse==0.4.4
typing_extensions==4.9.0  # 升级到最新兼容版本
uritemplate==4.1.1
urllib3==2.0.7  # 升级到最新版
```

**指令**

```
 pip install -r .\utils\requ.txt 
```

#### 2、修改数据库

**MySQL中**

```
create database tushu default charset utf8;
```

**settings**

```

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.mysql",
        "HOST": "127.0.0.1",
        "PORT": 3306,
        "USER": "root",
        "PASSWORD": "123456",
        "NAME": "tushu",
    }
}
```

**init**

```
import pymysql
pymysql.install_as_MySQLdb()
```

#### 3、设置settings

**添加跨域和djangorestframwork（新增后面两条）**

```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'ts.apps.TsConfig',
    'corsheaders',
    'rest_framework',
]

```

**添加跨域中间件和注释csrf**

```
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware', 
    'django.contrib.sessions.middleware.SessionMiddleware', 
    'corsheaders.middleware.CorsMiddleware', 
    'django.middleware.common.CommonMiddleware',
    # 'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]
```

**时间中国**

```
LANGUAGE_CODE = 'zh-Hans'

TIME_ZONE = 'Asia/Shanghai'
```

**添加跨域请求头和请求地址相关**

```
# CORS组的配置信息
# CORS_ORIGIN_WHITELIST = (
#'www.hippo.cn:8080',#如果这样写不行的话,就加上协议(http://www.hippo.cn:8080,因为不同的corsheaders版本可能有不同的要求)
#'http://127.0.0.1:8080',
#)
CORS_ORIGIN_ALLOW_ALL = True

# 是否允许ajax跨域请求时携带cookie,False表示不用,我们后面也用不到cookie,所以关掉它就可以了,以防有人通过cookie来搞我们的网站
CORS_ALLOW_CREDENTIALS = False
# 请求方法
CORS_ALLOW_METHODS = (
    'DELETE',
    'GET',
    'OPTIONS',
    'PATCH',
    'POST',
    'PUT',
    'VIEW',
)
# 允许的请求头,不能用,要写具体的请求头,不然Vue会跨域失败,在这里坑了我好久好久MD
CORS_ALLOW_HEADERS = (
'*'
)
```

**添加djangorestframework全局处理类**

```
REST_FRAMEWORK = {
# 异常处理
# 'EXCEPTION_HANDLER': 'hippo_api. utils.exceptions.custom_exception_handler',

# jwt
'DEFAULT_AUTHENTICATION_CLASSES': (
    # 'rest_framework_jwt.authentication. JSONWebTokenAuthentication',
    'rest_framework. authentication. SessionAuthentication',
    'rest_framework. authentication. BasicAuthentication',
    # 'dj_vue_jc.TokenAuthtication. TokenAuthtication',
	),
}
```

**添加媒体上传文件配置**

```
# 指定文件获取的ur1路径
MEDIA_URL = "/upimg/"

# 文件上传的保存路径
MEDIA_ROOT = BASE_DIR / 'upimg'
```

#### 4、总文件下面新建upimg









# DRF

<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202511122022644.png" alt="image-20251112202252467" style="zoom: 50%;" />



序列化：Course. objects.all() # queryset， instance → json/xml/yaml

反序列化





Django自带序列器

![屏幕截图 2025-11-14 091547](C:/Users/k/Pictures/Screenshots/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202025-11-14%20091547.png)







<img src="https://cdn.jsdelivr.net/gh/kkk803/Picture-bed1@main/img/202511141503675.png" alt="image-20251114150354474" style="zoom: 50%;" />

```
import json

from django.http import JsonResponse, HttpResponse
from django.shortcuts import render
from django.template.defaulttags import csrf_token
from django.views import View
from django.views.decorators.csrf import csrf_exempt
from django.utils.decorators import method_decorator

course_dict = {
    'name':'课程名称',
    'introduction':'课程介绍',
    'price': 0.11

}
#Django FBV  编写API接口
@csrf_exempt
def course_list(request):
    if request.method == 'GET':
        # return HttpResponse(json.dumps(course_dict), content_type='application/json')
        return JsonResponse(course_dict)

    if request.method == 'POST':
        course = json.loads(request.body.decode('utf-8'))
        # return JsonResponse(course, safe=False)
        return HttpResponse(json.dumps(course), content_type='application/json')




# Django CBV 编写API接口
@method_decorator(csrf_exempt, name='dispatch')
class CourseList(View):

    def get(self, request):
        return JsonResponse(course_dict)

    def post(self, request):
        course = json. loads(request.body.decode('utf-8'))
        return HttpResponse(json.dumps(course), content_type='application/json')

# 分页、排序、认证、权限、限流等等
```

