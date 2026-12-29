# 黄淮学院食堂仓库管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/51517) · [GitHub](https://github.com/ouyangxiaobai/canteen-warehouse-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/canteen-warehouse-ssm)

食堂仓库按供应商、货物和仓库管理库存。入库和出库分别写入 wms_record_in 与 wms_record_out，库存记录保存在 wms_record_storage。用户角色控制操作权限。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 货物资料管理

![货物资料管理](docs/1.png)

### 库存信息查询

![库存信息查询](docs/2.png)

### 仓库业务表单

![仓库业务表单](docs/3.png)

### 操作记录查询

![操作记录查询](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 15 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE wms_db CHARACTER SET utf8mb4;
USE wms_db;
SOURCE schema.sql;
~~~

## 部署应用

使用 JDK 8 和 Maven，编辑 [DBConfig.properties](src/main/resources/config/DBConfig.properties) 中的 jdbc.user、jdbc.password 与 jdbc.jdbcUrl。运行 `mvn clean package`，将 target 下生成的 WAR 以 WMS.war 名称部署到 Tomcat 8.5。

若 Tomcat 使用 8080 端口，部署上下文设为 `/WMS`，访问 `http://localhost:8080/WMS/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

配置测试角色和仓库管理员，创建供应商、仓库和货物。为同一货物入库 10 件再出库 3 件，核实库存净增 7 件，并按仓库查询出入库明细。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
