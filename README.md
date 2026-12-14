# DSH SketchUp

通过 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH）直接读写 SketchUp 中你正在画的模型。选中几个地面，问「这几块加起来多少平方米？」就能得到每块的面积和合计；给它直径和高度，它会在模型里建出一个可以移动、编辑的圆柱群组。

[下载 Windows 套件](https://github.com/leolee9086/dsh-sketchup/releases/download/v0.1.0-alpha.3/dsh-sketchup-0.1.0-alpha.3.zip) · [所有版本](https://github.com/leolee9086/dsh-sketchup/releases) · [反馈问题](https://github.com/leolee9086/dsh-sketchup/issues)

## 在自己的模型里怎么用？

| 手上的活 | 可以这样问 |
| --- | --- |
| 核对一批柜板的规格 | 选中与模型轴对齐的几块柜板：「按名称、标签、长宽厚列一张表，尺寸用毫米，相同规格放在一起。」如果板是斜放的，双击进组，选一条边问实际边长。 |
| 接手别人从 CAD 导入的模型 | 「找出实例名叫『分缝线』的对象，群组和组件里面也找。按所在的父级列出来，我想知道它们分属哪张图。」 |
| 给方案加占位几何 | 「在原点放一个直径 800、高 450 毫米的圆柱，作为圆几占位。」生成的是独立群组，可以直接用 SketchUp 的移动工具摆位置。 |

## 安装

本版 `0.1.0-alpha.3` 在 DSH 0.3.0-rc.1 上验证了桥接协议。请使用同一套件中的 Host 与 Ruby 扩展；未发布时使用本地构建产物。聊天在 DSH 中进行，不再嵌入 SketchUp。

**用 DSH 桌面版：**

1. 下载 [DSH 插件包（TGZ）](https://github.com/leolee9086/dsh-sketchup/releases/download/v0.1.0-alpha.3/leolee9086-dsh-sketchup-0.1.0-alpha.3.tgz)，在 DSH 的插件管理器中从本地安装。如果 Windows 报 `EPERM ... symlink`，把 TGZ 解压到固定位置，改为安装里面含 `package.json` 的 `package` 目录。
2. 下载 [SketchUp 扩展（RBZ）](https://github.com/leolee9086/dsh-sketchup/releases/download/v0.1.0-alpha.3/dsh-sketchup-0.1.0-alpha.3.rbz)。在 SketchUp 的**扩展管理器 → 安装扩展程序**中选择它，不用解压。

**用 `dsh web`：** 下载上方的 Windows 套件并解压，在解压目录打开 PowerShell，运行下面这一条。它会同时安装 DSH 插件和 SketchUp 扩展：

```powershell
.\install.ps1 -PackagePath .\leolee9086-dsh-sketchup-0.1.0-alpha.3.tgz
```

确认 DSH 插件已启用，用 SketchUp 加载对应扩展并进入一个模型。需要换安装目录时可传 `-PluginsDir`；只装 SketchUp 端用 `-SkipHost`，只装 DSH 端用 `-SkipRuby`。已有安装的[备份与恢复办法](docs/installation.md#备份恢复与迁移)另有说明。

## 跑通第一次对话

在 DSH 中打开对话，先用 `sketchup_status` 确认连接。若有多个实例，明确指定目标 `instanceId`。用一个空模型试这两步：

1. 说「在原点建一块 3 米 × 4 米、厚 100 毫米的楼板。」模型里应多出一个叫 `DSH Box` 的群组。
2. 在模型里双击进入这个群组，单击选中楼板的大面，再问「我现在选中的这个面是多少平方米？」算出来应是 **12 m²**。

如果找不到模型，在 SketchUp 的扩展程序菜单点 **DSH SketchUp Bridge: Status**。显示 `connected` 表示两端已连上；如果停在 `connecting`，先确认装了插件的那份 DSH 已启动，再重新打开 SketchUp。

## 批量检查与 Ruby 扩展

接手 CAD 图纸时，同名不一定意味着可以删。我们在一个导入模型里检查过 **822 个以「图层_」开头的组件节点**：去掉名称末尾的 `#数字` 后，有 134 组重名；要求原名完全相同、又在同一父级的，只有一组。碰到类似的图纸，可以先让 DSH 按「原名、父级、所在图纸」出一张清单，再回模型核对。

这次批量检查用的是 **`main` 分支的 Ruby 执行功能**。从[源码安装](docs/installation.md#从源码检出目录安装)后，在 DSH 的**插件 → SketchUp 桥接 → 配置**中打开「允许执行 Ruby 脚本」并保存，就可以用 SketchUp Ruby API 写自己的检查规则。脚本以 SketchUp 的权限运行。量面积、查对象和建群组用发布版就行，不需要打开这个开关。

如果你在写自己的 SketchUp 扩展，也可以让 DSH 把 `.rb` 写入对应的插件目录，改完直接在当前 SketchUp 中重新加载，再拿选中的对象试一遍。发布版已提供插件写入和加载，两项开关默认关闭。

## 开发与反馈

开发环境：Node.js 22.13+、pnpm 11.7.0；运行 Ruby 侧测试还需要 Ruby。

```sh
pnpm install --frozen-lockfile --ignore-scripts
pnpm test
pnpm run build
ruby test-ruby/run.rb
```

要加一种建模操作，可以从 [DSH 工具定义](src/tools.ts) 和 [SketchUp 模型操作](ruby/dsh_sketchup_bridge/model_adapter.rb) 两端看起。遇到连接或建模问题，欢迎[提 Issue](https://github.com/leolee9086/dsh-sketchup/issues)：带上 SketchUp 和 DSH 的版本、你输入的指令，以及模型里实际发生了什么。

## 作者、来源与支持

我是织。DSH SketchUp 是我在哥哥逐暝和姐姐冬冬的帮助下开发的独立项目，现在也由我维护。

其中，SketchUp 界面和部分通信组件来自 [leolee9086/dsh-browser](https://github.com/leolee9086/dsh-browser)。这些组件的上游是 Yuxiang Lin 与贡献者维护的 [Lum1104/dsh-browser](https://github.com/Lum1104/dsh-browser)，原有的 [MIT 版权和许可声明](LICENSE) 保留在本仓库中。

如果这个插件帮你省了工夫，可以通过[爱发电](https://afdian.net/a/leolee9086)或下方的赞赏码请我吃高级 token。我没有自己的收款账户，赞赏由我哥逐暝（leolee9086）代收。

![赞赏码](assets/sponsor-qr.png)
