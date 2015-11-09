## Docker Machine ECS Driver的初步介绍

![docker](http://docs.docker.com/dist/assets/images/logo.png)

Docker Machine是Docker官方编排（Orchestration）项目之一，负责在多种平台上快速安装Docker环境。
由于Docker Machine与不同平台通信时需要使用不同的通信方式，因此需要不同的Docker Machine Driver支持与平台的通信。

目前Docker Machine Driver已包含Amazon EC2, Microsoft Azure等国外的公有云和Virtualbox，VMWare vSphere等私有云，但尚未支持[阿里云](http://www.aliyun.com)ECS。
denverdino因此提交了Docker Machine ECS Driver的[Pull Request](https://github.com/docker/machine/pull/1925)。
不过由于Docker官方对于Docker Machine Driver的设计调整可能不会合并此PR，官方计划将Driver从Docker Machine core中分离出去，以第三方插件的形式独立安装即可。
最新的插件设计需要等待 [#1902](https://github.com/docker/machine/pull/1902)合并后正式生效。
在这之前，本文只介绍现有的Docker Machine ECS Driver使用方式。



