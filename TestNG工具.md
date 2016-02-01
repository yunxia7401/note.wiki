1. TestNG介绍：TestNG是一个Java的开源自动化测试框架，注：每個安裝在eclipse裡面的軟件都需要首先安裝JDK.
2. eclipse中testng的配置和使用：TestNG不是一個軟件，不需要直接安裝，只需要在Eclipse->help->install New Software這個路徑下面，點擊Add,加入一個TestNG的網址，就會自動安裝TestNG，網址如下：http://beust.com/eclipse
3. TestNG測試基本包括幾個步驟:a.测试和编写业务逻辑，在代碼中插入TestNG的註解
                             b.添加一個testng.xml或者build.xml中在測試信息
                             c.運行TestNG.
4. TestNG特点：a.注解 b.TestNG使用Java和面向对象的功能 c.支持综合类测试 d.独立的编译时间测试代码运行时配置/数据信息 
               e.灵活的运行时配置 f.主要介绍“测试组”  g.支持依赖测试方法，并行测试，负载测试，局部故障 h.灵活的插件AI
               i.支持多线程测试。
5. TestNG几种不同的方法可以被调用：a.testng.xml文件 b.ant c.命令行
6. TestNG文件需要把下载好的jar文件放到相应的目录下，并去设置环境变量(control panel->system and security->advance->system variables)。variable name:[TestNG_Home]/variable value: [c:\TestNG(相应的目录)]
7. 怎么创建testng.xml配置文件:项目右键---TestNG -----> Convert to TestNG
8. 怎么测试TestNG：有2种方法：a.右键->Run As ->TestNG Test b.通过testng.xml文件来执行，把要执行的case，放入testngxml文件中，右键点击testng.xml->Run As