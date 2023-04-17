# 简介
Apache Dubbo 是一款易用、高性能的 WEB 和 RPC 框架，所谓RPC就是远程调用的意思，网络传输效率比直接http要快些  

# SpringBoot整合Dubbo  

![image](https://user-images.githubusercontent.com/81501225/232372587-2e8fab94-c1a1-4e5b-93fd-a6ff3d9c296f.png)


## 开启注册中心，一般用Zookeeper  

对于一个微服务化的应用来说，注册中心是不可或缺的一个组件。只有通过注册中心，消费端才可以成功发现服务端的地址信息，进而进行调用。这里从官网上下载Zookeeper后，直接双击启动脚本即可开启Zookeeper。

## 开启Dubbo
这里从官网上下载Dubbo后，直接双击启动脚本即可开启Dubbo。Zookeeper的端口和Dubbo的端口注意不要重复


## 编写API模块  
类似于Spring中为每个服务都编写一个服务接口。只不过在Spring中，接口和实现都在同一个模块，在这里则分开。也可以理解为，这个api是沟通消费者和提供者的桥梁
![image](https://user-images.githubusercontent.com/81501225/232371422-3eacddc8-5a27-4018-b6b5-ce57e966cdc5.png)


## 服务提供者实现服务接口
服务提供者模块中，加入API模块的依赖，然后实现接口，最后用@DubboService，来告诉Dubbo这个服务类要注册到Zookeeper
![image](https://user-images.githubusercontent.com/81501225/232371462-48f490a7-ba64-4861-8d7f-630993011054.png)

## 服务消费者引用接口
也是类似于Spring，在消费者中加入了API模块的依赖后，类似于@AutoWire,在这里使用@DubboReference的方式，自动装配一个服务类对象，然后直接使用这个对象的方法即可。
![image](https://user-images.githubusercontent.com/81501225/232371605-d2dae367-7158-4bfd-bde2-e0d0ca10d119.png)

# Dubbo的作用
Dubbo可以分布式，也就是可以有多个服务提供者，那服务消费者在调用服务的时候就可以做到负载均衡。此外还可以异步调用，即消费者在调用远程方法时不会阻塞，这对于需要长时间等待的服务方法，在性能上的提升是巨大的。

