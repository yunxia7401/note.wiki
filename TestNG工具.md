1. TestNG介绍：TestNG是一个Java的开源自动化测试框架，特别针对于集成类的测试。注：每個安裝在eclipse裡面的軟件都需要首先安裝JDK.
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
9. TestNG的套件測試：是一个集合，通过灵活配置xml文件去运行测试，由suite标签定义，可以测试一组或多个测试。关键词Suite,是根标签。由多个test区段组成。<br>
` example :<suite> <test> <groups><define><include><exclude></define><run>define里面的include或exclude</run></groups> <classes><class name="abc"></classes></test> <test>...</test> </suite>`
10. TestNG测试的原理：通过设置配置文件testng.xml，调用类库class中的测试类，且测试类调用类的方式来进行testng测试。suite代表一个XML文件，可以包含一个或多个测试，由suite定义，test标签代表一个测试，可以包含一个或多个TestNG的类，class的标签代表一个TestNG的类是一个java类，包含TestNG的注解，可以包含一个或多个测试方法。
11. TestNG忽略测试、异常测试、依赖测试：通通需要在测试类中填写 @test(enable=false)、@Test(expectedExceptions)、@Test(dependonMethods) /@Test(dependonGroups)
12. TestNG组测试： a.在testng.xml文件中填写<groups></groups>和<classes></classes> 标签是一个等级的。<groups>标签里面可以包含exclude（排斥组）和include（组中组）。b.在测试用例类中填写@Test(groups={"s","n"}) 表示testng组测试，涉及到2个部分。
13. TestNG参数化测试：有2种方式：a.使用testng.xml来传递参数b：在xml文件中<Test><Parameter name="a" value="b"/><classes><class name ="c"></classes></test> 调用c.java类，把参数b传递出去，其次在测试类中@Test @Parameter(name="a") 与xml文件中的name进行匹配； b.数据提供程序：直接在测试类中加入 @DataProvider(name="a") @Test(DataProvider="a")