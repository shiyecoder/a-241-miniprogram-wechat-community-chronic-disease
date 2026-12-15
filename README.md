# 基于SpringBoot+微信小程序的社区慢性病管理系统

**项目编号** `A-241`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-241，基于SpringBoot+微信小程序的社区慢性病管理系统」。具体材料以回复为准。

## 项目简介

1. 为社区医护人员提供 PC 端管理后台，实现居民档案、健康数据、用药提醒、文章、咨询的全生命周期管理；

为辖区居民提供微信小程序，便捷地查看个人健康趋势、记录每日数据、健康打卡、阅读科普文章、向医生发起咨询。

通过 ECharts 数据可视化，为社区管理者提供直观的运营看板（居民慢病分布、近期数据录入趋势、热门文章 TOP5 等）。

通过基于角色的菜单/权限模型（admin / doctor / editor），保障数据访问的最小化原则。

#### 适用角色

- 权限映射关系存储在 sys_role_menu 表中（admin 拥有全部菜单。doctor 拥有居民+药品+咨询。editor 拥有内容相关菜单）。

#### 核心功能

**系统特色**

- **双端架构**　Vue 3 管理后台 + 原生微信小程序，分别面向医护和居民。
- **完整闭环**　档案 → 数据采集 → 用药提醒 → 健康打卡 → 体检 → 咨询，覆盖慢病管理全过程。
- **数据可视化**　6 张 ECharts 图表实时呈现居民结构、数据趋势、咨询状态等。
- **权限可配**　自研动态菜单 + 角色菜单关联，支持按角色裁剪侧边栏。
- **无状态认证**　JWT(HS256) 双端共用，token 中通过 type=admin/wx 区分两端身份。

整套系统所使用的开源软件（Spring Boot、MySQL、Vue、微信小程序基础库）均无授权费用。硬件方面，一台普通 4 核 8G 服务器即可承载社区级别（千人量级）的并发访问。微信小程序基于已有的微信生态，无需独立 App 上架成本。整体投入低，回报周期短，经济可行性良好。

**操作可行性**

管理后台采用 Element Plus 组件库，提供与主流后台管理系统一致的"左侧菜单 + 顶部面包屑 + 表格 + 表单弹窗"交互模式，对社区医护人员零学习成本。微信小程序提供"首页 / 数据 / 科普 / 我的" 4 个 tabBar，主操作均在 1～2 步内可达，符合中老年居民的使用习惯。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　账号 / 密码(BCrypt) / 姓名 / 手机号 / 邮箱 / 头像路径 / 1启用 0停用 / 创建时间。

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。

LEFT JOIN disease_type 同步带出 diseaseTypeName，减少前端二次查询。

#### 系统设计

后端选用 Spring Boot 2.7.18 + MyBatis-Plus 3.5.5 + MySQL 8.0，技术栈成熟稳定，社区资料丰富。前端管理后台采用 Vue 3 + Vite 5 + Element Plus + ECharts，开发效率高。移动端使用微信小程序原生框架，无需额外打包，覆盖人群广。所有依赖均已在当前 pom.xml / package.json 中验证可用，技术可行性充分。

## 界面截图

[![管理后台登录页截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/01.jpg)
[![居民档案列表页截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/02.jpg)

[![管理后台数据看板截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/03.jpg)
[![小程序登录页截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/04.jpg)

[![演示视频 00:24](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/05.jpg)
[![演示视频 01:00](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/06.jpg)

[![演示视频 01:23](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-241/10.jpg)

图片来自项目原始截图、演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-241」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
