1. Junit是一款开源單元测试框架，用于编写和可重复的自动化测试。僅适合纯粹的单元测试，对于集成测试应该使用TestNG.
2. Junit在Eclipse里面运行，如果Junit在IDE不是集成的，需要手动添加，步骤如下：classpath中包含junit的jar包所在的路径。
    *jar文件位于c:\java\junit1.3.jar ；需要运行<br>` classpath=$classpath:c:\java\junit1.3.jar`
     如果位于windows中，在环境变量里面去添加classpath,用";"隔开。
     检测的方法：编译import junit.framework.*; 如果这条语句成功，表示junit搞定。
3. Eclipse怎麼導入junit,中心點就是添加library,查看網址：http://jingyan.baidu.com/article/215817f7e46ab61edb14236c.html
4. Junit4包主要包括2個部分，一個是hamcrest-core-1.3.jar 和junit4-1.3.jar2個jar文件。
5. Eclipse中使用JUnit4进行单元测试（初级篇）http://www.cnblogs.com/yangxia-test/p/3991572.html
6. 使用Eclipse的JUnit实例.(如何创建和运行测试，我们将展示如何使用特定的注释和JUnit断言。)http://www.yiibai.com/junit/junit-complete-example-using-eclipse.html
7. 套件測試suite：测试套件是一些测试不同类用例，可以使用@RunWith和@Suite注解运行所有东西在一起。用Java unit suite test就可以進行測試。IDE本身自帶的。@RunWith注解让junit调用其中的注释来运行测试类，代替使用内置的Junit运行器，Parameterized是一个在Junit内的运行器将运行相同的测试用例在不同的输入。suite类是一个空类（是一个入口类），public修饰，是组织测试类一起运行，更改测试类为suite.class,将要测试的类作为数组传入到suite.suiteclasses({}).<br>
   ` example： @RunWith(suite.class)`<br>
              `@Suite.SuiteClasses({test1.java,test2.java})`<br>
              `public class SuiteTest{}`<br>
8. 创建参数测试有5个步骤：1.使用参数化测试的测试类指定特殊的运行器 org.junit.runners.Parameterized，该类注解为@RunWith(Parameterized.class)，调用Parameterized.class来运行测试类。
                      2.测试类声明几个变量，有一个构造函数，存储期望值和测试数据
                      3.有一个静态方法生成并返回测试数据，并注明@Parameters注解，返回值为 java.util.Collection 的公共静态方法，并在此方法中初始化所有需要测试的参数对。
                      4.编写一个测试方法，需要@Test到方法<br>
     ` example:  //使用参数去运行`
       `@RunWith(Parameterized.class)`<br>
         `public class ParameterTest{  //测试类，声明变量，构造集合`<br>
         `int expected=0;`<br>
         `int input1=0;`<br>
         `int input2=0;`<br>
        `@Parameter`<br>
          `public static Collection<Object[]> t(){ `<br>
          `return Arrrays.asList(new Object[][]{3,1,2},{4,2,2});`<br>
        `}`<br>
       `public ParameterTest(int expected, int input1, int input2){`<br>
           `this.expected=expected;`<br>
           `this.input1=input1;`<br>
           `this.input2=input2;`<br>
       `}    @Test //测试`<br>
           `public void testAdd(){`<br>
           `assertEquals(expected, new Calucate().add(input1, input2))}}`<br>
9. @Rule注解被使用来标出测试类的公共字段。这些字段类型为MethodRule，这是测试方法如何运行并报告。
10.@Test:执行测试用例，有2个参数：timeout；@Before:每个类中的测试之前去执行 @Beforeclass：所有类测试之前去执行 @After:执行每项测试后执行 @Afterclass：所有类测试后执行。
11. Test之时间测试：
	@Test(timeout = 1000) 指的是单元测试运行时间是否超过指定的毫秒数
12  Junit在web中的使用：Spring 与Hibernate的使用。