{
  "title": "flink基础",
  "date": "2022-01-27T18:41:35+08:00",
  "slug": "flink基础",
  "url": "/2022/01/27/flink基础/",
  "tags": [
    "flink"
  ],
  "categories": [
    "flink"
  ],
  "description": "",
  "aliases": [
    "/flink/202301271841/"
  ]
}



Flink基础

<!-- more -->

### flink 运行时的组件

- JobManager ( 作业管理器 )
- TaskManager ( 任务管理器 )
- ResourceManager ( 资源管理器 )
- Dispacher ( 分发器 )

##### flink standalone 模式运行流程


{{< figure src="https://img.longxiaoyi.com.cn/flink%E6%8F%90%E4%BA%A4%E4%BB%BB%E5%8A%A1%E8%BF%90%E8%A1%8C%E6%B5%81%E7%A8%8B.png?e=1683613125&token=vMi2-UxIDive4-OD11cj2SJYcwC9qwC91b3t4_so:f-mOC80uX6mSSz1lCQtzi5wYpvA=" alt="" >}}


##### flink Per Job Cluster 模式运行流程


{{< figure src="https://img.longxiaoyi.com.cn/flink%20yarn%E9%9B%86%E7%BE%A4%E6%8F%90%E4%BA%A4%E4%BB%BB%E5%8A%A1%E8%BF%90%E8%A1%8C%E6%B5%81%E7%A8%8B.png?e=1683613229&token=vMi2-UxIDive4-OD11cj2SJYcwC9qwC91b3t4_so:AyRyDImKAgToySC69h-N7srQKm0=" alt="" >}}


### flink抽象数据集

  - DataSet  -> 批处理抽象数据集
  - DataStream -> 流式抽象数据集

  
{{< notice "" >}}

  ​source 负责数据读取
  ​transformation 负责对数据进行转换操作 ( 类似于spark中的转化算子 )
  ​sink 负责对最后的结果进行
  
{{< /notice >}}



{{< figure src="https://img.longxiaoyi.com.cn/flink%20%E8%BF%90%E8%A1%8C%E6%B5%81%E7%A8%8B.png?e=1683613247&token=vMi2-UxIDive4-OD11cj2SJYcwC9qwC91b3t4_so:ln_lvgsEMHFFMGju05PBemjGCvQ=" alt="" >}}


### source
- source分为单并行的source和多并行的source
  #### 单并行的source: 
    通过实现 `sourceFunction` 接口

    - socketTextStream
    - fromCollection
    - fromElements

  
{{< figure src="https://img.longxiaoyi.com.cn/flink%E5%8D%95%E5%B9%B6%E5%8F%91%E6%B5%81%E7%A8%8B.png?e=1683612837&token=vMi2-UxIDive4-OD11cj2SJYcwC9qwC91b3t4_so:92lv2N66dFVxxwsVBUy7P5UXXHo=" alt="" >}}


  #### 多并行的source
    通过实现 `ParallelSourceFunction` 接口

    - fromCollection
  
    
{{< figure src="https://img.longxiaoyi.com.cn/flink%20%E5%A4%9A%E5%B9%B6%E5%8F%91%E6%B5%81%E7%A8%8B.png?e=1683612856&token=vMi2-UxIDive4-OD11cj2SJYcwC9qwC91b3t4_so:-XiiCcmah2k3w39gRMteN-mvcvo=" alt="" >}}

