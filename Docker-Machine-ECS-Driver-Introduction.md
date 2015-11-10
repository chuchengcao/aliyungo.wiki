## Docker Machine ECS Driver的初步介绍

![docker](http://docs.docker.com/dist/assets/images/logo.png)

Docker Machine是Docker官方编排（Orchestration）项目之一，负责在多种平台上快速安装Docker环境。
由于Docker Machine与不同平台通信时需要使用不同的通信方式，因此需要不同的Docker Machine Driver支持与平台的通信。
Docker Machine ECS Driver就是支持[阿里云](http://www.aliyun.com)ECS平台的驱动。

目前官方Docker Machine内的Driver已包含Amazon EC2, Microsoft Azure等国外的公有云和Virtualbox，VMWare vSphere等私有云，
但尚未支持[阿里云](http://www.aliyun.com)ECS。
denverdino因此提交了Docker Machine ECS Driver的[Pull Request](https://github.com/docker/machine/pull/1925)。
不过由于Docker官方对于Docker Machine Driver的设计调整，目前还未合并此PR。官方计划将Driver从Docker Machine core中分离出去，以第三方插件的形式独立安装。
Docker官方最新的插件设计需要等待 [#1902](https://github.com/docker/machine/pull/1902)合并后生效。
本文将主要介绍现有的Docker Machine ECS Driver使用方式和Docker Machine ECS Driver相关的一些知识。

Docker Machine Driver的基本概念
----
Docker Machine相关概念与命令可以参考[Docker Machine介绍](http://dockone.io/article/27)这篇文章，
Docker Machine与Driver的关系如下图所示：

![docker driver struct](https://raw.githubusercontent.com/wiki/chuchengcao/aliyungo/driver_struct.png)

从图中可以了解到，有了Docker Machine Driver的支持，通过Docker Machine命令行即可快速在这些平台上创建机器并安装Docker环境，
并可以方便的扩展支持更多的平台。
一个最简单的例子就是在VirtualBox里创建一台虚拟机并安装好Docker环境，使用如下命令即可：
(需要先安装[docker-toolbox](https://www.docker.com/docker-toolbox)以得到docker命令行功能)：

```docker-machine create -d virtualbox dev```

Driver的设计可参考[DRIVER_SPEC.md](https://github.com/docker/machine/blob/master/docs/DRIVER_SPEC.md)。

安装Docker Machine ECS Driver以及相关依赖
----
1. 安装Docker Machine

    首先需要安装[docker-toolbox](https://www.docker.com/docker-toolbox), 这是docker的工具包，包含了Docker Machine在内的一系列工具。
如果要单独安装Docker Machine可以参考官方的单独安装文档 [Install Docker Machine](http://docs.docker.com/machine/install-machine/)，一般建议完整安装docker-toolbox比较方便。

2. 获取ECS Driver

    你有两种方式来获取ECS Driver：

    （1）如果你熟悉Go语言开发：可以从Github直接获取源代码并编译包含ECS driver的Docker Machine。 地址：https://github.com/denverdino/machine

    （2）如果你只需要binary：直接从持续集成环境中下载阿里云ECS Driver编译结果，这些版本是基于最新的0.5开发版的基础上自动编译完成的：

    * Windows 64bit: [https://drone.io/github.com/denverdino/machine/files/driver/docker-machine-driver-aliyunecs_windows-amd64.tgz](https://drone.io/github.com/denverdino/machine/files/driver/docker-machine-driver-aliyunecs_windows-amd64.tgz)
    * Linux 64bit: [https://drone.io/github.com/denverdino/machine/files/driver/docker-machine-driver-aliyunecs_linux-amd64.tgz](https://drone.io/github.com/denverdino/machine/files/driver/docker-machine-driver-aliyunecs_linux-amd64.tgz)
    * Mac OSX 64bit: [https://drone.io/github.com/denverdino/machine/files/driver/docker-machine-driver-aliyunecs_darwin-amd64.tgz](https://drone.io/github.com/denverdino/machine/files/driver/docker-machine-driver-aliyunecs_darwin-amd64.tgz)

3. 安装ECS Driver

    目前Docker的最新插件设计还未正式生效，所以暂且仍然按现有的方法介绍安装ECS Driver。
    Docker Machine要求Driver的binary在系统路径（$PATH包含的路径）下即可，这样Docker Machine可以直接访问到。
    所以安装命令其实就是将driver的binary拷贝到了/usr/local/bin目录下，Mac OSX下的命令如下所示：
    
    ```
    mkdir docker-machine
    # Download and unzip Aliyun ECS driver
    curl -L https://drone.io/github.com/denverdino/machine/files/driver/docker-machine-driver-aliyunecs_darwin-amd64.tgz >driver-aliyunecs.tgz && tar xzvf driver-aliyunecs.tgz && rm driver-aliyunecs.tgz
    mv docker-machine/* /usr/local/bin
    ```
    
使用Docker Machine ECS Driver
----
1. 配置环境变量

    通过配置环境变量，可以简化Docker Machine命令里每次都要用到的参数，环境变量参考配置如下：
    
    ```
    export DEBUG=true 
    export ECS_ACCESS_KEY_ID=<your_access_key_id> 
    export ECS_ACCESS_KEY_SECRET=<your_access_key_secret> 
    export ECS_REGION=cn-qingdao 
    export ECS_SSH_PASSWORD=just4test 
    export MACHINE_DOCKER_INSTALL_URL=http://docker-mirror.oss-cn-hangzhou.aliyuncs.com/
    # Optional for testing with VPC
    export ECS_VPC_ID=<your_vpc_id>
    export ECS_VSWITCH_ID=<your_vswitchid>
    ```
    
    注1：由于我朝网络访问docker官方资源会有一些问题，MACHINE_DOCKER_INSTALL_URL这个环境变量请一定配置到如上所示的阿里云镜像站点，
    否则可能在创建机器时出现Error Creating machine: Error running provisioning: error installing docker之类的错误。
    注2：如果没有VPC相关配置，请不要配置ECS_VPC_ID和ECS_VSWITCH_ID这两个环境变量。
    
2. 使用ECS Driver来创建与销毁ECS机器（包含在ECS机器上安装docker）
    
    由于已经配置过环境变量，大部分参数使用环境变量默认就可以了，创建一台带有docker环境的ecs虚拟机的命令如下：
    
    ```docker-machine create -d aliyunecs dev1```
    
    示例屏幕输出结果如下：
    
    ```
    $ docker-machine create -d aliyunecs dev1
    Running pre-create checks...
    Creating machine...
    Waiting for machine to be running, this may take a few minutes...
    Machine is running, waiting for SSH to be available...
    Detecting operating system of created instance...
    Provisioning created instance...
    Copying certs to the local machine directory...
    Copying certs to the remote machine...
    Setting Docker configuration on the remote daemon...
    To see how to connect Docker to this machine, run: docker-machine env dev1
    ```
    
    可以使用docker-machine ls命令查看创建的包含docker环境机器的情况：
    
    ```
    $ docker-machine ls
    NAME      ACTIVE   DRIVER       STATE     URL                         SWARM
    dev1      -        aliyunecs    Running   tcp://1.2.7.2:9376    
    ```
    
    使用docker-machine kill命令停止此机器，并查看机器状态
    ```
    $ docker-machine kill dev1
    $ docker-machine ls
    NAME   ACTIVE   DRIVER      STATE     URL                        SWARM
    dev1   -        aliyunecs   Stopped   tcp://1.2.7.2:9376
    ```  
    
    使用docker-machine rm命令删除此机器（也可以不经过kill直接rm），并查看机器信息
    
    ```
    $ docker-machine rm dev1
    Successfully removed dev1
    $ docker-machine ls
    NAME   ACTIVE   DRIVER   STATE   URL   SWARM
    ```
    更多docker-machine命令可以参考官方[machine subcommands reference](http://docs.docker.com/machine/reference/)
    
    
3. ECS Driver支持的命令参数
    
    可以使用如下命令来显示所有可能的配置参数
    
    ```docker-machine create -d aliyunecs```
    
    ECS Driver支持的命令参数部分如下所示（参考[drivers/aliyun.md](https://github.com/denverdino/machine/blob/master/docs/drivers/aliyun.md)）：
    
    Options:
    
     - `--aliyunecs-access-key-id`: **required** Your access key ID for the Aliyun ECS API.（阿里云AccessKeyId，默认使用环境变量里的ECS_ACCESS_KEY_ID）
     - `--aliyunecs-access-key-secret`: **required** Your secret access key for the Aliyun ECS API.（阿里云AccessKeySecret，默认使用环境变量里的ECS_ACCESS_KEY_SECRET）
     - `--aliyunecs-disk-size`: The data disk size for /var/lib/docker (in GB)
     - `--aliyunecs-disk-category`: The category of data disk, the valid values could be "cloud" (default), "cloud_efficiency" or "cloud_ssd". 
     - `--aliyunecs-image-id`: The image ID of the instance to use Default is the latest Ubuntu 14.04 provided by system
     - `--aliyunecs-instance-type`: The instance type to run.  Default: `ecs.t1.small`
     - `--aliyunecs-internet-max-bandwidth`: Maxium bandwidth for Internet access (in Mbps), default 1
     - `--aliyunecs-private-address-only`: Use the private IP address only
     - `--aliyunecs-region`: The region to use when launching the instance. Default: `cn-hangzhou`
     - `--aliyunecs-route-cidr`: The CIDR to use configure the route entry for the instance in VPC. Sample: 192.168.200.0/24
     - `--aliyunecs-security-group`: Aliyun security group name. Default: `docker-machine`
     - `--aliyunecs-ssh-password`: SSH password for created virtual machine. Default is random generated.
     - `--aliyunecs-tag`: Tag for the instance.
     - `--aliyunecs-vpc-id`: Your VPC ID to launch the instance in. (required for VPC network only)
     - `--aliyunecs-vswitch-id`: Your VSwitch ID to launch the instance with. (required for VPC network only)
     - `--aliyunecs-zone`: The availabilty zone to launch the instance
    
    以上配置参数需要对阿里云的ECS产品API有一定的了解，可以查看[ECS产品API文档](https://docs.aliyun.com/#/pub/ecs/open-api/summary)。
    有兴趣的话还可以扩展阅读一下 [AliyunCLI](http://develop.aliyun.com/command/cli)，使用此CLI可以方便的用命令行与ECS直接交互。
    
总结
----

本文简单介绍了Docker Machine ECS Driver的使用方法和相关知识，希望能帮助大家了解Docker Machine，了解ECS。
如果你有任何建议或意见，或是在使用过程中发现了什么问题欢迎发信给作者（weiyuan.yl@alibaba-inc.com），或者在Github上与作者沟通。

谢谢！