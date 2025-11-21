# 🌟 3D太阳系可视化项目

## 项目简介
一个基于Three.js的交互式3D太阳系可视化项目，使用真实NASA纹理展示太阳和8大行星。

## 项目类型
- **类别**：Web 3D可视化
- **技术栈**：HTML + JavaScript + Three.js
- **领域**：天文学科普、数据可视化

## 技术特点
- ✨ 使用Three.js 3D图形库
- 🎨 真实的NASA 2K分辨率行星纹理
- 🔄 实时交互（拖动旋转、滚轮缩放）
- 💫 行星真实轨道运动
- 🪐 土星环系统
- ⭐ 8000颗星星背景
- 🌞 太阳脉动光晕效果

## 文件结构
```
solar_system/
├── index.html          # 主HTML文件
├── textures/           # 纹理资源文件夹
│   ├── sun.jpg        # 太阳纹理
│   ├── mercury.jpg    # 水星纹理
│   ├── venus.jpg      # 金星纹理
│   ├── earth.jpg      # 地球纹理
│   ├── mars.jpg       # 火星纹理
│   ├── jupiter.jpg    # 木星纹理
│   ├── saturn.jpg     # 土星纹理
│   ├── saturn_ring.png # 土星环纹理
│   ├── uranus.jpg     # 天王星纹理
│   └── neptune.jpg    # 海王星纹理
└── README.md          # 项目说明文件
```

## 运行方法

### 方式1：使用Python（推荐）
```bash
cd solar_system
python -m http.server 8000
```
然后访问：http://localhost:8000/index.html

### 方式2：使用Node.js
```bash
cd solar_system
npx http-server -p 8000
```
然后访问：http://localhost:8000/index.html

### 方式3：使用VS Code
- 安装 "Live Server" 插件
- 右键点击 index.html
- 选择 "Open with Live Server"

## 操作说明
- **鼠标左键拖动**：旋转视角
- **鼠标滚轮**：放大/缩小
- **鼠标右键拖动**：平移视角

## 技术细节

### 核心技术
- **Three.js v0.160.0** - 3D图形渲染
- **OrbitControls** - 相机控制
- **ACES Filmic Tone Mapping** - 色调映射
- **Anisotropic Filtering (16x)** - 纹理过滤

### 渲染优化
- 曝光度：5.0（高对比度）
- 各向异性过滤：16倍（超清晰）
- 点光源强度：25（强定向光）
- 环境光强度：2.0（适中照明）
- 粗糙度：1.0（纹理细节最大化）

### 行星参数
| 行星 | 大小 | 轨道距离 | 公转速度 |
|------|------|----------|----------|
| 水星 | 5 | 70 | 0.04 |
| 金星 | 8 | 100 | 0.03 |
| 地球 | 9 | 140 | 0.02 |
| 火星 | 6 | 180 | 0.018 |
| 木星 | 22 | 250 | 0.010 |
| 土星 | 19 | 330 | 0.008 |
| 天王星 | 14 | 410 | 0.005 |
| 海王星 | 14 | 490 | 0.004 |

## 纹理来源
- **来源网站**：Solar System Scope
- **网址**：https://www.solarsystemscope.com/textures/
- **分辨率**：2K
- **许可**：免费使用

## 开发记录

### 遇到的问题
1. ❌ 原始纹理URL返回404错误
2. ❌ CORS跨域错误
3. ❌ 纹理文件路径不匹配
4. ❌ 纹理加载但不清晰

### 解决方案
1. ✅ 下载真实NASA纹理到本地
2. ✅ 使用localhost运行避免CORS
3. ✅ 确保HTML和textures在同一目录
4. ✅ 优化渲染参数（曝光度、过滤器、材质）

## 未来改进方向
- [ ] 添加行星名称标签
- [ ] 添加行星详细信息面板
- [ ] 实现真实比例模式切换
- [ ] 添加月球系统
- [ ] 添加小行星带
- [ ] 支持暂停/播放动画
- [ ] 添加速度控制滑块
- [ ] 实现行星点击聚焦功能
- [ ] 添加轨道路径显示切换

## 创建日期
2025年11月21日

## 标签
`#Three.js` `#3D可视化` `#Web开发` `#天文学` `#教育` `#科普` `#交互式`

## 关键词
Three.js, 3D Solar System, Web 3D, 太阳系, 可视化, NASA纹理, 交互式图形
