# RocketMusic 后端架构设计文档

## 1. 项目概述

**项目名称**: RocketMusic (火箭音乐)  
**项目类型**: 音乐平台后端服务  
**基础包名**: cn.xhfc.rocketmusic  
**数据库**: MySQL (rocketmusic)

---

## 2. 项目结构

```
backend/
├── src/
│   ├── cn/xhfc/rocketmusic/
│   │   ├── dao/              # 数据访问层接口
│   │   ├── entity/           # 实体类（数据模型）
│   │   ├── mapper/            # MyBatis映射文件
│   │   ├── service/           # 业务接口
│   │   │   └── impl/          # 业务实现类
│   │   ├── servlet/           # Servlet控制器
│   │   ├── util/              # 工具类
│   │   └── web/               # Spring MVC控制器
│   ├── test/                  # 测试类
│   ├── jdbc.properties        # 数据库配置
│   ├── mybatis.xml           # MyBatis全局配置
│   └── log4j2.xml            # 日志配置
```

---

## 3. 技术栈

| 层级 | 技术选型 |
|------|----------|
| **Web框架** | Spring MVC + Servlet |
| **ORM框架** | MyBatis 3.x |
| **数据库** | MySQL 5.x |
| **日志框架** | Log4j2 |
| **Web服务器** | Tomcat (通过Servlet) |

### 配置文件说明

**jdbc.properties**:
```properties
driver=com.mysql.jdbc.Driver
url=jdbc:mysql://localhost:3306/rocketmusic?useUnicode=true&characterEncoding=utf-8
username=root
password=123456
```

**mybatis.xml**: 配置了14个实体类的类型别名和对应的Mapper映射文件

---

## 4. 实体模型（数据表结构）

### 4.1 核心业务实体

| 实体类 | 表名 | 说明 |
|--------|------|------|
| **User** | user | 用户信息 |
| **Admin** | admin | 管理员 |
| **Song** | song | 歌曲 |
| **Singer** | singer | 歌手 |
| **Album** | album | 专辑 |
| **Mv** | mv | 音乐视频 |
| **Llist** | llists | 歌单 |

### 4.2 关联实体

| 实体类 | 表名 | 说明 |
|--------|------|------|
| **Collect** | collect | 用户收藏（歌曲/专辑/歌单/歌手/MV） |
| **Comment** | comment | 用户评论 |
| **Indent** | indent | 订单（购买歌曲/专辑） |
| **Style** | style | 歌曲风格分类 |
| **ListSong** | list_song | 歌单-歌曲关联表 |
| **AlbumSong** | album_song | 专辑-歌曲关联表 |
| **StyleSong** | style_song | 风格-歌曲关联表 |

### 4.3 详细字段说明

#### User（用户表）
```java
Integer uId;          // 用户ID (主键)
String uName;         // 用户名
String uPwd;          // 密码
Date uBirth;          // 生日
String uNumber;       // 手机号
String uIcon;         // 头像路径
Integer uSex;         // 性别 (0/1)
Float uScore;         // 积分
Float uMoney;        // 账户余额
```

#### Song（歌曲表）
```java
Integer soId;        // 歌曲ID (主键)
String soName;       // 歌曲名
String soUrl;        // 歌曲文件路径
Integer soSinger;    // 歌手ID (外键)
String soLyric;      // 歌词
Float soPrice;       // 价格
String soInfo;       // 简介
```

#### Singer（歌手表）
```java
Integer sId;         // 歌手ID (主键)
String sName;        // 歌手名
Integer sSex;        // 性别
Date sBirth;         // 出生日期
String sNationality; // 国籍
String sIcon;        // 头像
String sIdcard;      // 身份证号
String sInfo;        // 简介
```

#### Album（专辑表）
```java
Integer alId;        // 专辑ID (主键)
String alName;       // 专辑名
Integer alSinger;    // 歌手ID (外键)
Float alPrice;       // 价格
String alPicture;    // 封面图片
String alInfo;       // 简介
```

#### Mv（音乐视频表）
```java
Integer mvId;        // MV ID (主键)
String mvName;       // MV名
String mvUrl;       // 视频路径
String mvPicture;   // 封面图
Integer mvSinger;   // 歌手ID (外键)
String mvInfo;       // 简介
```

#### Llist（歌单表）
```java
Integer liId;        // 歌单ID (主键)
String liName;      // 歌单名
Integer liSinger;   // 创建者(歌手)ID
String liPicture;  // 封面图
String liInfo;      // 简介
```

#### Indent（订单表）
```java
Integer orId;        // 订单ID (主键)
Integer orUser;      // 用户ID (外键)
Integer orSong;      // 歌曲ID (可为空)
Integer orAlbum;     // 专辑ID (可为空)
Float orPrice;       // 订单金额
```

#### Collect（收藏表）
```java
Integer colId;       // 收藏ID (主键)
Integer colUser;     // 用户ID
Integer colSong;     // 歌曲ID
Integer colAlbum;    // 专辑ID
Integer colList;     // 歌单ID
Integer colSinger;   // 歌手ID
Integer colMv;       // MV ID
```

#### Comment（评论表）
```java
Integer coId;        // 评论ID (主键)
Integer coUser;      // 用户ID
Integer coSong;     // 歌曲ID
Integer coAlbum;    // 专辑ID
Integer coMv;       // MV ID
Integer coList;     // 歌单ID
String coInfo;      // 评论内容
```

#### Style（风格分类表）
```java
Integer stId;       // 风格ID (主键)
String stCaregory;  // 一级分类
String stCaregory2; // 二级分类
```

---

## 5. 数据访问层（DAO）

### 完整的DAO接口列表

| DAO接口 | 对应表 | 功能 |
|---------|--------|------|
| UserMapper | user | 用户CRUD |
| AdminMapper | admin | 管理员CRUD |
| SongMapper | song | 歌曲CRUD |
| SingerMapper | singer | 歌手CRUD |
| AlbumMapper | album | 专辑CRUD |
| MvMapper | mv | MVCRUD |
| LlistMapper | llists | 歌单CRUD |
| CollectMapper | collect | 收藏CRUD |
| CommentMapper | comment | 评论CRUD |
| IndentMapper | indent | 订单CRUD |
| StyleMapper | style | 风格分类CRUD |
| ListSongMapper | list_song | 歌单歌曲关联CRUD |
| AlbumSongMapper | album_song | 专辑歌曲关联CRUD |
| StyleSongMapper | style_song | 风格歌曲关联CRUD |

### 标准CRUD方法

每个Mapper接口提供以下方法：
- `countByExample()` - 条件计数
- `deleteByExample()` - 条件删除
- `deleteByPrimaryKey()` - 主键删除
- `insert()` - 插入记录
- `insertSelective()` - 选择性插入
- `selectByExample()` - 条件查询
- `selectByPrimaryKey()` - 主键查询
- `updateByExampleSelective()` - 条件更新
- `updateByPrimaryKeySelective()` - 主键选择性更新

---

## 6. 业务层（Service）

### 已实现的Service

| Service接口 | 实现类 | 说明 |
|-------------|--------|------|
| AdminService | AdminServiceImpl | 管理员业务 |

### Service实现模式

```java
public class AdminServiceImpl implements AdminService {
    private static SqlSession Session;
    private static AdminMapper adminDao;
    static {
        Session = DBHelper.getSession();
        adminDao = Session.getMapper(AdminMapper.class);
    }
    // CRUD方法实现
}
```

---

## 7. 控制层

### Servlet控制器

| Servlet类 | 映射路径 | 说明 |
|-----------|----------|------|
| ExampleServlet | /user_login.action | 用户登录 |

### Spring MVC控制器

| Controller类 | 映射路径 | 说明 |
|--------------|----------|------|
| TUserControll | /user_lsdfsdfogin.action | 用户登录（示例） |

---

## 8. 工具层

### DBHelper

**位置**: `cn.xhfc.rocketmusic.util.DBHelper`

```java
public class DBHelper {
    public static SqlSession getSession() {
        // 读取mybatis.xml配置
        // 创建SqlSessionFactory
        // 返回SqlSession对象
    }
}
```

**作用**: 提供MyBatis SqlSession的获取，封装了数据库连接的创建过程。

---

## 9. 业务模块说明

根据实体分析，项目包含以下主要业务模块：

### 9.1 用户模块
- 用户注册/登录
- 用户信息管理（头像、性别、生日等）
- 用户积分与余额管理
- 收藏功能（歌曲、专辑、歌单、歌手、MV）
- 评论功能

### 9.2 音乐内容模块
- **歌曲管理**: 歌曲信息、歌词、价格
- **歌手管理**: 歌手信息、国籍、简介
- **专辑管理**: 专辑信息、价格、封面
- **MV管理**: 视频管理
- **歌单管理**: 用户/系统创建的播放列表

### 9.3 音乐分类模块
- 歌曲风格分类（一级/二级）
- 风格与歌曲的关联

### 9.4 订单交易模块
- 购买歌曲
- 购买专辑
- 订单记录

### 9.5 管理员模块
- 管理员登录
- 管理员权限管理

---

## 10. API接口概览

从现有代码分析，项目定义了以下接口规范：

### 10.1 用户相关
- `POST /user_login.action` - 用户登录

### 10.2 管理员相关
- `POST /user_lsdfsdfogin.action` - 管理员登录

---

## 11. 数据库ER图关系

```
User (用户)
├── 1:N -> Collect (收藏)
├── 1:N -> Comment (评论)
├── 1:N -> Indent (订单)
│
Singer (歌手)
├── 1:N -> Song (歌曲)
├── 1:N -> Album (专辑)
├── 1:N -> Mv (MV)
│
Song (歌曲)
├── N:1 -> Singer (歌手)
├── 1:N -> Collect (收藏)
├── 1:N -> Comment (评论)
├── N:M -> Album (AlbumSong)
├── N:M -> Style (StyleSong)
│
Album (专辑)
├── N:1 -> Singer (歌手)
├── N:M -> Song (AlbumSong)
│
Llist (歌单)
├── N:M -> Song (ListSong)
│
Style (风格)
└── N:M -> Song (StyleSong)
```

---

## 12. 项目现状分析

### 12.1 已完成
- 完整的MyBatis数据层配置
- 14个数据表的实体类、DAO接口、Mapper XML
- 基本的数据库工具类
- 登录功能的简单实现

### 12.2 需要完善
- 缺少完整的Service业务层实现
- 缺少大部分Controller/Servlet
- 缺少web.xml配置
- 缺少Spring配置文件
- 业务逻辑不完整

### 12.3 建议改进
1. 添加Spring IOC容器管理
2. 完善Service层实现
3. 添加事务管理
4. 实现完整的RESTful API
5. 添加权限认证机制
6. 完善异常处理

---

## 13. 文件清单

### Java源文件 (42个)
- Entity: 14个实体类 + 14个Example类
- DAO: 14个Mapper接口
- Service: 1个接口 + 1个实现类
- Servlet: 1个
- Web: 1个Controller
- Util: 1个工具类

### 配置文件 (3个)
- jdbc.properties
- mybatis.xml
- log4j2.xml

### Mapper XML文件 (14个)
- AdminMapper.xml
- AlbumMapper.xml
- AlbumSongMapper.xml
- CollectMapper.xml
- CommentMapper.xml
- IndentMapper.xml
- ListSongMapper.xml
- LlistMapper.xml
- MvMapper.xml
- SingerMapper.xml
- SongMapper.xml
- StyleMapper.xml
- StyleSongMapper.xml
- UserMapper.xml
