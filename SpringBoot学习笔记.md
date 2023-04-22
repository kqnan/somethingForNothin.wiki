# 通用项目结构
目前我看过2个spring项目的源码，总结出一个spring项目的大致结构如下：
* Controller负责接受HTTP请求以及解析参数。一般用到的注解是@RestController @RestMapping @GetMapping @PostMapping等
* Service为Controller提供服务，是具体的业务逻辑的实现。通俗的讲就是Controller需要调用Service提供的一些方法来回应HTTP请求
* 而数据层则为Service提供数据库的增删改查的支持。一般数据层用mybatisplus实现，这部分一般分为entity实体类，所谓实体类就是把一张表的所有字段封装成一个类；还有mapper类,在此可以自定义sql语句，也可以用框架默认的；还有mapper配置文件，一般是xml格式，用于把实体类的成员和表中字段做映射。
* 配置类，凡是带@Configuration注解的类都是配置类。spring会在运行时，利用外部的配置文件中的信息为这些类装配。
![每个模块的结构](https://user-images.githubusercontent.com/81501225/229102337-b40805a0-1004-4217-86a6-0f0e011242f1.jpg) 

# 代码生成器
按我目前的理解，本质上后端就是对数据库的增删改查，每个spring项目基本都遵循一个大致的格式，那么就要重复写大量类似的代码。因此mybatisplus就给出了一个代码生成器，根据数据库表，一键生成Controller ,Service , Mapper等模块。  


本项目的CodeGenerator类就是做这样一个工作。目前需要关注的点：
* 连接到的数据库
* 输出路径和各个模块的名字以及包名
* 需要生成代码的表


![image](https://user-images.githubusercontent.com/81501225/229106010-98606ab2-2a06-4c26-babe-2a667584e1f9.png)

# Spring Securtiy安全
不是前端发起的所有请求后端都无脑进行响应的，后端需要对请求发起者做一个身份鉴定，看他是普通用户还是管理员，某些请求普通用户是没有权限使用的。Spring Securtiy就承担了身份鉴定，权限鉴定的工作。
## 过滤器链
当引入了Spring Securtiy后，对于每一个Http请求，都进入一个过滤器链，只有请求符合了所有过滤器链的鉴定，才能真正的进行处理。 框架默认的过滤器链中一共有十多个过滤器，但目前只需要关注图中的三个：
* 登录过滤器，判断请求者是否已经登录了。如果请求者没登录，则抛出AuthenticationExcetion
* ExceptionTranslationFilter，当过滤器链中任何一个过滤器抛出了AccessDeniedException和AuthenticationExcetion时，就会调用这个过滤器进行处理
* FilterSecurityInterceptor，判断请求者是否有使用这个请求的权限，若没有，则抛出AccessDeniedException
![spring securtiy](https://user-images.githubusercontent.com/81501225/229107475-04e794df-db70-429e-9911-ab953e4565fc.jpg)
## 登录和JWT（Json Web Token）过滤器
**Json Web Token：在登录后给前端返回一个token，那么前端之后的请求只需要带上token就能越过登陆过滤器**  
很多时候我们需要自定义过滤器，因为不可能每次请求之前都登录一次，登录一次，那么在退出登录之前都应该不需要再登录就能使用各种请求。因此，很多时候在登录过滤器前插入一个JWT过滤器。
![denglujiaoyan](https://user-images.githubusercontent.com/81501225/229109928-bc7cd505-fb93-4963-92cb-3e6fb934c930.jpg)

具体实现方式：  
JwtAuthenticationFilter
![image](https://user-images.githubusercontent.com/81501225/229111631-00cff73b-478b-4541-a3d5-2864e7a2c2ae.png)
SecurityConfig  
![image](https://user-images.githubusercontent.com/81501225/229111734-9d457f76-4d00-4f12-ae2c-ec0daabd462a.png)

## 验证码的实现
本项目还实现了登录前验证码的功能，用到的依赖是**com.google.code.kaptcha** ，用来生成验证码。具体流程如下：
AuthController请求生成一个验证码
![AuthController验证码功能实现流程](https://user-images.githubusercontent.com/81501225/229112498-9971fdeb-4133-474d-aec9-4d234a32da4a.jpg)
CaptchaFilter过滤器，只针对/login请求
![image](https://user-images.githubusercontent.com/81501225/229113332-4dd39499-4ac1-4f2e-bafa-2da4c43ddb4e.png)

# Mybatis
## entity实体类
mybatis把数据表中的字段封装成实体类。实体类创建方法：
* @TableName，用于修饰实体类![image](https://user-images.githubusercontent.com/81501225/229119263-8f6d8f86-0733-4c62-b7cc-37441e022886.png)
* 实现Serializable
* @TableId 修饰主键字段![image](https://user-images.githubusercontent.com/81501225/229119051-1ff84fc5-1c27-4c51-839e-8dd5d4db9bfe.png)
* @TableField 修饰一般字段![image](https://user-images.githubusercontent.com/81501225/229119359-bd29097d-c42c-4ec2-a728-ce94321db201.png)
## mapper类
* @Mapper注解，并继承BaseMapper ![image](https://user-images.githubusercontent.com/81501225/229123539-5e912f95-91a6-4b66-b709-756152ed18cd.png)
* 运行时Mybatis会自动装配Mapper，在Service中直接调用即可
* 可以定义方法，并绑定方法对应的sql语句![image](https://user-images.githubusercontent.com/81501225/229123831-f07542cd-139f-4db2-99b8-3449ec7571e2.png)
## xml文件
* 用于配置实体类的字段到数据表字段的映射![image](https://user-images.githubusercontent.com/81501225/229128248-92708daa-3d60-49e4-ab44-cb0028b2562e.png)

# 拦截器与限流
在Spring框架中，HandlerInterceptor是一种拦截器（interceptor）类型，用于拦截请求并进行预处理或后处理。通过实现HandlerInterceptor接口来定义一个拦截器。HandlerInterceptor接口中有三个方法，分别是preHandle、postHandle和afterCompletion，分别用于请求处理前、请求处理后和请求完成后的处理。其中，preHandle方法在请求到达Controller之前被调用，postHandle方法在Controller处理完毕后调用，而afterCompletion方法则是在视图渲染完毕之后被调用。

## 在本项目自定义限流拦截器
### 1.定义RateLimit限流注解
![image](https://user-images.githubusercontent.com/81501225/230598261-31268aa5-01cb-45c8-b5d5-ec396eafe875.png)
定义后，可以在控制器中使用这个注解，表明这个方法受到限流
### 2.实现HandlerInterceptor接口中的preHandle方法
![image](https://user-images.githubusercontent.com/81501225/230597719-88e2ba4a-0c74-47cf-bcec-bfdeaca6bb6f.png)
### 3.解析RateLimit中的参数
![image](https://user-images.githubusercontent.com/81501225/230598637-a7077c5a-1aef-429d-a36c-690c8614795f.png)
### 4.调用Lua脚本，查询redis，并根据结果判定是否超过限流次数
![image](https://user-images.githubusercontent.com/81501225/230598787-09d69972-eb63-4807-84ee-73d0d7f3ad80.png)
* Redis内建了lua解释器，java中使用RedisTemplate类方法执行lua。
* 本项目lua脚本，创建一个令牌桶，接口调用一次，令牌减少一个，用完时更新桶。若更新间隔小于某个值，则返回-1.否则返回1
### 5.最后安装拦截器  
在WebConfig配置类中，实现addInterceptors方法，在方法中，注册拦截器  

![image](https://user-images.githubusercontent.com/81501225/230707634-22925ba6-fca5-41be-930c-5ae8affae022.png)





# 排行榜
![image](https://user-images.githubusercontent.com/81501225/230707241-a0490147-b3ee-4295-9cb4-03d0e6f66de2.png)   

Controller     

![image](https://user-images.githubusercontent.com/81501225/230707378-52e4baaf-bbab-414c-bf78-d3bacdf89858.png)   

Service 

![image](https://user-images.githubusercontent.com/81501225/230707402-08a40b18-fa2d-44d0-96a6-4ee87037f86d.png)   

* @Transactional 它能保证方法内多个数据库操作要么同时成功、要么同时失败

调用的mybatis框架下的方法，此方法绑定的SQL语句实现了真正的排行功能：  
![image](https://user-images.githubusercontent.com/81501225/230707460-54f06f1e-a737-4aac-8438-0c53394888bc.png)

# 异步
Spring的每一个controller都是串行的，这意味着，当很多个相同路由的请求进来时，controller是一个个按先后顺序处理的，那么如果其中一个阻塞了，后面的也会跟着阻塞。那么对于一些IO操作比较多的业务，响应速度就会慢很多，因此需要用异步。    
异步调用的流程图如下：
![image](https://user-images.githubusercontent.com/81501225/233764950-ac28d3ac-0aaf-475b-a0c7-c1925d6d6a43.png)    
具体实现方式：   
首先开启异步：在启动类加上@EnableAsync注解   

第一种：在控制器返回DeferredResult<T> 对象（意思为延迟结果）  

![image](https://user-images.githubusercontent.com/81501225/233765384-0d908cbc-fbec-4353-be5b-7b72aa29813b.png)  
原理：控制器立刻把DefferredResult返回。然后Spring把这个对象放到一个列表，轮询这个列表。当列表中有超时的，或者完成了的，那就新建一个线程，去处理。  

第二种：在控制器返回WebAsyncTask<T>对象   
![image](https://user-images.githubusercontent.com/81501225/233765522-2255230e-8d5d-424d-bd0c-836cc614b30c.png)   
与第一种的区别，这种要求你把具体的任务先写好，然后提交给Spring框架，由框架创建线程并负责执行。重点是，每有一个请求，就会创建一个线程去跑，这样其实很不好，因为有时候可以多个任务跑在同一个线程，甚至用协程的方式跑任务。那么用DefferredResult就很灵活了。   




