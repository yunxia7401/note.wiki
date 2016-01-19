1. Junit是一款开源测试框架，用于编写和可重复的自动化测试。
2. Junit在Eclipse里面运行，如果Junit在IDE不是集成的，需要手动添加，步骤如下：classpath中包含junit的jar包所在的路径。4
    *jar文件位于c:\java\junit1.3.jar ；需要运行 classpath=$classpath:c:\java\junit1.3.jar
     如果位于windows中，在环境变量里面去添加classpath,用";"隔开。
     检测的方法：编译import junit.framework.*; 如果这条语句成功，表示junit搞定。
3. Eclipse怎麼導入junit,中心點就是添加library,查看網址：http://jingyan.baidu.com/article/215817f7e46ab61edb14236c.html
4. Junit4包主要包括2個部分，一個是hamcrest-core-1.3.jar 和junit4-1.3.jar2個jar文件。
5. Eclipse中使用JUnit4进行单元测试（初级篇）http://www.cnblogs.com/yangxia-test/p/3991572.html
6. 使用Eclipse的JUnit实例.(如何创建和运行测试，我们将展示如何使用特定的注释和JUnit断言。)http://www.yiibai.com/junit/junit-complete-example-using-eclipse.html
7. 套件測試：测试套件是一些测试不同类用例，可以使用@RunWith和@Suite注解运行所有东西在一起。用Java unit suite test就可以進行測試。IDE本身自帶的。