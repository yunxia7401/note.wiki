### 关系数据库
1. 关系模型的数据结构及其形式化定义
   *1：按照数据模型的三个要素，关系模型由关系数据结构、关系操作集合、关系完整性约束3部分组成。
       关系模型的数据结构：关系。

### 一、存储过程
         1. SQL Server存储过程：存储过程比视图更强大。存储过程是一组SQL语句编译成一个SQL。它能达到模块化编程。存储过程存在
            一定的命名约定，一个数据库一旦确定了存储过程的格式，一般不要做其他的变动，方便认识。<br>
         2. 创建存储过程格式：<br>
               create procedure mystoreProcedure AS...   /   create procedure mystoreProcedure @{ParameterName}<br>
               {Data type} AS... <br>   
            ex:create procedure LatestTasks @count int AS  set rowcount @count select TaskName AS LatestTasks <br>
                from Tasks order by DateCreated DESC 创建一个LatestTasks的存储过程，接受一个参数名为@count,它调用这个<br>
                存储过程，通过@count参数，决定你想要多少行代码返回。<br>
         3. 执行存储过程格式（execute/exec）：exec LatestTasks @count=5<br>
         4. 修改存储过程：alter procedure LatestTasks @count int AS set rowcount @count select TaskName AS <br>
                        "Latest Tasks" ,Description,DateCreated form Tasks order by DateCreated DESC. 修改与创建只有<br>
                         一个差别，就是alter和create。本例子中就是把LatestTask中Latest Task之间修改一个空格。<br>
### 二、视图
         1.视图：由一个或多个实表生成的虚拟表。视图是被存储在数据库中的预写查询，由一个select语句，去查询，去执行。在限制访问
                特定的行、列、多表合成、汇总信息时使用。
         2.创建视图：create view viewName AS select ....
                  ex：create view ToDoList AS select Tasks.TaskName,Tasks.Description from Status inner join Tasks on 
                      Status.StatusId= Tasks.StatusId where (Status.StatusId=1)查询出Tasks.TaskName,Tasks.Description的
                       结果并将结果保存到一个名为ToDoList视图表中去。
         3.运行视图：select * from ToDoList 直接输入上面的视图名就可以查询语句了。
         4.修改视图：alter view ToDoList AS select Tasks.TaskName,Tasks.Description from Status inner join Tasks on 
                      Status.StatusId= Tasks.StatusId where (Status.StatusName='To Do')