# 213宿舍官方网站

一个现代化、响应式的宿舍展示网站，展示宿舍成员、活动、相册等信息。

## 🌟 项目特色

- **现代化设计**: 采用渐变色彩搭配，视觉效果现代时尚
- **响应式布局**: 完美适配手机、平板、电脑等各种设备
- **流畅动画**: 丰富的动画效果和交互体验
- **完整功能**: 包含导航、相册、活动时间线、联系表单等完整功能

## 📁 项目结构

```
dormitory-213-website/
├── index.html              # 主页面
├── src/                    # 源代码目录
│   ├── styles.css         # 样式文件
│   └── script.js          # JavaScript文件
├── assets/                 # 资源文件目录
│   ├── images/            # 图片资源
│   ├── icons/             # 图标资源
│   └── fonts/             # 字体资源
├── docs/                   # 文档目录
├── package.json           # 项目配置
├── .gitignore             # Git忽略文件
└── README.md              # 项目说明
```

## 🚀 快速开始

### 环境要求

- Node.js >= 14.0.0
- npm >= 6.0.0

### 安装依赖

```bash
npm install
```

### 开发模式

```bash
npm run dev
```

这将启动一个本地开发服务器，并在浏览器中自动打开网站。

### 生产构建

```bash
npm run build
```

### 启动生产服务器

```bash
npm start
```

## 📱 功能模块

### 1. 导航栏
- 固定顶部导航
- 移动端汉堡菜单
- 平滑滚动导航
- 当前页面高亮

### 2. 首页横幅
- 动态浮动元素
- 渐变背景
- 响应式按钮

### 3. 关于我们
- 宿舍介绍
- 特色功能展示
- 网格布局

### 4. 宿舍成员
- 成员卡片展示
- 社交链接
- 悬停动画效果

### 5. 相册
- 网格布局
- 图片懒加载
- 点击交互效果

### 6. 活动时间线
- 垂直时间线
- 滚动触发动画
- 活动标签

### 7. 联系我们
- 联系信息展示
- 表单验证
- 消息通知系统

## 🎨 技术栈

- **HTML5**: 语义化标签，SEO友好
- **CSS3**: Flexbox/Grid布局，CSS动画
- **JavaScript ES6+**: 现代JavaScript特性
- **Font Awesome**: 图标库
- **Google Fonts**: 中文字体支持

## 📱 响应式设计

网站采用移动优先的响应式设计：

- **桌面端**: >= 1200px
- **平板端**: 768px - 1199px
- **手机端**: < 768px

## 🔧 自定义配置

### 修改宿舍信息

编辑 `index.html` 文件中的相关内容：

```html
<!-- 修改宿舍成员信息 -->
<div class="member-card">
    <h3>您的姓名</h3>
    <p class="member-role">您的角色</p>
    <p class="member-bio">个人简介</p>
</div>
```

### 修改联系方式

```html
<!-- 修改联系信息 -->
<div class="contact-item">
    <i class="fas fa-phone"></i>
    <div>
        <h4>电话</h4>
        <p>您的电话号码</p>
    </div>
</div>
```

### 添加图片

1. 将图片放入 `assets/images/` 目录
2. 修改HTML中的图片路径：

```html
<img src="assets/images/your-image.jpg" alt="描述">
```

## 🎯 性能优化

- 图片懒加载
- CSS/JS压缩
- 防抖和节流优化
- 滚动事件优化
- 触摸手势支持

## 🌐 浏览器支持

- Chrome >= 60
- Firefox >= 60
- Safari >= 12
- Edge >= 79

## 📄 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📞 联系我们

- 邮箱: dormitory213@example.com
- 电话: 138-0000-0000
- 地址: XX大学 学生宿舍楼 213室

## 📝 更新日志

### v1.0.0 (2024-01-20)
- 初始版本发布
- 完整的响应式设计
- 所有基础功能实现

---

**213宿舍** - 温馨的家，永远的友谊 ❤️
