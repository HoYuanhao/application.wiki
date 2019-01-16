# Application
基于分布式SOA架构的可视化搜索服务平台设计与实现
***

## 项目采用技术
语言:JDK-8\groovy

搜索服务:ElasticSearch 6.5.x

数据库:MySQl5.7

noSQL:Redis、Zookeeper

框架:SpringBoot、Mybatis

RPC:Dubbo

消息中间件:RocketMQ

版本控制:maven、github

数据源:Druid、DynamicDataSource(目前版本没有应用分布式数据源)

配置中心:Spring Cloud Config

任务调度中心:XXL-Job

前端技术:VUE、Element-ui

## 项目分包说明
* application-common

通用的service接口以及model的集合包

* application-config

配置中心服务,主要负责配置的拉取推送以及配置的实时更新，基于Spring Cloud Config

* application-console

爬虫管理控制台前端控制器集合，通过远程调用Dubbo实现业务层负载均衡,服务主要起到控制前端页面作用,dubbo服务的消费者

* application-console-server

爬虫管理控制台的后端服务集合，dubbo服务的生产者，主要作用是暴露接口给消费者调用，对console提供增删改查服务,接收前端启动爬虫请求并将请求发送到MQ，由MQ消费者执行爬虫爬取信息服务

* application-index（目前不用）

主要是用来外部引用页面跳转到控制台

* application-spider-server

爬虫服务具体实现,通过消费爬虫MQ生产者消息触发爬虫服务,启动线程数量由Task的ProcessNum属性控制

## 架构模型
![https://pan.baidu.com/s/1LSwxXFWOJgRQl2TZhC3uwA](https://thumbnail0.baidupcs.com/thumbnail/a7043bd63815ccc5875fcf02cf6f6cfd?fid=959211934-250528-49688504937098&time=1547640000&rt=sh&sign=FDTAER-DCb740ccc5511e5e8fedcff06b081203-8eph%2F20jmV1XZWSmhzVPYs%2Bo5g8%3D&expires=8h&chkv=0&chkbd=0&chkpc=&dp-logid=367567747070490370&dp-callid=0&size=c710_u400&quality=100&vuk=-&ft=video)
## 爬虫任务执行流程模型
![https://pan.baidu.com/s/1pdHkc8nH_pbSb3ogux4OLA](https://thumbnail0.baidupcs.com/thumbnail/5faa5bcdc2e9a3479f8afac5524f3d09?fid=959211934-250528-998149482839502&time=1547640000&rt=sh&sign=FDTAER-DCb740ccc5511e5e8fedcff06b081203-CEmsj7TGdm7o8gPSwEgo0U87iVg%3D&expires=8h&chkv=0&chkbd=0&chkpc=&dp-logid=367599258953238775&dp-callid=0&size=c710_u400&quality=100&vuk=-&ft=video)




