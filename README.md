# 黑马点评（hm-dianping）

基于 Spring Boot 和 Redis 的本地生活服务后端项目，包含手机验证码登录、商铺缓存、附近商铺查询、优惠券秒杀、探店笔记、关注关系、点赞和签到等功能。

## 技术栈

- Java 8
- Spring Boot 2.3
- MyBatis-Plus 3.4
- MySQL 5.7+
- Redis 6+
- Redisson
- Lettuce
- Maven

## 功能模块

- 用户登录：手机号验证码登录、Redis 保存登录 Token、登录拦截与自动续期
- 商铺查询：商铺详情缓存、空值缓存、逻辑过期、缓存重建
- 附近商铺：基于 Redis GEO 按距离检索
- 优惠券秒杀：Lua 脚本原子校验库存、Redis Stream 异步下单、Redisson 分布式锁
- 探店笔记：发布笔记、查看详情、点赞、点赞排行榜
- 关注关系：关注/取关、共同关注、关注 Feed 流
- 用户签到：Redis BitMap 签到与连续签到统计
- 其他：UV 统计、文件上传、商铺类型查询

## 项目结构

```text
src/main/java/com/hmdp
├── config       Spring、MyBatis-Plus、Redis、拦截器配置
├── controller   REST API
├── dto          请求和响应对象
├── entity       MyBatis-Plus 实体
├── mapper       数据访问层
├── service      业务逻辑
└── utils        Redis、登录、缓存、锁、ID 生成等工具

src/main/resources
├── db/hmdp.sql  数据库结构与初始化数据
├── mapper       MyBatis XML
├── *.lua        Redis Lua 脚本
└── application.yaml
```

## 本地运行

### 1. 环境准备

请先安装并启动：

- JDK 8
- Maven 3.6+
- MySQL 5.7+
- Redis 6+

### 2. 初始化数据库

创建 `hmdp` 数据库，并导入项目内的 SQL 文件：

```sql
CREATE DATABASE hmdp DEFAULT CHARACTER SET utf8mb4;
```

```bash
mysql -u root -p hmdp < src/main/resources/db/hmdp.sql
```

### 3. 配置环境变量

项目通过环境变量读取连接信息，未设置时使用括号中的默认值。

| 环境变量 | 说明 | 默认值 |
| --- | --- | --- |
| `DB_HOST` | MySQL 地址 | `127.0.0.1` |
| `DB_PORT` | MySQL 端口 | `3306` |
| `DB_NAME` | 数据库名称 | `hmdp` |
| `DB_USERNAME` | MySQL 用户名 | `root` |
| `DB_PASSWORD` | MySQL 密码 | 空 |
| `REDIS_HOST` | Redis 地址 | `127.0.0.1` |
| `REDIS_PORT` | Redis 端口 | `6379` |
| `REDIS_PASSWORD` | Redis 密码 | 空 |

PowerShell 示例：

```powershell
$env:DB_USERNAME = "root"
$env:DB_PASSWORD = "your-mysql-password"
$env:REDIS_PASSWORD = "your-redis-password"
```

Linux/macOS 示例：

```bash
export DB_USERNAME=root
export DB_PASSWORD=your-mysql-password
export REDIS_PASSWORD=your-redis-password
```

### 4. 启动项目

```bash
mvn spring-boot:run
```

服务默认监听 `http://localhost:8081`。

## 主要接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `POST` | `/user/code?phone=手机号` | 发送手机验证码 |
| `POST` | `/user/login` | 手机号验证码登录 |
| `GET` | `/user/me` | 获取当前登录用户 |
| `GET` | `/shop/{id}` | 查询商铺详情 |
| `GET` | `/shop/of/type` | 按类型和距离查询商铺 |
| `POST` | `/blog` | 发布探店笔记 |
| `PUT` | `/blog/like/{id}` | 点赞/取消点赞 |
| `PUT` | `/follow/{id}/{isFollow}` | 关注/取消关注 |
| `POST` | `/voucher-order/seckill/{id}` | 秒杀优惠券 |

需要登录的接口通过请求头携带 Token：

```http
Authorization: your-login-token
```

## Redis 用途

本项目使用 Redis 保存验证码、登录状态和热点数据，并实现多种典型业务能力：

- 验证码：`login:code:{phone}`，有效期 2 分钟
- 登录会话：`login:token:{token}`，访问时自动续期
- 商铺缓存：`cache:shop:{id}`
- 商铺地理坐标：`shop:geo:{typeId}`
- 秒杀库存：`seckill:stock:{voucherId}`
- 点赞排行：`blog:liked:{blogId}`
- 关注 Feed：`feed:{userId}`
- 签到记录：`sign:{userId}:{yyyyMM}`

## 注意事项

- 当前验证码不会真实发送短信，开发环境会将验证码输出到应用日志。
- 请通过环境变量提供数据库和 Redis 密码，不要将真实密码提交到版本库。
- 秒杀功能依赖 Redis、Lua 脚本和消费者线程，运行前请确保 Redis 可正常连接。
- 上传接口返回的是本地存储地址，部署到公网时建议接入对象存储。

## 构建与测试

```bash
mvn clean test
mvn clean package
```

构建产物位于 `target/`。
