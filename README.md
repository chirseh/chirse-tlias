<<<<<<< HEAD
# chirse-tlias 智能管理系统
### 项目来自于黑马程序员JavaWeb课程

## 项目简介

基于 Spring Boot 3 + Vue 3 的前后端分离培训机构管理系统，涵盖员工、部门、班级、学员的全流程管理，并提供数据报表可视化。

---

## 技术栈

### 后端
| 技术 | 版本 | 用途 |
|------|------|------|
| Java | 17 | 开发语言 |
| Spring Boot | 3.2.10 | 核心框架 |
| MyBatis | 3.0.3 | ORM 持久层 |
| MySQL | 8.0 | 数据库 |
| PageHelper | 1.4.7 | 分页插件 |
| Spring AOP | - | 操作日志切面 |
| JWT (jjwt) | 0.9.1 | 身份认证 |
| Aliyun OSS SDK | 3.17.4 | 文件存储 |
| Lombok | 1.18.34 | 简化实体类 |

### 前端
| 技术 | 版本 | 用途 |
|------|------|------|
| Vue 3 | ^3.2.38 | 前端框架 |
| Vite | ^3.0.9 | 构建工具 |
| Element Plus | ^2.4.4 | UI 组件库 |
| Vue Router | ^4.1.5 | 路由管理 |
| Pinia | ^2.0.21 | 状态管理 |
| Axios | ^1.7.2 | HTTP 请求 |
| ECharts | ^5.5.1 | 数据可视化 |

---

## 项目结构

```
chirse-tlias/
├── tlias-parent/          # 父工程（POM 聚合，统一版本管理）
├── tlias-pojo/            # 实体类模块
├── tlias-utils/           # 工具类模块（JWT、OSS、ThreadLocal）
├── chirse-backend/        # 主业务后端（Spring Boot 启动入口）
├── tlias-frontend/        # 前端工程（Vue 3）
└── sql/                   # 数据库初始化脚本
```

### 后端包结构（`chirse-backend`）

```
chirse.example
├── anno/           # 自定义注解（@Log）
├── aop/            # AOP 切面（操作日志）
├── config/         # MVC 配置（拦截器注册）
├── controller/     # REST 控制器
├── exception/      # 全局异常处理
├── filter/         # JWT 过滤器
├── interceptor/    # JWT 拦截器
├── mapper/         # MyBatis Mapper 接口
└── service/        # 业务逻辑层
```

---

## 数据库设计

数据库名：`tlias`，字符集 `utf8mb4`

| 表名 | 说明 |
|------|------|
| `dept` | 部门表 |
| `emp` | 员工表 |
| `emp_expr` | 员工工作经历表 |
| `emp_log` | 员工操作日志表 |
| `clazz` | 班级表 |
| `student` | 学员表 |
| `operate_log` | AOP 操作审计日志表 |

**枚举值说明：**

- 员工职位 `job`：1-班主任，2-讲师，3-学工主管，4-教研主管，5-咨询师
- 班级学科 `subject`：1-Java，2-前端，3-大数据，4-Python，5-Go，6-嵌入式
- 学员学历 `degree`：1-初中，2-高中，3-大专，4-本科，5-硕士，6-博士

---

## REST API 接口

### 认证
| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/login` | 登录，返回 JWT token |

### 部门管理 `/depts`
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/depts` | 查询所有部门 |
| POST | `/depts` | 新增部门 |
| PUT | `/depts` | 修改部门 |
| DELETE | `/depts?id=` | 删除部门 |
| GET | `/depts/{id}` | 查询部门详情 |

### 员工管理 `/emps`
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/emps` | 条件分页查询 |
| POST | `/emps` | 新增员工（含工作经历） |
| PUT | `/emps` | 修改员工 |
| DELETE | `/emps?ids=` | 批量删除 |
| GET | `/emps/{id}` | 查询员工详情 |
| GET | `/emps/list` | 查询所有员工（下拉列表） |

### 班级管理 `/clazzs`
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/clazzs` | 条件分页查询 |
| POST | `/clazzs` | 新增班级 |
| PUT | `/clazzs` | 修改班级 |
| DELETE | `/clazzs/{id}` | 删除班级 |
| GET | `/clazzs/{id}` | 查询班级详情 |
| GET | `/clazzs/list` | 查询所有班级（下拉列表） |

### 学员管理 `/students`
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/students` | 条件分页查询 |
| POST | `/students` | 新增学员 |
| PUT | `/students` | 修改学员 |
| DELETE | `/students/{ids}` | 批量删除 |
| GET | `/students/{id}` | 查询学员详情 |
| PUT | `/students/violation/{id}/{score}` | 违纪处理（扣分） |

### 数据报表 `/report`
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/report/empJobData` | 员工职位分布 |
| GET | `/report/empGenderData` | 员工性别分布 |
| GET | `/report/studentDegreeData` | 学员学历分布 |
| GET | `/report/studentCountData` | 各班级学员人数统计 |

---

## 安全机制

### JWT 认证
- 登录成功后签发 JWT token（HS256，有效期 12 小时）
- 每次请求需在请求头携带 `token` 字段
- `TokenInterceptor` / `TokenFilter` 负责校验（两种实现均保留在代码中）
- `CurrentHolder`（ThreadLocal）在请求链路中传递当前登录用户 ID

### AOP 操作审计
- 自定义注解 `@Log` 标记需要审计的方法
- `OperationLogAspect` 环绕通知记录：操作人、时间、类名、方法名、参数、返回值、耗时
- 审计数据写入 `operate_log` 表

### 全局异常处理
- `GlobalExceptionHandler` 统一捕获异常，返回标准 `Result<T>` 格式

---

## 快速启动

### 环境要求
- JDK 17+
- MySQL 8.0+
- Node.js 16+
- Maven 3.6+

### 后端启动

```bash
# 1. 初始化数据库
mysql -u root -p < sql/tlias.sql

# 2. 修改数据库连接配置
# chirse-backend/src/main/resources/application.yml
# spring.datasource.url / username / password

# 3. 构建并启动
cd tlias-parent
mvn clean install
cd ../chirse-backend
mvn spring-boot:run
```

后端默认端口：`8080`

### 前端启动

```bash
cd tlias-frontend
npm install
npm run dev
```

前端默认端口：`5173`

---

## 配置说明（`application.yml`）

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| 数据库地址 | `localhost:3306/tlias` | MySQL 连接 |
| 文件上传单文件限制 | 10MB | multipart.max-file-size |
| 文件上传请求限制 | 100MB | multipart.max-request-size |
| OSS endpoint | `oss-cn-beijing.aliyuncs.com` | 阿里云 OSS 地域 |
| OSS bucket | `java-ai` | 存储桶名称 |

> 阿里云 OSS 的 `accessKeyId` 和 `accessKeySecret` 需在 `application.yml` 中配置，请勿提交至版本库。

---

## 主要功能模块

| 模块 | 功能 |
|------|------|
| 部门管理 | 增删改查部门，操作自动记录审计日志 |
| 员工管理 | 条件分页查询、新增（含多段工作经历）、批量删除、头像上传 |
| 班级管理 | 班级信息维护，关联班主任（员工）和学科 |
| 学员管理 | 学员信息维护，关联班级，支持违纪扣分处理 |
| 数据报表 | 员工职位/性别分布、学员学历分布、班级人数统计（ECharts 可视化） |
| 文件上传 | 员工头像等文件上传至阿里云 OSS |
=======
# chirse-tlias 智能管理系统
### 项目来自于黑马程序员JavaWeb课程

## 项目简介

基于 Spring Boot 3 + Vue 3 的前后端分离培训机构管理系统，涵盖员工、部门、班级、学员的全流程管理，并提供数据报表可视化。

---

## 技术栈

### 后端
| 技术 | 版本 | 用途 |
|------|------|------|
| Java | 17 | 开发语言 |
| Spring Boot | 3.2.10 | 核心框架 |
| MyBatis | 3.0.3 | ORM 持久层 |
| MySQL | 8.0 | 数据库 |
| PageHelper | 1.4.7 | 分页插件 |
| Spring AOP | - | 操作日志切面 |
| JWT (jjwt) | 0.9.1 | 身份认证 |
| Aliyun OSS SDK | 3.17.4 | 文件存储 |
| Lombok | 1.18.34 | 简化实体类 |

### 前端
| 技术 | 版本 | 用途 |
|------|------|------|
| Vue 3 | ^3.2.38 | 前端框架 |
| Vite | ^3.0.9 | 构建工具 |
| Element Plus | ^2.4.4 | UI 组件库 |
| Vue Router | ^4.1.5 | 路由管理 |
| Pinia | ^2.0.21 | 状态管理 |
| Axios | ^1.7.2 | HTTP 请求 |
| ECharts | ^5.5.1 | 数据可视化 |

---

## 项目结构

```
chirse-tlias/
├── tlias-parent/          # 父工程（POM 聚合，统一版本管理）
├── tlias-pojo/            # 实体类模块
├── tlias-utils/           # 工具类模块（JWT、OSS、ThreadLocal）
├── chirse-backend/        # 主业务后端（Spring Boot 启动入口）
├── tlias-frontend/        # 前端工程（Vue 3）
└── sql/                   # 数据库初始化脚本
```

### 后端包结构（`chirse-backend`）

```
chirse.example
├── anno/           # 自定义注解（@Log）
├── aop/            # AOP 切面（操作日志）
├── config/         # MVC 配置（拦截器注册）
├── controller/     # REST 控制器
├── exception/      # 全局异常处理
├── filter/         # JWT 过滤器
├── interceptor/    # JWT 拦截器
├── mapper/         # MyBatis Mapper 接口
└── service/        # 业务逻辑层
```

---

## 数据库设计

数据库名：`tlias`，字符集 `utf8mb4`

| 表名 | 说明 |
|------|------|
| `dept` | 部门表 |
| `emp` | 员工表 |
| `emp_expr` | 员工工作经历表 |
| `emp_log` | 员工操作日志表 |
| `clazz` | 班级表 |
| `student` | 学员表 |
| `operate_log` | AOP 操作审计日志表 |

**枚举值说明：**

- 员工职位 `job`：1-班主任，2-讲师，3-学工主管，4-教研主管，5-咨询师
- 班级学科 `subject`：1-Java，2-前端，3-大数据，4-Python，5-Go，6-嵌入式
- 学员学历 `degree`：1-初中，2-高中，3-大专，4-本科，5-硕士，6-博士

---

## REST API 接口

### 认证
| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/login` | 登录，返回 JWT token |

### 部门管理 `/depts`
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/depts` | 查询所有部门 |
| POST | `/depts` | 新增部门 |
| PUT | `/depts` | 修改部门 |
| DELETE | `/depts?id=` | 删除部门 |
| GET | `/depts/{id}` | 查询部门详情 |

### 员工管理 `/emps`
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/emps` | 条件分页查询 |
| POST | `/emps` | 新增员工（含工作经历） |
| PUT | `/emps` | 修改员工 |
| DELETE | `/emps?ids=` | 批量删除 |
| GET | `/emps/{id}` | 查询员工详情 |
| GET | `/emps/list` | 查询所有员工（下拉列表） |

### 班级管理 `/clazzs`
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/clazzs` | 条件分页查询 |
| POST | `/clazzs` | 新增班级 |
| PUT | `/clazzs` | 修改班级 |
| DELETE | `/clazzs/{id}` | 删除班级 |
| GET | `/clazzs/{id}` | 查询班级详情 |
| GET | `/clazzs/list` | 查询所有班级（下拉列表） |

### 学员管理 `/students`
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/students` | 条件分页查询 |
| POST | `/students` | 新增学员 |
| PUT | `/students` | 修改学员 |
| DELETE | `/students/{ids}` | 批量删除 |
| GET | `/students/{id}` | 查询学员详情 |
| PUT | `/students/violation/{id}/{score}` | 违纪处理（扣分） |

### 数据报表 `/report`
| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/report/empJobData` | 员工职位分布 |
| GET | `/report/empGenderData` | 员工性别分布 |
| GET | `/report/studentDegreeData` | 学员学历分布 |
| GET | `/report/studentCountData` | 各班级学员人数统计 |

---

## 安全机制

### JWT 认证
- 登录成功后签发 JWT token（HS256，有效期 12 小时）
- 每次请求需在请求头携带 `token` 字段
- `TokenInterceptor` / `TokenFilter` 负责校验（两种实现均保留在代码中）
- `CurrentHolder`（ThreadLocal）在请求链路中传递当前登录用户 ID

### AOP 操作审计
- 自定义注解 `@Log` 标记需要审计的方法
- `OperationLogAspect` 环绕通知记录：操作人、时间、类名、方法名、参数、返回值、耗时
- 审计数据写入 `operate_log` 表

### 全局异常处理
- `GlobalExceptionHandler` 统一捕获异常，返回标准 `Result<T>` 格式

---

## 快速启动

### 环境要求
- JDK 17+
- MySQL 8.0+
- Node.js 16+
- Maven 3.6+

### 后端启动

```bash
# 1. 初始化数据库
mysql -u root -p < sql/tlias.sql

# 2. 修改数据库连接配置
# chirse-backend/src/main/resources/application.yml
# spring.datasource.url / username / password

# 3. 构建并启动
cd tlias-parent
mvn clean install
cd ../chirse-backend
mvn spring-boot:run
```

后端默认端口：`8080`

### 前端启动

```bash
cd tlias-frontend
npm install
npm run dev
```

前端默认端口：`5173`

---

## 配置说明（`application.yml`）

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| 数据库地址 | `localhost:3306/tlias` | MySQL 连接 |
| 文件上传单文件限制 | 10MB | multipart.max-file-size |
| 文件上传请求限制 | 100MB | multipart.max-request-size |
| OSS endpoint | `oss-cn-beijing.aliyuncs.com` | 阿里云 OSS 地域 |
| OSS bucket | `java-ai` | 存储桶名称 |

> 阿里云 OSS 的 `accessKeyId` 和 `accessKeySecret` 需在 `application.yml` 中配置，请勿提交至版本库。

---

## 主要功能模块

| 模块 | 功能 |
|------|------|
| 部门管理 | 增删改查部门，操作自动记录审计日志 |
| 员工管理 | 条件分页查询、新增（含多段工作经历）、批量删除、头像上传 |
| 班级管理 | 班级信息维护，关联班主任（员工）和学科 |
| 学员管理 | 学员信息维护，关联班级，支持违纪扣分处理 |
| 数据报表 | 员工职位/性别分布、学员学历分布、班级人数统计（ECharts 可视化） |
| 文件上传 | 员工头像等文件上传至阿里云 OSS |
>>>>>>> 265dfbbc3b7c6eb96cd8fcd8be7e0ec2fa47fa2a
