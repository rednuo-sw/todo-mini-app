# 每日待办 - uni-app 小程序

一个简洁的待办事项管理小程序，基于 uni-app + Vue 3 开发。

## 功能特性

- ✅ 添加/删除待办事项
- ✅ 标记完成/未完成
- ✅ 本地数据持久化（localStorage）
- ✅ 任务筛选（全部/未完成/已完成）
- ✅ 振动反馈
- ✅ 渐变 UI 设计

## 技术栈

- **框架**: uni-app 3.0
- **语言**: Vue 3
- **构建工具**: Vite 5.2
- **目标平台**: 微信小程序、支付宝小程序等

## 快速开始

### 1. 安装依赖

```bash
npm install
```

### 2. 开发模式

```bash
# 微信小程序
npm run dev:mp-weixin

# H5 浏览器
npm run dev:h5

# 支付宝小程序
npm run dev:mp-alipay
```

### 3. 打包发布

```bash
# 打包微信小程序
npm run build:mp-weixin

# 打包 H5
npm run build:h5
```

## 项目结构

```
my-todo-app/
├── src/
│   ├── pages/
│   │   └── index/
│   │       └── index.vue    # 首页（待办列表）
│   ├── App.vue              # 应用入口
│   ├── main.js              # 入口文件
│   ├── pages.json           # 页面路由配置
│   ├── manifest.json        # 应用配置
│   └── static/              # 静态资源
├── package.json
└── vite.config.js
```

## 使用说明

1. **添加待办**: 在顶部输入框输入内容，点击回车或"+"按钮
2. **完成待办**: 点击任务左侧圆圈标记完成/未完成
3. **删除待办**: 点击任务右侧"×"按钮
4. **筛选任务**: 底部按钮切换全部/未完成/已完成

## 部署到微信小程序

1. 运行 `npm run build:mp-weixin`
2. 打开微信开发者工具
3. 导入 `dist/dev/mp-weixin` 目录
4. 在 manifest.json 中填入你的小程序 AppID
5. 上传并发布

## 注意事项

- 首次运行需要安装微信开发者工具
- 在 manifest.json 中配置小程序 AppID
- 数据存储在本地，清除缓存会丢失数据

## License

MIT
