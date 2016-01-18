1. Junit是一款开源测试框架，用于编写和可重复的自动化测试。
2. Junit在Eclipse里面运行，如果Junit在IDE不是集成的，需要手动添加，步骤如下：classpath中包含junit的jar包所在的路径。4
    *jar文件位于c:\java\junit1.3.jar ；需要运行 classpath=$classpath:c:\java\junit1.3.jar
     如果位于windows中，在环境变量里面去添加classpath,用";"隔开。
     检测的方法：编译import junit.framework.*; 如果这条语句成功，表示junit搞定。