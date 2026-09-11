# DSH Launcher Wiki

> DSH Desktop 的菜单栏伴侣应用（选装）：一枚常驻菜单栏的鲸鱼，把 DSH 变成随叫随到——状态一眼可读、`⌘⇧D` 随手提问、体检一键完成。

## 定位与免责声明摘要

DSH Launcher 是社区项目，**非 DeepSeek 官方出品**，与官方无隶属、合作或背书关系。软件按「现状」提供，不附带任何明示或默示的担保；与后端的通信全部在本机回环（`127.0.0.1:3080`），Launcher 自身不收集、不上传任何数据。完整免责声明见仓库 [README · 免责声明](https://github.com/iiiiiei/dsh-launcher#免责声明)与本 Wiki [注意事项](注意事项)。

## 下载与安装

发布渠道为 GitHub Releases（固定资产名 `DSH.Launcher.zip`，内含应用本体与 mini-dialog 插件载荷）：

- Releases 页：https://github.com/iiiiiei/dsh-launcher/releases

一键安装（推荐，自动完成应用安装与 mini-dialog 后端插件随装部署）：

```bash
curl -fsSL https://raw.githubusercontent.com/iiiiiei/dsh-launcher/main/install.sh | bash
```

一键卸载（对称移除应用与随装插件）：

```bash
curl -fsSL https://raw.githubusercontent.com/iiiiiei/dsh-launcher/main/uninstall.sh | bash
```

流程细节、安装位布局与卸载检查项见 [安装与卸载](安装与卸载)。

## 页面导航

| 页面 | 内容 |
|---|---|
| [一键体检](一键体检) | 十一项只读检测逐项说明、报告头版本方框、条件动作按钮 |
| [安装与卸载](安装与卸载) | install.sh 三段式流程、安装位布局、卸载步骤与检查项 |
| [注意事项](注意事项) | 系统要求、热键占用、插件生效时机、隐私与安全 |

## 相关链接

- 仓库 README（功能速览与快速上手）：https://github.com/iiiiiei/dsh-launcher
- 仓内开发者文档（架构、构建、更新、FAQ、版本历史）：[docs/wiki](https://github.com/iiiiiei/dsh-launcher/blob/main/docs/wiki/Home.md)
- 主应用 DSH Desktop：https://github.com/Farverge/DSH-MacOS
- 会话跳转前置组件 dsh-plugin-norm：https://github.com/iiiiiei/dsh-plugin-norm
- 官方上游 DeepSeek Harness：https://github.com/deepseek-ai/deepseek-harness
