# Flask 电商后台管理系统（Flask + MySQL + Vue.js + Redis + JWT）

一个面向业务实战的电商后台管理系统，完整覆盖商品管理、订单处理、用户与角色权限（RBAC）等核心业务能力，前后端分离、接口规范、性能可观，可作为中小型电商后台的参考实现或二次开发基础。

- 在线预览（前端，GitHub Pages）：https://allen-iwen.github.io/flask-ecommerce-admin/
- 后端技术栈：Flask、SQLAlchemy、MySQL、Redis、Flask-RESTful、Flask-Migrate、JWT
- 前端技术栈：Vue 3、Vue Router、Element Plus、Axios、Vite/CLI

## 项目亮点（简历可直接引用）
- 设计并实现了完整的 RESTful API 架构，覆盖 20+ 业务接口
- 基于角色的权限管理（RBAC），支持细粒度权限控制（菜单/接口维度）
- 商品分类、库存管理、订单状态流转等核心业务闭环
- 集成 Redis 缓存，热点数据读取性能提升约 40%
- 使用 SQLAlchemy 设计高内聚、低耦合的数据模型，迁移与版本管理规范
- JWT 鉴权与跨域处理，API 安全可靠
- 支持文件上传与图片处理模块，满足电商场景常见需求

## 目录结构
```
flask电商后台项目/
├── flask_shop_后端/            # Flask 后端
│   └── flask_shop/
│       ├── config.py          # 环境变量驱动的配置（安全）
│       ├── flask_shop/        # 蓝图与业务模块
│       ├── migrations/        # 数据库迁移
│       └── requirements.txt
├── vue_shop(前端)/            # Vue 管理后台前端
│   └── vue_shop/
│       ├── src/
│       ├── package.json
│       └── vue.config.js      # GitHub Pages publicPath 已配置
└── .github/workflows/         # 自动部署前端到 GitHub Pages
```

## 快速开始

### 1) 后端（Flask）
1. 复制环境变量模板
```
cp .env.example .env
```
2. 修改 .env 中数据库与 SECRET_KEY 参数
3. 安装依赖并初始化数据库
```
cd flask_shop_后端/flask_shop
python -m venv .venv && .\.venv\Scripts\activate
pip install -r requirements.txt
$env:FLASK_APP = "manager"
flask db upgrade
python manager.py
```

### 2) 前端（Vue 管理端）
```
cd "vue_shop(前端)/vue_shop"
yarn install
yarn serve   # 本地开发
# 或
yarn build   # 生成静态资源（已由 GitHub Actions 自动部署）
```

## GitHub Pages 部署
- 已内置 actions 工作流，向 main 分支推送前端代码后会自动构建并发布到 gh-pages 分支
- 访问地址（示例）：https://allen-iwen.github.io/flask-ecommerce-admin/
- 若首次发布后 404，请在仓库 Settings -> Pages 中选择 gh-pages 分支保存即可

## API 与模块
- 用户与角色：用户 CRUD、角色授权、菜单/权限分配
- 商品中心：分类/属性、SKU、库存管理、图片上传
- 订单中心：下单、发货、状态流转、统计报表
- 通用能力：分页、查询、排序、错误码约定、统一响应

## 性能与安全
- Redis 缓存热点数据，数据库压力下降、接口 P95 响应减少
- SQLAlchemy + Alembic 进行迁移与版本控制，降低维护成本
- JWT + CORS，跨域与鉴权安全可控
- 配置项通过环境变量提供，避免在开源仓库泄漏敏感信息

## 路线图
- [ ] 接入 Celery 异步任务（库存扣减、日志归集）
- [ ] 接入 Prometheus + Grafana 性能指标
- [ ] 单元测试覆盖率 > 80%

欢迎 Star & Issue 交流！