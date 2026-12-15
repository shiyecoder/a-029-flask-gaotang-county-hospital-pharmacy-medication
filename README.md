# 基于Flask的高唐县医院药房取药管理平台的设计与实现

**项目编号** `A-029`  
**技术栈** Flask

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-029，基于Flask的高唐县医院药房取药管理平台的设计与实现」。具体材料以回复为准。

## 项目简介

本系统是为高唐县医院设计的药房取药管理平台，面向患者、药师、管理员三个角色，实现药房取药流程的智能化管理。系统采用Flask后端 + MySQL数据库 + HTML前端架构，集成协同过滤推荐算法。

为管理员提供管理员、患者、Pharmacist、医生、角色、菜单等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员**　系统管理，维护基础信息、用户权限、全局数据统计。
- **药师**　药品调剂、库存管理、处方审核、叫号管理。
- **患者**　查看处方、排队取药、药品查询、在线咨询。

#### 核心功能

**管理员功能模块**

- **药师信息管理**　添加、删除、修改药师账号及权限（列表分页）。
- **患者信息管理**　对患者账户进行启用、禁用与信息修改（列表分页）。
- **药品信息管理**　新增药品、修改药品基础信息（列表分页）。
- **药品分类管理**　药品分类的增删改查（列表分页）。
- **药品库存统计**　查看医院全部药品的库存情况（列表分页）。
- **取药数据统计**　统计取药人数、药品使用量等信息（列表分页）。
- **公告管理**　发布、编辑、删除系统公告（列表分页）。

**药师功能模块**

- **处方审核**　自动接收医生处方，执行审核操作（列表分页）。
- **配药状态管理**　更新配药进度，实时同步给患者端（列表分页）。
- **库存管理**　对药品库存进行入库、出库、盘点、批号更新及过期提醒（列表分页）。
- **预约取药准备**　提前处理预约患者的药品（列表分页）。
- **异常处方处理**　对不合理或缺药处方进行退回、备注处理（列表分页）。
- **叫号管理**　执行叫号、重呼、跳号操作，维持窗口取药秩序。
- **智能辅助推荐**　基于协同过滤的高需求药品预测和提前备药建议。

**患者功能模块**

- **处方查看**　查看医生开具的电子处方及相关药品信息（列表分页）。
- **取药排队管理**　展示当前排队号、前方人数、预计等待时间。
- **药品信息查询**　查看药品用途、剂量、不良反应与注意事项（列表分页）。
- **预约取药**　在线预约取药时段，系统自动安排优先处理（列表分页）。
- **取药进度查询**　查看处方处理状态（列表分页）。

**页面结构与交互**

- **所有页面共用同一套版式**　顶部为 navbar 导航条（品牌名 + 菜单 + 当前用户），主体为内容区，管理端页面在左侧多一列功能菜单，窄屏时自动收起。
- templates/index.html｜高唐县医院药房取药管理平台 —— 管理端首页页面，内联脚本 3 段负责数据渲染。
- templates/login.html｜登录 - 高唐县医院药房取药管理平台 —— 登录页页面，含 1 个表单，内联脚本 1 段负责数据渲染。
- templates/pages/dashboard_patient.html｜页面 —— 内容展示页页面，内联脚本 1 段负责数据渲染。

#### 系统设计

**智能化推荐模块（协同过滤算法）**

分析处方记录、药品查询行为等反馈数据。推荐用药知识、注意事项和常见用药问题解答。预约患者可能需要提前准备的药品建议。

- **样式**　专业商业化风格，蓝/深灰/白色系配色，无紫色和橙色。

请求自上而下穿过各层，返回值再自下而上封装。登录态校验通过装饰器注入到每个接口函数上。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/06.jpg)

[![药房运营看板](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/07.jpg)
[![药品管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/08.jpg)

[![药品分类](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/09.jpg)
[![库存管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-029/10.jpg)

图片来自项目原始截图、本地运行截图（演示数据）。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
