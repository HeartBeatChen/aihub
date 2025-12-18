# AI Hub 社区平台
## 项目介绍
AI Hub 是一个专注于人工智能技术交流与分享的社区平台，旨在为AI爱好者、研究者和开发者提供一个集内容分享、应用展示和技术交流于一体的综合性平台。

## 功能特点
### 1. 用户管理
- 用户注册与登录
- 个人资料管理
- 用户关注功能
- 安全认证与授权
### 2. 内容分享
- 帖子发布与管理
- 评论功能
- 点赞功能
- 分类导航
### 3. AI应用中心
- 展示各类AI应用与工具
- 应用搜索与筛选
- 分类展示（全部、精选、人工智能）
- 响应式设计
### 4. 文件上传
- 支持图片等资源上传
- 静态资源管理
## 技术栈
### 后端
- Spring Boot 3.5.5
- Spring Data JPA
- Spring Security
- MySQL 8.0
- ModelMapper
### 前端
- HTML5/CSS3
- JavaScript
- Thymeleaf模板引擎
## 目录结构

## 快速开始
### 1. 环境要求
- JDK 17+
- Maven 3.6+
- MySQL 8.0
### 2. 数据库配置
1. 数据库初始化
   创建名为 aihub 的数据库
2. 配置数据库连接
   配置 application.properties 中的数据库连接信息
### 3. 项目构建与运行
# 克隆项目
# git clone [项目地址]

# 进入项目目录
cd aihub

# 构建项目
mvn clean package

# 运行项目
java -jar target/aihub-0.0.1-SNAPSHOT.jar
## 配置说明
主要配置文件位于 src/main/resources/application.properties ，包含以下关键配置：
### 数据库配置
spring.datasource.url=jdbc:mysql://localhost:3306/aihub?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=123456
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
### 上传文件配置
file.upload-dir=uploads/
file.upload-url=http://localhost:8080/api/files/
## 功能模块详情
### 用户模块
用户可以注册、登录、编辑个人资料，查看其他用户信息，并进行关注操作。

### 内容模块
用户可以发布帖子、评论、点赞，浏览不同分类的内容，实现内容的交流与分享。

### AI应用中心
展示各类AI应用与工具，支持按标题、描述进行搜索，并可按分类（全部、精选、人工智能）筛选。

## 功能截图
以下是建议添加的功能截图（用户可根据实际运行情况添加）：

1. 首页展示
2. 用户注册/登录界面
3. 帖子详情页
4. AI应用中心
5. 个人资料页
## 许可证
MIT License

## 致谢
感谢所有为项目做出贡献的开发者和参与者！