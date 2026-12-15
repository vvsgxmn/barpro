# 基于SpringBoot+Vue的酒吧管理系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向现代酒吧经营者与消费顾客的综合数字化酒吧管理平台，针对传统酒吧高峰期点单易漏单、卡座预订排位混乱、酒水库存盘点滞后以及会员客群难维系等痛点，将酒水点单、卡座预约、库存预警、会员档案与营收分析整合于统一平台，构建“在线选座—扫码点单—库存扣减—订单核销—态势分析”的酒吧运营闭环。

系统采用 SpringBoot + Vue3 前后端分离架构，后端基于 Spring Data JPA 与 MySQL 持久化数据，前端结合 Pinia、Tailwind CSS 与 ECharts 实现客户端与管理端隔离；内置座位区域预约流转、低库存预警联动、会员存酒记录及营收态势感知看板，适合作为毕业设计、课程设计与娱乐餐饮信息化实践参考。

## 主要功能模块

- **双端路由隔离与认证**：采用前后端分离路由体系隔离客户端与管理后台视图，支持顾客、员工及管理员账号登录鉴权与系统设置
- **品牌首页与酒水菜单点单**：客户端首页展示酒吧环境与特色服务，支持顾客按分类检索酒水小吃并直接加入购物车完成在线点单
- **卡座与散台在线预约**：提供散台、卡座、吧台及 VIP 区等多类座位实时可视化选座与预约服务，后台可统一审核并调配座位
- **客户个人中心与存酒管理**：顾客可在个人中心查看自身会员等级、消费积分、历史预约记录以及门店存酒明细，增强会员粘性
- **营收态势感知仪表盘**：管理端基于 ECharts 实时统计并可视化展示当月总营收、订单流水、客流趋势及场地库存预警状态
- **酒水库存与低库存预警**：支持对酒水及耗材执行入库、出库与分类台账维护，系统自动监测剩余库存并触发低库存补货预警
- **消费订单全周期处理**：管理员可在后台查看每笔订单的酒水消费明细，执行订单状态流转、结账核销及异常订单处置操作
- **高净值客群与会员运营**：后台客群管理模块集中维护客户档案、消费频次及会员等级数据，辅助酒吧开展精准营销与老客维系
- **菜单上下架与员工账号管理**：支持管理员动态维护酒水菜品单价与上下架状态，并统筹管理后台操作人员账号与权限配置

## 技术架构

- **后端**：Spring Boot 2.7.18 + Spring Data JPA + Validation + Lombok
- **前端**：Vue 3 + Vue Router + Pinia + Tailwind CSS + ECharts + Vite
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/barpro/01-%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="01-登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/barpro/02-%E9%A6%96%E9%A1%B5.png" alt="02-首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/barpro/03-%E9%85%92%E6%B0%B4%E8%8F%9C%E5%8D%95.png" alt="03-酒水菜单" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/barpro/04-%E9%A2%84%E7%BA%A6%E6%9C%8D%E5%8A%A1.png" alt="04-预约服务" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/barpro/05-%E4%B8%AA%E4%BA%BA%E4%B8%AD%E5%BF%83.png" alt="05-个人中心" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/barpro/06-%E7%AE%A1%E7%90%86%E5%90%8E%E5%8F%B0%E4%BB%AA%E8%A1%A8%E7%9B%98.png" alt="06-管理后台仪表盘" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/barpro/07-%E8%AE%A2%E5%8D%95%E7%AE%A1%E7%90%86.png" alt="07-订单管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/barpro/08-%E5%BA%93%E5%AD%98%E7%AE%A1%E7%90%86.png" alt="08-库存管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/barpro/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/barpro/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/barpro/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
