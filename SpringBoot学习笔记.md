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