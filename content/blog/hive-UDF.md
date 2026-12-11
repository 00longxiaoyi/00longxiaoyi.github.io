{
  "title": "hive-UDF",
  "date": "2021-12-30T15:36:20+08:00",
  "slug": "hive-UDF",
  "url": "/2021/12/30/hive-UDF/",
  "tags": [
    "hive",
    "java"
  ],
  "categories": [
    "hive"
  ],
  "description": "",
  "aliases": [
    "/hive/202112301536/"
  ]
}


Hive-UDF
自定义函数

<!-- more -->

### maven项目导包

```xml
<properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
        <hadoop.version>2.6.0</hadoop.version>
        <hive.version>1.1.0</hive.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.apache.hadoop</groupId>
        <artifactId>hadoop-common</artifactId>
        <version>${hadoop.version}</version>
    </dependency>
    <dependency>
        <groupId>org.apache.hive</groupId>
        <artifactId>hive-exec</artifactId>
        <version>${hive.version}</version>
    </dependency>
</dependencies>
```

###  新建Hive-UDF类

```java
// Hive UDF 需要实现 UDF
// UDF => import org.apache.hadoop.hive.ql.exec.UDF;

import org.apache.hadoop.hive.ql.exec.UDF;
import org.apache.hadoop.io.Text;

public class AvgCost extends UDF {
    // UDF 必须有个 evaluate 方法，也可以有多个实现重载
    // evaluate 返回的数据类型必须是 java 基础类型或Hadoop Writerbel 数据类型
    // 建议Hadoop Writerbel 数据类型, 因为底层是MR
    // 返回的数据类型必须是 Text
    public Text evaluate (Text input){
        Text output = new Text();
        if (!input.toString().isEmpty()){
            output.set("None");
        }
        String[] salary = input.toString().split("-");
        if (salary.length == 1){
            output.set(salary[0] + " - " + salary[0]);
        }
        if (salary.length == 2){
            int salary1 = Integer.parseInt(salary[0]);
            int salary2 = Integer.parseInt(salary[1]);
            Double avgSalary = (salary1+salary2)*1.0/2;
            if (salary1 > salary2){
                output.set(salary1 + " - " + salary2 + " - " + avgSalary);
            }else{
                output.set(salary2 + " - " + salary1 + " - " + avgSalary);
            }
        }

        return output;
    }
```

###  打jar包上传到服务器

   略

###  添加jar包到hive中，并导入函数

```hive
1. 导入jar包
hive> add jar jar包路径
2. 导入函数
 -语法: crate [temporary] function [dbName]functionName as 'packageAddress'
 -a 导入成临时函数
hive> create temporary function avgcost as 'com.org.udf.AvgCost.AvgCost';
 -b 导入成永久函数
hive> create function dbName.avgcost as 'com.org.udf.AvgCost.AvgCost';

// 导入成永久函数可以决定作用域[dbName] 是哪个数据库，函数就只能在哪个数据库中调用，临时函数无法指定

3.使用函数 => 直接用函数名就可以调用
hive> select avgcost(salary) as salary from rawData;
```

