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

### 爬虫任务执行流程模型
![](https://pan.baidu.com/disk/home?errno=0&errmsg=Auth%20Login%20Sucess&&bduss=&ssnerror=0&traceid=#/all?vmode=list&path=%2Fjpg)







