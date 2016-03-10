Hpyer_V:
1.虚拟机添加其功能和构建步骤：http://jingyan.baidu.com/article/6b1823095f5ecbba58e159fb.html，在windows server 2008 r2中使用，添加一个role，然后有一个服务器角色是hyper-V,点击next进行安装。安装其功能之后，开始构建步骤，创建new一个虚拟机,然后开始connnect一下。<br>
2.在虚拟机中遇到的问题就是网卡连接不上和显示红叉：http://www.cnbeta.com/articles/219057.htm 实行共享式连接，与本地网络连接进行共享。最重要的关键点是选择action->Virtual network manager进行操作，添加internal建立新的虚拟交换机，在网络中心可以看到一个新的网络连接，其次是设置本地连接的属性，share项里面勾选可以共享，同时选虚拟交换机的连接。显示红叉：因为没有转换网络连接<br>
3.Citrix即美国思杰公司，是一家致力于云计算虚拟化、虚拟桌面和远程接入技术领域的高科技企业。在虚拟世界中，VM是老大，citrix是老二。<br>
4.Hyper_V与本地系统进行文件共享：http://jingyan.baidu.com/article/ad310e80d7bde01849f49e83.html 主要是通过先建立共享文件夹，然后在虚拟机中通过对文件的映射来实现虚拟机与本地系统进行文件共享的目的。文件映射：电脑->右键，点映射。

VMware:
1.