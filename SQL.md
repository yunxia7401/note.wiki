1. 如何去除重复的字段名：distinct,关键词distinct用于唯一不同的值。
2. 分组，排序,Having：group by, order by,Having语句一般与group by一起用，group by不能与where连用。
3. a,b表示2个数据表；内连接和外链接：内连接分为相等连接和自然连接。 内连接格式：select a.*,b.* from a inner join b on a.id=b.parent_id 
   外连接分为左连接(Left outer join | Left join)和右连接(Right outer join| Right join)。
   左连接的格式：左连接  select a.*,b.* from a left join b on a.id=b.parent_id左连接的意思是左边的表中的值与右边的匹配，不匹配的值右边的表用Null来表示；
   右连接的格式：  右连接select a.*,b.* from a right join b on a.id=b.parent_id   右连接的意思是右边表的值与左边的表进行匹配，不匹配的值左边的表用NULL表示，即右连接中的所有值必须被表示出来，左边的表的值不一定都被表示出来。
   全连接的格式：完全连接select a.*,b.* from a full join b on a.id=b.parent_id   
4.Group by的用法：分组，先排序后分组。在返回的字段中，这些字段要么包含在Group by语句中，要么有聚合函数。

