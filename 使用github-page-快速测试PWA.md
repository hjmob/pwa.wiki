PWA 运行要求https环境，github page自带https，对于测试PWA十分方便，避免自己去搭服务器环境和https环境。下面看我们如何用github page 测试offline插件生成的PWA项目。另外，注意一下这种方式这适用于测试哪种能完成生成静态文件访问的项目

一、创建github page 

1、创建新仓库，仓库名为：username.github.io

2、通过https://username.github.io/ 可以访问到index.html

3、将项目克隆到本地

**注： username 是你的用户名或者组织名**


二、编译项目

这里我们使用 offline 官网提供了一个简单的[demo](https://github.com/NekR/offline-plugin-pwa),方便我们进行快速说明 。

按[offline 插件官网](https://github.com/NekR/offline-plugin) 说明进行clone、install、build，生成dist 目录

三、上传

将步骤二生成的的dist中的文件，拷贝到我们的username.github.io ，注意，拷贝的是我们的dist目录里的文件，不包括dist目录，拷贝完后将push到我们的github ，就可以通过https://username.github.io进行访问测试PWA了。

看个[示例](https://hjmobteam.github.io/)



 