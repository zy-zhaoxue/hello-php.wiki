# 准备：
前提需要本地安装python环境
python下载地址：https://www.python.org/downloads/
 
git review :
简介：https://git.openstack.org/cgit/openstack-infra/git-review
代码仓库：https://github.com/openstack-infra/git-review
 
# 安装步骤：
# 环境：win7
1、 下载python-3.4.0.amd64.msi 对应二进制版安装包
2、点击进行安装
3、成功安转后将C:\Python34\Scripts；C:\Python34加入到环境变量PATH中 （便于在命令行中使用）
4、拉取git-review 代码厂库 git clone  https://github.com/openstack-infra/git-review.git
5、切换到tag 1.21的版本
6、执行python setup.py install
7、安装成功后会在C:\Python34\Scripts 目录下生成git-review文件
 
# 问题：
1、网上一些资料介绍使用pip包管理工具安装 命令：pip install git-review 安转过程慢，安转成功后使用命令 git review 报python语法错误 怀疑版本问题导致
2、使用脚本安装 需要确定版本是否匹配

# 参考：
1、https://www.mediawiki.org/wiki/Gerrit/git-review#Windows
2、https://wikimania2012.wikimedia.org/wiki/Hackathon/Laptop_setup/Windows_git-review
3、http://www.ooso.net/archives/539

