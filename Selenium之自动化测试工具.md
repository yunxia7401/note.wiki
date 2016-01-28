1. Selenium是一个用于web应用程序编写验收测试的工具。Selenium测试直接运行在浏览器中，浏览器包括IE,Mozilla Firefox,Mozilla Suite。它有2个版本，一个叫selenium-core、selenium-rc。Selenium-core是使用HTML的方式来编写测试脚本、也可以用Selenium-IDE来录制脚本，但是目前只有FireFox版本；Slenium-rc是Selenium Remote Control的缩写，是使用具体的语言来编写测试类。<br>
2. Selenium工具的主要功能包括：测试与不同浏览器、不同操作系统的兼容性。测试系统功能，创建衰退测试检验软件功能和用户需求。支持自动录制和自动生成.Net、Java、Perl等不同语言的测试脚本。<br>
3. Selenium原理：是一套完整的web应用程序测试系统，它包含测试的录制（Selenium IDE）、编写及运行（Selenium Remote Control）、测试的并行处理（Selenium Grid）。Selenium的核心Sewlenium Core基于JS Unit，完全由JavaScript编写。<br>
4. 安装并启动Selenium Server,所在目录下去执行如下命令: java -jar c:\selenium-server-standalone-<version-number>.jar 
Selenium Server只是一个简单的jar文件，把它放到相应的目录下去执行如上命令就好。注：执行java -jar selenium-server_2.0报以下错误：UnsupportedClassVersionError。在此之前，一定要安装JDK版本要高一点，此问题解决。<br>
