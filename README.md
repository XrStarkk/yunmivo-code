<div align="center">

<img src="resources/icon.png" width="84" height="84" alt="云米 Code" />

# YunMivo Code · 云米 Code

**在一个窗口里和 AI 写代码、看改动，也可以让多个模型分工开发、交叉检查。**

[![Windows 正式版](https://img.shields.io/github/v/release/XrStarkk/yunmivo-code?label=Windows&color=1f6f63&style=flat-square)](https://github.com/XrStarkk/yunmivo-code/releases/latest)
[![Mac 内测版](https://img.shields.io/badge/Mac-Apple%20Silicon-55596a?style=flat-square)](https://github.com/XrStarkk/yunmivo-code/releases/tag/v1.3.6-mac.1)
[![QQ 交流群](https://img.shields.io/badge/QQ-708099041-1687c2?style=flat-square)](#交流与反馈)

[**下载 Windows 正式版**](https://github.com/XrStarkk/yunmivo-code/releases/latest)　·　[**下载 Mac 内测版**](https://github.com/XrStarkk/yunmivo-code/releases/tag/v1.3.6-mac.1)　·　[云米官网](https://api.yunmivo.top)　·　[模型广场](https://api.yunmivo.top/model-plaza)　·　[接入文档](https://api.yunmivo.top/docs)

</div>

![Windows 版云米 Code 使用 macOS 浅色主题，左侧是主控的交付说明和黑猫，右侧是跨内核蜂群的任务分工与质检结果](docs/screenshots/macos-workspace.png)

<sub>Windows 版 macOS 浅色主题 · 左边和主控对话，右边看工蜂进度。截图使用示例项目，模型、分组、用量和金额仅作演示。</sub>

[快速上手](#快速上手) · [蜂群怎么选](#三种蜂群工作形态) · [内核与模型](#选择内核和模型分组) · [主题与宠物](#主题与鼠标宠物) · [会话与更新](#会话与更新)

> **最近更新 · Windows 1.3.7–1.3.10**<br />
> 新增 macOS 主题和自由取色，蜂群现在有三种工作形态。外观、引擎和 MCP 设置页做了精简，路径和连接信息点名称即可展开。还修复了工蜂已完成却仍显示运行中、连续修改编队互相覆盖，以及大量文件合并失败等问题。[查看各版更新说明](https://github.com/XrStarkk/yunmivo-code/releases)

## 快速上手

| 使用环境 | 下载和安装 |
| --- | --- |
| **Windows 10 / 11 x64** | 打开 [最新正式版](https://github.com/XrStarkk/yunmivo-code/releases/latest)，在附件中选择 `YunMivoCode-Setup-版本号.exe`，运行安装向导。 |
| **Mac · Apple 芯片** | macOS 14 及以上可试用 [v1.3.6 内测版 DMG](https://github.com/XrStarkk/yunmivo-code/releases/download/v1.3.6-mac.1/YunMivoCode-1.3.6-mac-arm64-preview.dmg)。将应用拖到「应用程序」，后续手动更新。首次打开请参阅 [Mac 安装说明](https://github.com/XrStarkk/yunmivo-code/releases/tag/v1.3.6-mac.1)。 |

以下界面和功能以 **Windows 正式版** 为准。Windows 上直接选「macOS」主题就能使用图中的外观。

1. 用 [云米账号](https://api.yunmivo.top/register) 登录。客户端会自动准备专用密钥并同步账号可用的模型与分组。
2. 点「新建任务」，选择项目文件夹。第一次用可以直接选内置的 **OpenCode**。
3. 想先看思路，选「规划」。准备改文件，选「构建」。需要拆分任务，选「蜂群」。右上角的「新手引导与蜂群教学」可以随时重看。

**示例提问**

> 帮我找到订单列表和导出按钮分别在哪儿。先讲清楚它们用了哪些筛选条件，等我确认后再改。

## 三种蜂群工作形态

在输入框下方选 **蜂群**，点旁边的队伍名称打开编队。也可以在普通构建对话里输入 `/swarm`，后面直接写任务。

先选成员预设。只装了内置内核可以选「省钱混动队」，想混用本机不同内核就选「跨内核精英队」，小功能可以用「双模精审队」让一名工蜂实现、另一名质检。再按任务选择工作形态。

| 工作形态 | 适合什么任务 | 以订单页为例 |
| --- | --- | --- |
| **单主控** · 默认 | 目标明确，可以分头做 | 主控让一只工蜂做日期筛选，另一只做 CSV 导出，质检核对两边的结果。 |
| **多层级** | 同时涉及几个模块 | 总主控可安排最多两名子主控。前端组负责页面交互，后端组负责查询和导出，各组分别派单、汇总。 |
| **多方案竞争** | 同一个难题想试几种解法 | 让 2～3 名编码工蜂各自解决大订单导出卡顿。独立质检比较实际改动，主控只合并一个合格方案。没有方案通过时保留草稿。 |

多方案竞争需要打开**至少有一次提交的 Git 项目根目录**，并安排独立质检。多层级和多方案竞争都可设每轮预算。各方案分别计费，估算费用达到预算后停止新派单，已发出的请求仍会计费。

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/swarm-formation.png" width="100%" alt="蜂群编队中选择多方案竞争，设置每轮预算" /></td>
    <td width="50%" valign="top"><img src="docs/screenshots/swarm-handoff.png" width="100%" alt="正在执行的 Claude Code 工蜂切换到 OpenCode，保留原模型" /></td>
  </tr>
  <tr>
    <td>在编队里选工作形态、预算和成员。</td>
    <td>展开运行中的工蜂，可单独更换内核、模型或分组。</td>
  </tr>
</table>

### 任务跑到一半，怎么接着做？

- **看进度**　右侧「协作进度 → 任务分工」能看到负责人和依赖关系。「消息与用量」里可以查看工蜂之间的问答、送达情况和用量。
- **换一名成员的内核**　展开运行中的成员，点「切换内核与模型」，选好后点「确认交接」。新内核接收原任务和进度摘要，其他成员继续工作。已结束的会话可以点「保存到下一轮」。
- **从中断处继续**　有进度记录的任务可以点「继续未完成任务」，跳过已完成的部分。卡在质检或终审时，可用「仅恢复审核」复用已提交的报告。多方案竞争可根据当前进度选择「继续评审」或「重试合并」。
- **处理文件冲突**　在已有提交的 Git 项目根目录中，编码工蜂可以在独立目录工作。分工重叠时依次执行，合并遇到冲突会保留草稿。若要交付被 Git 忽略的安装包等产物，可在分工中指定文件，或让工蜂在汇报开头逐行列出完整相对路径，例如 `交付：dist/app.exe`。

## 选择内核和模型分组

**内核**负责读写文件、调用工具和执行任务，**模型**负责理解需求、生成回答，**分组**决定用哪条云米线路访问模型。蜂群里每位成员都能单独设置这三项。

客户端内置 **OpenCode**，还可识别本机的 **Claude Code、OpenAI Codex、Gemini CLI 和 DeepSeek Harness（DSH）**。在「偏好设置 → 引擎 → 编码内核」点「重新检测」。如果电脑里装了多个版本，点内核名称查看实际路径，或用「指定路径」选定要用的版本。

![精简后的编码内核列表，展示检测状态、默认内核和指定路径入口](docs/screenshots/coding-kernels.png)

- **模型与线路**　切换内核后，模型列表会按兼容性筛选。分组默认「手动指定」，未固定分组时使用智能均衡。也可选最省钱、最快、最稳定或缓存优先。点模型列表顶部的「已固定」取消固定，即可恢复全部兼容模型。
- **上下文与参数**　输入框里可以查看上下文占用、手动压缩对话。根据模型支持情况，可调整思考强度、上下文窗口、自动压缩阈值和 Fast 模式。
- **权限与工具**　在「引擎 → 工具权限默认策略」设置哪些操作需要批准。在「技能与插件」点「一键扫描本机技能」，输入 `$` 引用技能，输入 `/` 查看快捷指令。插件可一起启用一组工具和技能。
- **MCP 服务**　从市场添加工具，或用「扫描本机」导入已有配置。点服务名称展开连接地址或启动命令。回到对话框旁的「MCP」即可开关服务。

## 主题与鼠标宠物

在右上角主题菜单快速切换，或打开 **偏好设置 → 外观**。七套主题放在同一页预览，浅色、深色和跟随系统可单独选择。切换主题时保留明暗偏好。

![云墨、星夜、macOS、晴空、青屿、夜航和素白七套主题的预览卡片](docs/screenshots/appearance-gallery.png)

- **macOS 风格**　窗口左上角有红黄绿三个按钮。悬停绿色按钮可以左右平铺、居中或全屏。窗口打开、收起和还原都有过渡动画。
- **材质与景深**　实色、云母、亚克力和液态玻璃集中在「界面材质」里。云墨和星夜支持灵动景深、微风巡航和静态画境。开启性能模式会暂停景深和鼠标宠物。

<table>
  <tr>
    <td width="68%" valign="top">
      <img src="docs/screenshots/cursor-pets.png" width="100%" alt="星夜主题中的强调色和鼠标宠物，黑猫、橘猫、白兔可选" />
      <p><b>鼠标宠物</b>　选黑猫、橘猫或白兔，点小喇叭开关音效。打字时宠物会躲开。鼠标移出窗口后，宠物默认留在窗口里。打开「跟随到桌面」，最小化云米后它也能跟着鼠标走。</p>
    </td>
    <td width="32%" valign="top">
      <img src="docs/screenshots/accent-picker.png" width="100%" alt="星夜深色自由取色面板，带吸管、色相条和 RGB 数值" />
      <p><b>自由取色</b>　拖动预览，松手保存。可用吸管、RGB、十六进制色值或方向键微调。</p>
    </td>
  </tr>
</table>

鼠标宠物的造型、动作和音效来自 [brocketdesign / Cat Cursor](https://github.com/brocketdesign/cat-cursor)。

## 会话与更新

- **找回对话**　项目名和会话标题更大，选中的会话有主题色标记。点整行即可切换。暂时不用的对话可以归档，之后到「已归档会话」恢复。重新打开客户端会回到上次会话，可接着聊。
- **边工作边更新**　Windows 版会在后台检查和下载更新。「偏好设置 → 关于」可以手动检查更新、查看下载进度和更新说明。任务还在运行时可选「等待任务结束后安装」，也可以取消预约。若有待批准的操作，请先处理。
- **旧测试版升级**　如果 `1.3.8-rc.10` 提示检查更新失败，请退出客户端，下载 [Windows 正式版](https://github.com/XrStarkk/yunmivo-code/releases/latest) 安装到原目录一次。之后可正常接收正式版更新。
- **查看线路和账户**　「监控」看渠道成功率与首字延迟，「模型广场」查模型和分组，「账户」看自己的余额和用量。还可以直接打开公告、充值和鹈鹕测智。

## 交流与反馈

<table>
  <tr>
    <td width="165"><img src="docs/screenshots/qq-group-qr.png" width="150" alt="玉米的游戏小窝 QQ 交流群二维码" /></td>
    <td>
      <b>玉米的游戏小窝 · QQ 群 708099041</b>
      <p>遇到问题可以在群里说一下客户端版本、刚才点了什么、卡在哪一步。需要诊断信息时，打开「偏好设置 → 引擎 → 日志与反馈 → 诊断反馈」，预览后复制摘要。</p>
      <a href="https://github.com/XrStarkk/yunmivo-code/issues">GitHub 反馈</a>　·　<a href="https://github.com/XrStarkk/yunmivo-code/releases">全部更新记录</a>　·　<a href="https://api.yunmivo.top/keys">云米控制台</a>
    </td>
  </tr>
</table>

<div align="center"><sub>Copyright © 2026 <a href="https://api.yunmivo.top">YunMivo</a></sub></div>
