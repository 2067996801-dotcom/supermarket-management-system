# 超市管理系统（GitHub 精简版）

本仓库包含前后端源代码：

- `superMarket-frontend/`：Vue 2 前端项目
- `superMarket-backend/`：Spring Boot 后端项目

## 前端启动

```bash
cd superMarket-frontend
npm install
npm run serve
```

## 后端启动

后端使用 Maven。启动前请准备 MySQL 和 Redis，并配置数据库连接信息：

- `DB_USERNAME`：MySQL 用户名（默认 root）
- `DB_PASSWORD`：MySQL 密码

如需启用阿里云 OSS 文件上传，请在运行环境中配置：

- `ALIYUN_OSS_ACCESS_KEY_ID`
- `ALIYUN_OSS_ACCESS_KEY_SECRET`

不要将真实密码、AccessKey、Token 或其他密钥提交到 GitHub。

## 说明

本精简包已排除 `node_modules/`、`target/`、`.idea/`、编译产物和 IDE 配置；这些文件可以在本地重新生成，不属于需要提交的源代码。

原压缩包中未发现数据库初始化 SQL 文件。若要完整运行项目，需要另行准备数据库建表及初始化数据。
