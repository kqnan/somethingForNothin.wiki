按我目前的理解，本质上后端就是对数据库的增删改查，每个spring项目基本都遵循一个大致的格式，那么就要重复写大量类似的代码。因此mybatisplus就给出了一个代码生成器，根据数据库表，一键生成Controller ,Service , Mapper等模块。  


本项目的CodeGenerator类就是做这样一个工作。目前需要关注的点：
* 连接到的数据库
* 输出路径和各个模块的名字以及包名
* 需要生成代码的表


![image](https://user-images.githubusercontent.com/81501225/229106010-98606ab2-2a06-4c26-babe-2a667584e1f9.png)
