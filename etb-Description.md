   1，etb(easy to buy)
   项目基本结构搭成,运行环境,JDK7(后续改为JDK8),tomcat8。现有的功能包括:

       1，spring mvc4.x+velocity整合，渲染与数据分离，
            即：一个接口可以根据url是.htm或.do返回html和json数据。
            访问:http://localhost:8080/etb/order/123 http://localhost:8080/etb/order/123.do
                http://localhost:8080/etb/order/123.htm http://localhost:8080/etb/order/123.json

       2, 基于注解的controller，service，value-placeholder
            即：在以后的开发中，注解作为第一选择。注解搞不定的地方再显示注册
   
       3，基于restful的页面，数据访问风格
            参考:这两个页面
                http://localhost:8080/etb/order/123
                http://localhost:8080/etb/order

       4，多套环境配置参数差异化-spring placeholder。
            目前划分了，dev，test，prod三套环境，配置参数通过编译参数区分。
            即:通过-Dsystem.env可以区分不同环境。改变运行参数。

       5，项目日志框架搭建完成-log4j2。
            各个模块warn，info日志输出到单独的文件中。
            error级别日志，向上输出到common-error.log中。同时开发环境输出到console。
       6，项目模块划分完成。

   项目模块划分6个模块:

       1，用户模块-user

       2，商品模块-item

       3, 导购模块-buy

       4, 交易模块-trade

       5, common-网站所有共用的逻辑

       6, 网站入口-home-web


    其中user,item,buy,trade内部分为5个模块:
       1, common 模块内共用的逻辑-如模块内常量，枚举，工具类等
       2, model 模块内模型层-如DO,DTO,枚举等
       3，manager 模块内数据层逻辑-如，DAO操作等
       4，service 模块内业务层逻辑-如，数据的查询组装
       5，client 暴露给外部调用模块内逻辑-如，前缀参数检测，缓存前置操作。
    内部依赖关系为:
     common>model>client
     (client,manager)>service
    设计原则:
         manager和service内聚在模块外，不对其他模块暴露(home-web除外).
         client，common，model对外部暴露。其他模块通过client层提供的接口访问模块业务。
         client层需要定义client接口和service接口以及实现client接口。
         client接口的实现包括：参数校验，以及缓存前置操作，通过service接口访问service层。
         service层实现client层的service接口。通过manager操作持久层，以及缓存重建或刷新。
