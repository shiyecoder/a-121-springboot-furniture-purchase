# 基于SpringBoot+Vue的家具购买系统的设计与实现

**项目编号** `A-121`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-121，基于SpringBoot+Vue的家具购买系统的设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个面向消费者和管理员的线上家具购买平台，采用前后端分离架构（SpringBoot + Vue），旨在为用户提供便捷的家具浏览、搜索、购买体验，同时为管理员提供完善的后台管理功能。

**系统分为两大端**　用户端（前台） 和 管理端（后台）。

后端由 ConsultationController、ProductController 承载，对应前端页面 1 个。

#### 适用角色

- **普通用户**　注册登录后可浏览商品、搜索商品、加入购物车、下单购买、管理个人信息与收货地址、评价商品。
- **管理员**　管理商品信息、处理订单、管理商品评价、管理轮播图等后台运营功能。
- 配置角色与菜单的关联关系。

#### 核心功能

**核心数据实体**

- **用户（User）**　用户ID、用户姓名、性别、手机号、密码、余额、角色（用户/管理员）。
- **商品（Product）**　商品ID、商品名称、商品类型、商品照片、商品库存、商品价格、商品详情、上架状态。
- **商品分类（Category）**　分类ID、分类编码、分类名称。
- **购物车（Cart）**　购物车ID、用户ID、商品ID、商品数量。
- **订单（Order）**　订单ID、订单号、用户ID、商品ID、商品名称、商品类型、数量、实付价格、收货人、电话、地址、订单状态、配送状态、预计送达时间。
- **收货地址（Address）**　地址ID、用户ID、收货人、电话、详细地址、是否默认。
- **商品评价（Review）**　评价ID、商品ID、用户ID、用户姓名、评价内容、评价时间、回复内容、回复时间。
- **轮播图（Banner）**　轮播图ID、名称、图片地址/值。

**系统特点**

- **完整的购物流程**　覆盖从商品浏览、加入购物车、下单支付到订单跟踪的完整购物闭环。
- **数据可视化**　管理端首页通过ECharts展示多维度统计图表，直观呈现运营数据。

左侧为可折叠的侧边菜单栏，菜单数据来自数据库（menu表），根据角色权限动态加载。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　用户名 / 密码（MD5加密） / 姓名 / 手机号 / 性别 / 头像地址 / 账户余额 / 支付密码（MD5加密）。

- **展示列**　商品名称 / 分类ID / 商品图片地址 / 库存数量 / 商品价格 / 商品描述 / 商品状态（1=上架，0=下架） / 创建时间。

- **展示列**　订单编号 / 用户ID / 商品ID / 商品名称 / 商品分类 / 商品图片 / 购买数量 / 订单总价。

- **展示列**　用户ID / 收货人姓名 / 收货人电话 / 详细地址 / 是否默认地址（0=否，1=是） / 创建时间。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

#### 系统设计

- **架构模式**　前后端分离（RESTful API）。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-121/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-121」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
