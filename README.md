# 导航模板

这是一个用于展示和导航各类示例的网页应用程序。该项目提供了一个直观的界面，让用户可以浏览、搜索和查看各种示例内容。

## 项目特点

- **分类导航**：示例按类别和子类别组织，便于浏览
- **搜索功能**：支持按标题和描述搜索示例
- **响应式设计**：适配不同屏幕尺寸的设备
- **示例预览**：提供示例的预览图和详细信息
- **版本标记**：显示每个示例使用的版本信息

## 项目结构

```
.
├── index.html              # 主页面
├── 404.html                # 404错误页面
├── css/
│   └── style.css           # 样式表
├── js/
│   ├── data.js             # 示例数据
│   └── main.js             # 主要JavaScript逻辑
├── examples/
│   ├── viewer.html         # 示例查看器
│   └── 404.html            # 示例404页面
└── images/                 # 示例缩略图
```

## 功能说明

### 1. 分类浏览

左侧边栏提供了分层的分类结构，用户可以：
- 点击主分类展开/折叠子分类
- 点击子分类查看相关示例

### 2. 搜索功能

顶部搜索栏允许用户搜索示例：
- 支持按标题和描述搜索
- 实时显示搜索结果
- 清空搜索框返回当前选中的分类

### 3. 示例卡片

每个示例以卡片形式展示，包含：
- 缩略图（如果有）
- 标题和描述
- 示例ID
- 版本信息
- 查看示例的链接

### 4. 示例查看器

点击示例卡片上的"查看示例"按钮，可以在示例查看器中查看示例：
- 当前支持的示例：立方体、球体
- 其他示例将显示404页面

## 技术栈

- HTML5
- CSS3
- JavaScript (原生)
- Bootstrap Icons

## 如何使用

1. 克隆或下载此仓库
2. 使用网页服务器（如 Live Server）打开项目
3. 在浏览器中访问 index.html

## 如何添加新示例

在 `js/data.js` 文件中，按照现有格式添加新的示例数据：

```javascript
{
    id: "example-id",
    title: "示例标题",
    description: "示例描述",
    thumbnail: "images/example-thumbnail.jpg", // 可选
    version: "r179",
    url: "examples/example-path"
}
```

然后，在 `examples/viewer.html` 文件中的 `examples` 对象中添加示例内容：

```javascript
'example-id': {
    title: '示例标题',
    description: '示例描述',
    content: `
        <div class="example-content">
            <!-- 示例内容 -->
        </div>
    `
}
```

## 贡献指南

欢迎贡献新的示例或改进现有功能：

1. Fork 此仓库
2. 创建您的特性分支 (`git checkout -b feature/amazing-feature`)
3. 提交您的更改 (`git commit -m 'Add some amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 打开一个 Pull Request

## 许可证

此项目基于 MIT 许可证 - 详见 LICENSE 文件

## 致谢

- [Bootstrap Icons](https://icons.getbootstrap.com/) - 图标库
