---
title: 给 Agent 配台电脑，用 Open Terminal 和 Orca 折腾个本地版 Dots / Muse / Grok Bot
date: 2026-12-19 21:00:00 +0800
categories: [Tech, AI]
tags: [tech, ai, computer-use, tailscale, orca, open-webui, open-terminal, docker, omp]
description: 厌倦了云端 Bot 的隐私隐患、暗中降智和处处拒答，用 Tailscale、Orca、Open WebUI、Open Terminal 和 OMP 搭了一套带 X11 桌面、共享 Chromium 和多机协同的本地 Agent 参考方案，整理选型思路、系统机制和落地踩过的坑。
---

这两年 Dots、Muse、Grok Bot 这类带执行环境的云端 Bot 看着挺诱人，真拿来当日常主力却越用越别扭。

最直接的是隐私问题。本地文档、代码仓库、网页登录态、带敏感信息的桌面截图，全往云端服务器塞，稍微沾点个人资料或私网环境的事根本不敢交给它。再一个是模型完全不透明，明明交着月费、界面也没变，用着用着突然开始敷衍降智，后台什么时候给你偷偷切成了廉价小模型根本无从查起。更烦的是真派活时处处掣肘，稍微复杂一点或者沾点敏感词的任务就摆出拒答姿态，碰上需要动本地软件、私网服务或者长时间跑脚本的活，直接两手一摊干不了。

前阵子在[昇腾 910C 上把 DeepSeek V4.1 Flash 跑顺]({% post_url 2026-12-10-ascend-910c-deepseek-v41-flash-deployment %})之后，模型和算力总算捏在了自己手里，不会莫名其妙被换芯降智，也少了那些无意义的拒答。干脆顺势自己攒一套本地版替代方案：用 Tailscale 组私网，找一台常年不关机的主机搭 Open WebUI + Open Terminal + OMP（[Oh My Pi](https://github.com/can1357/oh-my-pi)）给 Agent 配一台带桌面的独立电脑，再用 [Orca](https://orca.dev/docs) 把手头其他电脑串起来分工干活。

## 为什么选 Tailscale + Orca + Open Terminal + OMP

比起单纯接个本地聊天网页，这套组合跑顺之后有几个很实在的好处。

它给了 Agent 一台真正的完整电脑，同时又把风险关进了容器里。Open Terminal 听名字像个黑窗口，配好之后其实是一台跑着 Debian、带 XFCE 虚拟桌面、文件管理器、浏览器和全套命令行工具（Python、Git、`pixi`、`ripgrep`）的 Linux 电脑，原生就能跑 Computer Use 和 Chrome Use。我在里面打开网页登录账号，再交给 Agent 接着填表点按钮，不会抢主力机的鼠标焦点；想看它干到哪一步了，点开 Desktop 就能随时接手。更重要的是它本质上是 Docker 容器，不对宿主机暴露端口，只挂载专门划出来的工作目录，哪怕 Agent 把系统库删乱了、把环境折腾坏了，删掉重建一个容器就恢复干净，比让它裸奔在主力系统上安心得多。

数据、凭据和流量都能留在可控范围内。底层推理走自部署模型，工作文件和产物落在本地共享目录里，跨设备互联走 Tailscale 私网直连，不需要注册 Orca 云账号。容器里的 OMP 配置里也不用存裸 API Key，可以把鉴权统一收口在内部模型网关上；共享浏览器的调试接口也只监听容器回环地址，不往外映射端口。

接上 Orca 之后，从单 Bot 变成了多 Bot、多机协同。像 Dots 这类云端产品通常只能盯着一个 Bot 对话，任务一多全挤在同一条上下文里，也够不着你本地电脑上装的专业软件。用 Orca 把常开宿主机和手头其他电脑配对之后，可以同时开多个 Bot 和独立会话按任务分工：常开主机 24 小时挂着 Bot 跑日常杂活、网页自动化和定时巡检，笔记本合盖睡觉也不受影响；真要动某台电脑上装的专用桌面软件或本地 MCP，直接在 Orca 里切到对应主机开会话，命令和工具直接在目标电脑上执行。

## Open Terminal 里的系统环境：为什么天然适合 Computer Use

很多桌面自动化方案折腾到最后都卡死在操作系统机制上。Open Terminal 这个容器之所以顺手，关键在于底层两个现成的条件刚好踩在了点子上。

一个是它的虚拟桌面跑在 X11 上，而不是 Wayland。现代 Linux 桌面切到 Wayland 之后，合成器默认做严格隔离，跨进程截屏、枚举窗口坐标、往别的窗口注入键鼠事件处处受限，做 Computer Use 光绕权限就能耗掉半天。Open Terminal 在容器里用 `OPEN_TERMINAL_DESKTOP_MODE=virtual` 拉起来的 XFCE 会话走的是经典 X11，只要让 Agent 进程和桌面 Worker 拿到当前会话的 `DISPLAY` 和 `XAUTHORITY`，截取指定窗口、读写剪贴板、模拟输入，再加上补齐 Linux 无障碍框架 AT-SPI 直接读取 GTK 应用的控件树，整条桌面操作链路天然是畅通的。

另一个是容器自带了桌面版 Chromium，而且 Open Terminal 原生支持把浏览器设成 `personal` 模式并接入 Chrome DevTools Protocol（CDP）。在 XFCE 会话里随桌面起一个带持久化 Profile 的有界面 Chromium，把 Open Terminal 的 Browser 面板和 OMP 的 `browser.cdpUrl` 同时指到容器回环上的同一个 CDP 地址：

```yaml
environment:
  OPEN_TERMINAL_DESKTOP_MODE: virtual
  OPEN_TERMINAL_DESKTOP_ENVIRONMENT: xfce
  OPEN_TERMINAL_BROWSER_MODE: personal
  OPEN_TERMINAL_BROWSER_CDP_URL: "${CHROMIUM_CDP_URL:?set local CDP endpoint}"
  OPEN_TERMINAL_START_DIR: /home/user/workspace
  OPEN_TERMINAL_FILE_BROWSER_ROOT: /home/user/workspace
```

这样 Desktop 桌面、Open WebUI 的 Browser 面板和 OMP 三边看到的是同一个浏览器实例和同一批标签页。碰上带登录、二次验证或验证码的网站，人在 Desktop 里登一次，OMP 接着就能复用那个标签页，优先通过 CDP 查 DOM 定位元素、填表、点击再把页面结果读回来，只有在 DOM 拿不准或者碰到桌面客户端软件时才退回截图和 X11 / AT-SPI，比纯靠视觉坐标盲点稳得多。

如果你想参考着搭一套，软件分层和多机分工可以按这个思路来配：

```text
任意设备（经 Tailscale 私网直连，或按需配受保护的公网隧道）
  ├─ 浏览器访问 Open WebUI（跑在常开宿主机）
  │    ├─ ACP 对话框 / Terminal ── 内网转发到 Open Terminal 拉起 omp acp 或 TUI
  │    ├─ Desktop / Browser     ── 查看 XFCE（X11）桌面与共享 Chromium，随时接管
  │    └─ Automations           ── 跑定时巡检与只读监控任务
  │
  └─ 客户端访问 Orca（多机私网配对，无云账号）
       ├─ 常开宿主机：独立 Orca 服务端，复用 Open Terminal 的 OMP 与工作区，跑常驻 Bot
       ├─ 日常主力机：装 Orca 客户端当总控台，统一调度多台机器的会话与 diff
       └─ 专用执行机：按需接入带独显或本地软件/MCP 的电脑，各自承担重型任务

Open Terminal 容器（隔离网络，不向宿主机暴露端口）
  ├─ 浏览器控制：OMP browser  ── 容器回环 CDP ── 共享 Chromium（持久 Profile）
  ├─ 桌面控制：  OMP computer ── X11（DISPLAY / XAUTHORITY）+ AT-SPI 控件树
  ├─ 模型流量：  内部模型网关（收口 API Key）── 自部署模型服务
  └─ 公网出口：  独立受控代理（按需放行公网站点，拦截宿主机和内网段）
```

实际用起来，分工建议尽量清清爽爽：常开宿主机负责 24 小时待命、容器内浏览器/桌面自动化和定时巡检，日常推理默认走自部署模型，遇到拿不准的疑难问题可以在 OMP 里配一个带硬限额的云端 Advisor，平时不开、真需要复核时再用 `/advisor on` 按需调用；主力机拿 Orca 当总控台；其他带本地专业软件或独立算力的机器按需接入，各自在固定的杂活目录（比如 `Playground`）里用 `AGENTS.md` 约定按日期建子目录归档，正经改项目代码再回各自原仓库。

## 实际落地踩过的难点与技术细节

大方向搭起来不难，真正花时间的是把每一条链路从“看着通了”抠到“真的能可靠干活”。下面这些坑都是实际折腾出来的，照着搭时可以直接避开。

### X11 环境继承与容器重建覆盖

刚在 OMP 里把 [Computer Use](https://github.com/can1357/oh-my-pi/blob/main/docs/computer-use.md) 打开、把截图上限设成 `1600×1000` 时，发现人在网页 Desktop 里看着桌面好好的，OMP 进程却找不到屏幕。原因在于 OMP 有两个启动入口：在网页终端里起 TUI 是一条路，Open WebUI 通过 ACP 拉起 `omp acp` 是另一条路，在某个 Shell 里临时 `export DISPLAY` 另一边压根继承不到。

解决办法是把 TUI、ACP 和负责桌面操作的 Worker 全收进同一个启动包装器，启动时动态获取当前 XFCE 会话的 `DISPLAY` 和 `XAUTHORITY`，绝不照某一次截图写死 `:40`。另外如果容器启动脚本每次重建都会重新安装一遍 OMP，记得把恢复包装器和无障碍检查挂在安装步骤之后，不然重建容器时刚改好的入口会被直接覆盖回去。

### 后台点击“假成功”与补齐 AT-SPI

X11 接通之后，WebUI 里的 ACP 已经能准确截下 GTK 测试窗口，模型连窗口里特意放的验收码都能一字不差念出来。可发完点击命令，工具回报成功，测试程序却根本没收到这一下。分开对比了三种点法才把问题摸透：

| 操作方式 | 实测结果 |
| --- | --- |
| 对共享桌面窗口发后台点击 | 工具回报成功，GTK 测试按钮未触发 |
| 换到隔离显示环境把窗口提到前台再点 | 测试程序收到了点击 |
| 补装 Linux AT-SPI 无障碍支持，按控件操作 | 测试窗口收到了无障碍点击事件 |

根因是基础容器里默认没装 AT-SPI，桌面工具只能靠截图坐标硬点，在共享桌面上很容易落空。往启动配置里补上 AT-SPI 检查和 Chromium 无障碍启动参数后，OMP 就能读出控件树直接点按钮，测试网页的表单提交和 GTK 窗口的点击事件都拿到了真实回执。规则也建议一并写进 `AGENTS.md`：点完必须复核画面或读回 DOM 状态，没变化立刻停手，不许在原地连点；需要抢前台焦点前必须先确认。

### Open WebUI 预设撑爆上下文、自动标题和传图上限

调连续截图和长任务时，模型曾连续罢工过两次，症状看着差不多，查到底下完全是两回事。

头一次连续截两张图，内部模型网关的 Nginx 直接回了 `413`。图片转成 Base64 会膨胀三分之一，加上历史上下文很快撞穿默认请求体上限，把 `/v1/chat/completions` 的 `client_max_body_size` 适当放宽（比如调到 `8m`）后双图联测才通过。

第二次是长对话撞穿了后端 vLLM 的 524,288 token 上限（连 Prefill 固定保留的 1 个输出 token 都挤不出来）。查出问题对话才看清 Open WebUI 两条链路的区别：普通聊天预设的历史由 WebUI 自己拼接，默认压缩阈值设得很高（240,000 token），数据库里单条旧工具输出就能滚到两百多万字符；而走 `acp-omp` 是由 OMP 自己管上下文、做 90% 自动压缩和回合中压缩，长工具任务稳得多。后来我给普通预设单独把压缩阈值降到 64,000 token，旧工具结果单条截到 2,000 字符、总文本限 24,000 字符、旧截图不带，原报错分支切出来复测就通过了。另外走 ACP 的新对话在侧边栏如果一直显示“新对话”，是因为 ACP 没法替 WebUI 处理后台起标题任务，把管理员设置里的“外部任务模型”单独指回直连模型就行。

### 容器隔离网络出公网与反代细节

把 Open Terminal 放进隔离网络后，如果既想让它能拉 GitHub、装 PyPI 包，又不想让它乱碰宿主机和内网段，可以单独挂一条受控 HTTP(S) 出口代理。实战里踩过一个偏门的坑：宿主机 DNS 对部分站点同时返回了私有 IPv6 地址，导致代理误判成内网直接拦截，让代理出口强制走 IPv4 就能绕开。

在 Windows Docker Desktop 环境下套反向代理，还可能碰到证书没错却返回 403 的情况，原因通常是 Docker Desktop 把来访源 IP 改写成了 Docker 网关地址，按实际入口边界调整代理访问名单即可。要是还想在 Tailnet 之外访问同一套服务，没必要再多绕一层中转，直接在常开主机上跑 `cloudflared` 建 Cloudflare Tunnel 并套上 Access 认证就够干净。

### Orca 容器化、多机工具同步与日常打磨

把自带 Web 端的 Orca 服务端放进 Docker 时，默认的 Electron 无头模式在容器里很容易启动失败。翻了一下实现，完整发行包支持直接切到内置 Node 服务吐 Web 界面，不用为了迁就 Electron 去关 Chromium 沙箱。把它和 Open Terminal 拆成独立 Stack，只绑定 Tailscale 私网地址，再只读挂载 Open Terminal 里的 OMP 程序目录并共享工作区，升级或重启互不打架。

多台机器连进 Orca 之后，有三个细节很值得提前拎清。一是 Skills 和 MCP 要分开管：通用 Skills 适合收进统一的私有 Git 源并用软链接同步，省得几台机器攒出一堆重复副本；依赖本机桌面和进程的 MCP 搬不到公共服务上，而且 Orca 托管运行的代理未必会自动继承独立客户端里的全部 MCP 配置，需要在 Orca 设置里按执行主机逐台补登记。二是挂载共享文件不等于共享桌面会话：Orca 容器复用了 Open Terminal 的工作区和 OMP，但并没有共享里面的 X11 会话，XFCE 里的桌面操作仍归 Open Terminal 管，想让 Orca 自己操作某台电脑桌面要单独授权。三是原生聊天发截图：在 Orca 自己的聊天框里调 `orca bot reply --file` 会撞到 Slack 连接器的云登录提示，直接让 Bot 把 PNG 存到工作区再用 Markdown 嵌图，配对客户端就能免登录读出原图。

日常用 OMP 终端时，还可以顺手打磨几处小体验：写个小扩展把刷屏的读文件过程折成一行摘要，需要排查时按 `Alt+J` 或 `/steps` 用鼠标逐条展开看参数和输出，中途想插话按 `Ctrl+Q`；关掉主界面鼠标捕获把滚轮还给终端，并在 WebUI 粘贴截图后用 `/image` 把剪贴板里的图归档塞给当前 TUI 会话。另外 Windows 机器重启后偶尔会出现 Tailscale 显示绿灯、端口也能连上，但 Orca 在 WebSocket 握手前断开的情况，看到在线绿灯后还是进工作区实点一下才算稳。

## 写在最后

折腾完这一大圈，回头看其实是在做一件很朴素的事：把原本寄人篱下的云端黑盒，拆成自己看得见、改得动、管得住的本地系统。

云端 Bot 做得再花哨，模型、上下文和执行权终究攥在别人手里，哪天暗地里降智、收紧策略或者改了计费方式，用户除了换一家几乎没得选。现在推理模型在自己手里，日常杂活和网页自动化关在随时能推倒重来的容器电脑里，专业软件留在各自的主机上，靠 Tailscale 和 Orca 穿成一张网。哪一步点没点上、上下文什么时候压缩、什么时候按需请云端大模型复核一下，全是自己说了算。

模型以后还会一轮接一轮地更新换代，但只要这套本地隔离桌面和多机协作的骨架立住了，底下换上再强的新模型，接进来就能直接顺着这套环境干活，这大概才是折腾本地 AI 最踏实的地方。
