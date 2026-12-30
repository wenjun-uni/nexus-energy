# NEXUS ENERGY

![Nexus Energy](showcase/cover.svg)

[English](README.en.md) · [架构、开发与路线图](DEVELOPMENT.md) · [自动测试](https://github.com/wenjun-uni/nexus-energy/actions/workflows/checks.yml) · **[在线演示](https://wenjun-uni-projects.wenjunzeng.chatgpt.site/demo/nexus-energy/)** · [操作动图](showcase/demo.gif) · [发布版本](https://github.com/wenjun-uni/nexus-energy/releases)

储能电池制造的互动控制台，支持从产线矩阵进入设备检查与电芯结构视图。

![Nexus Energy · 示例画面](showcase/preview.png)

<details>
<summary>展开查看实际操作</summary>

从电池产线进入电芯和卷芯的内部视图。

![展开查看实际操作](showcase/demo.gif)

</details>

## 体验路线

打开首页后，通过产线矩阵定位设备，观察选中设备的状态与细节。拖动或滚动调整视角，再返回全景。

`index.html` 是较完整的交互版本，`classic.html` 保留早期布局。两者均为独立页面，可在本地服务中切换路径进行比较。

## 运行

在仓库根目录执行以下命令。需要 Python 3 和支持 WebGL 的现代浏览器，无需安装 npm 依赖。

```sh
python3 -m http.server 8080 --bind 127.0.0.1
```

访问 [本地演示](http://127.0.0.1:8080/)，在终端按 Ctrl+C 停止服务。首次加载会从 jsDelivr 获取 Three.js 和对应版本的扩展。若画面空白，请检查 CDN 访问、浏览器硬件加速与显卡支持。

## 使用边界

场景由代码生成。设备读数、工艺参数与运行状态用于交互演示，没有连接工厂控制器，不能用于生产调度或设备操作。

## 相关项目

[Battery Line Twin](https://github.com/wenjun-uni/battery-line-twin) · [Stellar Steel](https://github.com/wenjun-uni/stellar-steel) · [作品目录](https://github.com/wenjun-uni/wenjun-uni)

## 许可范围

本项目的原创代码采用 [MIT 许可](LICENSE)。上游代码、第三方数据、素材和商标分别遵循原有条款。
