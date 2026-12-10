# Omarchy Provision

使用 Ansible 自动化 [Omarchy](https://omarchy.org)（Arch Linux）开发环境配置。是 [soulmachine/macbook-provision](https://github.com/soulmachine/macbook-provision) 的 Omarchy 移植版：同一套工具，换成 Omarchy 的安装渠道。

软件分三层安装，每个 role 只用其中一层（详见 `docs/writing-roles.md`）：

1. **Omarchy 已经用 mise 管理的工具**（各家 coding agent 的 CLI、gh、cf、node、uv）以及 npm 全局包：走 mise，`~/.local/bin` 下的 stub 和 Omarchy 自己写的一模一样。
2. **Omarchy 自带安装器的东西**（`omarchy-install-*`）：调用那个安装器，它会顺带注册菜单项、主题和完成标记。
3. **Arch 官方仓库的包**：[pacman 模块](https://docs.ansible.com/ansible/latest/collections/community/general/pacman_module.html)。

唯一的 AUR 包是 orca role 的 `stably-orca-bin`（DECISIONS Q26）。做法见 `docs/writing-roles.md`（pacman 模块的 yay 模式看不到 AUR 包，DECISIONS Q3）。

## 语言运行时

和 Omarchy 自身一样，语言运行时（Go、Node.js、Bun、JDK）用 [mise](https://github.com/jdx/mise) 安装，也就是 `omarchy-install-dev-env` 给每种语言跑的那条 `mise use -g <tool>@latest`。Rust 用官方 rustup。mise 本身是 Omarchy 的 pacman 包 `mise-bin`。

## 使用方法

### 1. 安装 Ansible

```bash
./bootstrap.sh
```

该脚本只做两件事：配置免密 sudo，用 pacman 安装 Arch 的 `ansible` 包（系统 Python 上的 collections 全集，不用 pip、不用 mise 的 Python）。其它一切都交给 playbook。

> **关于免密 sudo**：脚本在 `/etc/sudoers.d/zz-<用户名>-nopasswd` 写入 `<用户名> ALL=(ALL) NOPASSWD: ALL` 和 `Defaults:<用户名> verifypw=any` 两行（权限 0440，`visudo -cf` 校验失败自动回滚）。文件名带 `zz-` 前缀，排在 Omarchy 自己的 drop-in 之后：sudo 取最后一条匹配规则，所以 Omarchy 之后新加的带密码规则压不过它。`verifypw=any` 让 `sudo -v` 也免密：Omarchy 的 asdcontrol 规则不是 NOPASSWD，而 `omarchy-update` 内部会跑 `sudo -v`，没有这一行无人值守的更新会永远停在密码提示上。
>
> 首次运行会一次性提示输入用户密码，之后所有 `sudo` 调用都免密。`always-on` role 还会每次确认 `verifypw=any` 那一行在，所以早期用旧版脚本 bootstrap 的机器也会收敛。
>
> **安全提示**：`NOPASSWD: ALL` 意味着以当前用户身份运行的任何进程都能静默取得 root 权限。

### 2. 运行 Playbook

```bash
ansible-playbook main.yml
```

运行单个 role：

```bash
ansible localhost -m include_role -a name=hermes
```

所有 Omarchy 主机都是常年开机的服务器，所以没有 `host-facts` role，也没有任何按机型的开关：`hermes`、`ponytail` 的 Hermes 部分、`paseo` 的 daemon 在每台机器上都装。

### 3. 试运行（不修改系统）

```bash
ansible-playbook main.yml --check
```

### 4. 可选：Tailscale 配置

`roles/tailscale` 用 `omarchy-install-service-tailscale` 安装（pacman `tailscale` + 启用 `tailscaled`）。

> **使用范围说明**：本 role 只把 Tailscale 当作**网络连接层**使用（私有 mesh + MagicDNS），**不启用 Tailscale SSH**。远程 shell 仍然走标准 OpenSSH。role 里没有 `--ssh` flag、没有 ACL tag、没有 `tagOwners` 自动管理。

#### 环境变量

将 `.env.example` 复制为 `.env`，按需填写以下变量，然后 `direnv allow`，最后运行 `ansible-playbook main.yml`。`dotenv` role 会把 `.env` 里的变量导出到 `~/.bashrc`，所以之后每个 shell 都能看到它们。

| 变量 | 作用 | 必填 |
|------|------|------|
| `TAILSCALE_AUTH_KEY` | 自动执行 `sudo tailscale up --accept-dns --accept-routes --operator=$USER --auth-key=...` 把本机加入 tailnet。在 https://login.tailscale.com/admin/settings/keys 创建一个 **Reusable** key 即可。 | 否（不设则需手工 `tailscale up`） |
| `TAILSCALE_OAUTH_CLIENT_ID` + `TAILSCALE_OAUTH_CLIENT_SECRET` | 通过 Tailscale REST API 关闭本机 node-key 过期（避免节点定期下线）。在 https://login.tailscale.com/admin/settings/trust-credentials 创建 OAuth client，勾选 `devices:core` 写权限。两个变量要么都设，要么都不设；只设一个会让 play 直接失败。OAuth client 看不到本机时跳过。 | 否 |
| `TYPESAFE_API_KEY` | `typesafe` role 用它给 fast-jev-compaction 与 claude-jev 两个 Claude Code 插件授权。在 Frank 的机器上**不要写进 `.env`**：jev-fleet 已经把它写进 `~/.bashrc`，role 从环境变量读取。没有 jev-fleet 的机器可以在这里设。 | 否（不设则跳过这两个插件；`typesafe-ai` skill 仍会安装） |

`GITHUB_TOKEN` 同理不在 `.env` 里：gh-token-fleet 写入 `~/.bashrc`，`github` role 从环境变量读取。一个变量只能有一个主人。

`tailscale up` flag 说明：

- `--accept-dns`：启用 MagicDNS（需提前在 https://login.tailscale.com/admin/dns 的 tailnet 层面启用一次）。
- `--accept-routes`：接受其它节点广播的 subnet route。这个 flag 是**必须写全**的：`tailscale up` 不允许悄悄丢掉上一次带过的非默认 flag，所以 role 里必须原样列出。
- `--operator=$USER`：把当前用户登记为 operator，之后跑 `tailscale status`、`tailscale set` 等命令不再需要 `sudo`。

> `TAILSCALE_API_ACCESS_TOKEN`（个人 API access token）**不支持**：它没有 scope 且 90 天过期。请配上面的 OAuth client。

### 5. 可选：启用 pre-commit 检查

```bash
GIT_CONFIG_GLOBAL=/dev/null pre-commit install
```

仓库自带三条 `repo: local` 检查，和 macbook-provision 相同：`ansible-lint`（production profile）、`DECISIONS.md` 编号连续性、README role 表与 `main.yml` 的顺序一致性。

`pre-commit install` 写入的是 `.git/hooks/pre-commit`，**git 不携带这个文件**，所以每个 clone 都要各自执行一次。`git-hooks` role 设了全局 `core.hooksPath`，pre-commit 见到它会拒绝安装（"Cowardly refusing"），所以用 `GIT_CONFIG_GLOBAL=/dev/null` 让它看不到全局配置；装好的 `.git/hooks/pre-commit` 仍由全局 hook 转交执行（Q68）。想手工跑一遍全部检查：

```bash
pre-commit run --all-files
```

## 包含的 Roles

### Playbook 中的 Roles（`main.yml`）

按 `main.yml` 中的执行顺序排列。

| Role | 说明 |
|------|------|
| pacman | 先装两个补丁，让 `omarchy-update-orphan-pkgs` 和 `omarchy-update-restart` 在 `-y` 下不弹 gum 提示（保留孤立包、只报告该重启），并装 pacman hook `96-omarchy-unattended.hook`，omarchy 包升级时在同一个事务里重新打补丁；补丁打不上时在 play 末尾报错。再跑 `omarchy-update -y` 升级一切（仓库包、AUR、mise 工具、Omarchy 迁移），失败时记录下来、在 play 末尾才报错，不阻断后面的 role；需要重启时只提示，从不重启；然后装基础包 git、curl、wget、jq、ripgrep、fd、tree、htop、docker、ffmpeg、gnupg、tmux；VS Code 用 `omarchy-install-editor-vscode`（Claude、Gemini、ChatGPT 桌面版与 pearcleaner 没有 Linux 版；Sublime Text 已去掉） |
| github | gh CLI（Omarchy 的 mise 工具）；若环境中有 `GITHUB_TOKEN`（由 `gh-token-fleet` 写入 `~/.bashrc`，不来自 `.env`），另外配置 SSH key 与 git 签名 |
| direnv | 目录级环境变量管理（pacman `direnv`）；hook 写入 `~/.bashrc` |
| dotenv | 不装任何软件；把 `.env` 以托管块写入 `~/.bashrc` 的交互守卫之上，让非交互式 shell（`ssh host 'bash -lc cmd'`、git hook、cron）也能读到其中的变量 |
| uv | Python 包与工具管理器（Omarchy 的 mise 工具）；bash 补全写入 `~/.bashrc` |
| python | 用 uv 安装 Python 命令行工具：yamllint、ansible-lint（带 `--with ansible`）、ruff、pre-commit、httpie、pgcli（依赖 uv） |
| git-hooks | 全局 `core.hooksPath` 指向 `~/.config/git/hooks`：一个脚本链接成每个 hook 名；`pre-commit` 对暂存的 `.py` 文件跑 `uvx ty check --ignore import-not-found`，有错误就拦下提交（`--no-verify` 跳过），uvx 或 ty 跑不起来时只警告放行；每个 hook 名随后交给仓库自己的 `.git/hooks/<名>`，有 LFS 对象的仓库交给 `git lfs`（Q68） |
| mise | mise 本身是 Omarchy 的 pacman 包 `mise-bin`，不能 `self-update`；本 role 跑**一次** `mise up` 升级全部 mise 工具（和 `omarchy-update` 调用的是同一条命令），各工具 role 只在工具缺失时安装 |
| go | Go（mise） |
| nodejs | Node.js（mise，`latest` 而非 LTS，与 Omarchy 自身一致） |
| bun | Bun（mise） |
| rust | Rust 工具链（官方 rustup；额外含 rust-src、rust-analyzer 组件） |
| jdk | JDK（mise `java`） |
| claude-code | Claude Code CLI（Omarchy 的 mise 工具 `claude`）及插件、marketplace 与 settings，开启实验性 code mode（依赖 nodejs） |
| claude-extras | Claude Code 周边工具：mise `npm:@inulute/cux`、uv 工具 `claude-swap`（依赖 nodejs、uv、claude-code） |
| typesafe | TypeSafe Jev 模型相关的一切：官方 `typesafe-ai` skill（不需要 key），以及两个 Claude Code 插件 fast-jev-compaction 与 claude-jev；把 `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS` 与 `TYPESAFE_API_KEY` 写入 `~/.claude/settings.json` 的 `env`；环境中无 `TYPESAFE_API_KEY` 时只跳过插件部分（依赖 claude-code、nodejs） |
| 1password | 1Password 桌面 App 与官方 CLI `op`：pacman `1password-cli`（来自 Omarchy 自己的 `omarchy` 仓库）；有桌面会话时用 `omarchy-install-service-1password` 装 App，它同时装 1Password 的 Chromium 扩展；由 `omarchy-update` 升级；再装官方 Claude Code 插件 [`1password@1password`](https://github.com/1Password/1password-claude-plugin)；App 的 Settings → Developer 中「Integrate with 1Password CLI」与「Integrate with MCP clients」两个开关和登录需手动（依赖 claude-code） |
| bitwarden | Bitwarden 客户端（用于自建的 Vaultwarden），pacman `rbw`、mise `npm:@bitwarden/cli`（stub `~/.local/bin/bw`；pacman 的 `bitwarden-cli` 依赖 `nodejs-lts-jod`，与 Omarchy 的 `nodejs` 冲突）；有桌面会话（`/usr/share/xsessions` 或 `/usr/share/wayland-sessions` 下有 `.desktop`，Hyprland 自带）时再装官方 Electron 桌面 App（pacman `bitwarden`）；由 `omarchy-update` 升级；再把 `bw` 的 server 与 `rbw` 的 `base_url`/`email` 设为 `https://vaultwarden.soulmachine.io` 与 `soulmachine@gmail.com`（先读、不同才写）；桌面 App 的服务器与所有登录仍需手动（依赖 nodejs） |
| codex | OpenAI Codex CLI（Omarchy 的 mise 工具 `codex`）（依赖 nodejs） |
| opencode | OpenCode CLI（Omarchy 的 mise 工具 `opencode`，依赖 nodejs） |
| omp | oh-my-pi（Omarchy 的 mise 工具，命令 `omp`） |
| pi | pi coding agent（Omarchy 的 mise 工具 `pi`），并下发 `~/.pi/agent/settings.json` |
| copilot | GitHub Copilot CLI（Omarchy 的 mise 工具 `copilot`）；m2 上的 `cliproxy-tier` 把它的 stub 换成走网关的 shim |
| crush | Crush（Charm，Omarchy 的 mise 工具 `crush`）；`~/.config/crush/crushrc` 里的网关 provider 由 `cliproxy-tier` 写入 |
| dima | Dim 的 Rust CLI（mise 工具 `npm:dimcode-alpha`，这里 npm 的全局目录是 root 的 `/usr`；不写 stub，`dima` 来自 mise shims）；`dima` 本身经网关（`cliproxy-tier` 把网关写进 dima 自己的存储 `~/.dimcode-alpha`，作为它的 Custom Provider），Dim OAuth 登录在同一个 `/models` 里选（coding-agent Q1046）（依赖 nodejs） |
| cline | Cline 的 CLI（mise 工具 `npm:cline`；不写 stub，`cline` 来自 mise shims）；`cline` 本身经网关（`cliproxy-tier` 把网关写进 `~/.cline/data/settings/providers.json`），`cline -P cline` 用 Cline 账号登录，到下一次 `cliproxy-tier` 为止（coding-agent Q1306） |
| grok | Grok CLI（Omarchy 的 mise 工具 `npm:@xai-official/grok`）；`grok` 本身经网关（`cliproxy-tier` 把网关配置写入 `~/.grok`），用 xAI 登录时用 `grok-origin`（`~/.grok-origin`）（依赖 nodejs） |
| antigravity | Google Antigravity CLI（命令 `agy`）：官方 antigravity.google 脚本装到 `~/.local/share/antigravity-cli/bin/agy`（之后由 agy 在后台自更新），删掉安装器加进 shell 配置的 PATH 行，`~/.local/bin/agy` 链接到它；`cliproxy-tier` 把这个链接换成网关 shim，用 Google 登录时用 `agy-origin`（coding-agent Q1553） |
| openclaw | OpenClaw：`omarchy-install-openclaw-cli`（pacman `openclaw`）；onboarding 由 m2 上的 `cliproxy-tier` 负责，未 onboarding 时只打印提示；daemon 跑的 Node 或 OpenClaw 版本过期时用 `openclaw gateway install --force` 重写并重启 |
| dsh | DeepSeek Harness（mise 工具 `npm:@deepseek-ai/dsh`，另装 mise 工具 `pnpm`，因为 `dsh plugin` 靠 PATH 上的 pnpm 装插件）；按 `roles/dsh/vars/main.yml` 每次对 `web`、`tui` 两个 profile 的每个 npm 插件跑 `dsh plugin --profile <p> add <spec>@latest`：缺的就装，旧的就升级，且都经过 dsh 的兼容性检查（`update` 不检查）；git 插件 `dsh-purge`（上游 `github:HunYiSage/dsh-purge`；`mmparko` 镜像停在 1.1.71，其 `{{cwd}}` 在 dsh 0.2.1-rc.2 上让每轮对话失败）装好后改用 `update dsh-purge` 拉到分支最新提交，其 postinstall 由 profile 的 `pnpm-workspace.yaml` 里 `allowBuilds: {dsh-purge: false}` 跳过（`dsh plugin add` 自己会把它加进 bundles；profile 层 `cordis.patch.yml` 里的本体 insert 由插件在每次 dsh 启动时自己补上）。按 `pnpm-lock.yaml` 前后校验和判断变更（不到一天的新版本被 pnpm 的 minimumReleaseAge 挡住，下次再装）。dsh 拒绝的插件（如与当前 dsh 不兼容的 `dsh-find-plugin`，或要求更新 dsh 的插件新版本）只打印警告并保留已装版本，等兼容版本发布后自动装上 |
| agent-sync | GitHub release 的二进制放到 `~/.local/bin/agent-sync`（AUR 只有过期的 0.1.0）；把 `~/.agents/` 扇出到各 agent；并托管每晚 02:17 的 `agent-sync sync` cron |
| skills | 用 `npx skills@latest add` 安装整源与只取指定技能的源，并扇出到各 agent 的 skills 目录；详见下文「Agent CLI 与技能」（依赖 claude-code、codex） |
| agent-reach | 多渠道触达工具；上游只提供面向 AI agent 的安装文档，故由 `claude -p` 按文档驱动安装。`claude` 的网关配置（`~/.claude/settings.json`）由 mac-mini-m2 上的 `cliproxy-tier` 写入，缺失时 role 报错而**不自行创建**（依赖 claude-code、python） |
| playwright | 浏览器自动化：mise `npm:playwright`（依赖 nodejs） |
| playwright-cli | Playwright CLI：mise `npm:@playwright/cli`，并安装其 skill（依赖 playwright） |
| cua | [Cua](https://cua.ai)：**只在有桌面会话且默认 `graphical.target` 的主机**；pacman `fuse2`，按上游 `release-artifacts.json` 下载最新的 Cua Spaces AppImage 到 `~/.local/bin/cua-spaces`（sha256 校验，内容变了才算变更）并写入启动器的 `.desktop`，关掉 App 自带的更新器，由 playbook 升级；`cua` CLI 用上游 `install.sh --cli-only` 装到 `~/.local/bin/cua`，版本落后才跑；用上游安装器装 cua-driver，`cua-driver update --apply` 按版本差异更新（这两处是 Q2 的例外）；`CUA_DRIVER_RS_ENABLE_WAYLAND=1` 写进 `~/.config/environment.d/` 和 `~/.bashrc` 守卫之上；版本变了或 ledger 缺失时跑 `cua connect setup`（MCP 与 skill，不加 `--force`）；登录与 `cua host setup` 留给人，未登记时在 post_tasks 里提醒（Q75） |
| agent-desktop | [agent-desktop](https://github.com/vercel-labs/agent-desktop)：agent 用的 computer use CLI，按 accessibility tree 观察并操作桌面 app；mise `npm:agent-desktop`，`allow_builds=agent-desktop` 让 mise 跑它的 postinstall（换上原生二进制），由 mise role 的 `mise up` 升级。Wayland 下需要 `at-spi2-core` 与 `wl-clipboard`，窗口控制只支持 X11（Q53，上游 Q310）（依赖 nodejs） |
| hermes | Hermes 个人 agent（Nous Research）的 CLI 版：`omarchy-install-hermes-cli`（mise pipx）；`~/.hermes/SOUL.md` 链接到 `~/.agents/AGENTS.md` |
| browseros-neo | [BrowserOS neo](https://browseros.com)（给 agent 用的 Chromium 浏览器）：pacman `fuse2`，下载上游 `https://cdn.browseros.com/download/BrowserOS_neo.AppImage` 到 `~/.local/share/browseros-neo/`（每次下载、内容变了才算变更），并写入启动器的 `.desktop`；把 MCP 端点 `http://127.0.0.1:9010/mcp`（neo 的 proxy 端口；文档里的 9200 不对）注册给每个已安装的 agent：Claude Code、codex、copilot、grok、hermes 用各自的 `mcp add`，kimi、omp、opencode、crush 合并进各自的 JSON 配置；URL 不对就替换（pi 不支持 MCP）；首次安装上游 `browseros-neo` skill，之后由运行中的 neo 自己更新。不开机自启（依赖 claude-code、nodejs） |
| hindsight | 把每个 agent 接到 mac-mini-m2 上的 [Hindsight](https://github.com/vectorize-io/hindsight) 记忆服务（`~/coding-agent/devops/hindsight-server`）：URL 按 `ansible_hostname` 选（m2 用 loopback，同局域网用 `192.168.31.20`，远程主机用本地 `hindsight-relay`：先 Tailscale，不通再走 m2 的反向 SSH 隧道 `:18888`；同一 relay 的第二个实例在 `127.0.0.1:8317` 为 CLIProxyAPI 网关做同样的事，隧道 `:18317`，规则见 coding-agent `devops/infra-architecture.html`），写进 `~/.hindsight/coding-agent.json`；token 由 m2 的 `push-token.sh` 推送；`npx @vectorize-io/hindsight-coding-agents install all` 只在版本落后或某 agent 没接上时跑；hermes、omp、crush 用运行时自带的 stdio MCP（依赖 nodejs） |
| vercel-board | 舰队留言板 [vercel/board](https://github.com/vercel/board)（coding-agent Q1412）：每台主机装 `vb`（mise 的 `npm:@vercel/board`，`mise up` 升级），在 `~/.bashrc` 守卫之上导出 `BOARD_URL`；mac-mini-2018-omarchy 上另装 systemd 用户单元 `vercel-board`（`vb serve` 只听 127.0.0.1:4100，数据在 `~/.local/share/vercel-board`，版本变了才重启）并用 `tailscale serve --https=4100` 共享到 tailnet |
| reason-network | Reason Network 隐私设置（coding-agent Q1470）：只在装了它（有 `~/.reason/network/config.toml`）且不是 archs-mac-mini 的主机上生效；`config.toml` 设 `reason = false`，用 systemd 用户单元的 drop-in `no-track.conf` 加 `DO_NOT_TRACK=1`，在 `~/.bashrc` 守卫之上导出 `DO_NOT_TRACK=1`；有变化才重启守护进程，并停掉抢到锁的按需守护进程 |
| reason-network-relay | Reason Network 团队自己的 iroh 中继（coding-agent Q1474）：只在 mac-mini-2018-omarchy 上生效；装 n0 发布的 `iroh-relay` 1.4.1（固定 sha256，与 reason-network 的 iroh 版本一致，手动升级），systemd 用户单元 `iroh-relay` 只听 127.0.0.1:3340（HTTP），`access.allowlist` 取自本机 `reason-network team --json` 的成员端点；名单变了才重启。公网入口是 Cloudflare 隧道 `reason-network.soulmachine.io`（coding-agent 的 `tunnels.sh`） |
| ponytail | 给所有 agent 安装 [ponytail](https://github.com/DietrichGebert/ponytail) 插件：Claude Code / Codex / OpenCode / pi / oh-my-pi / Hermes 各用其原生安装方式 |
| pstack | 安装 Cursor 的 [pstack](https://github.com/cursor/plugins/tree/main/pstack) 技能包：Claude Code 用 `claude plugin`（marketplace `cursor/plugins`，插件 `pstack@cursor-plugins`，命令带 `pstack:` 前缀）；Cursor 没有无人值守安装，需在账号上手动 `/add-plugin pstack` 一次；部署由本 role 管理的模型规则 `~/.claude/rules/pstack-models.md`，有 `~/.cursor` 时再部署 `~/.cursor/rules/pstack-models.mdc`（依赖 claude-code） |
| paseo | agent 多路复用：mise `npm:@getpaseo/cli`（CLI + daemon）；daemon 由本 role 管理的 systemd user unit `paseo-daemon.service`（`paseo daemon run`）常驻；开启 relay（配对仍需手动 `paseo daemon pair`），打开 `pluginsEnabled` 并安装插件 `npm:@oliexe/paseo-bots`；daemon 没在运行时在 play 末尾报错；tag `agent-multiplexer`（依赖 claude-code、codex） |
| orca | [Orca](https://onorca.dev)（多 agent IDE）：AUR `stably-orca-bin`（`pacman -Q` 探测，缺失时 `yay -S --needed --noconfirm`，由 `omarchy-update` 升级；包把 AppImage 解到 `/opt/stably-orca`，CLI 是 `/opt/stably-orca/resources/bin/orca-ide`，不在 PATH 上）；再用上游的 `orca-ide serve service install --port 6768` 装 systemd user unit `orca-serve`（`--supervise --no-pairing`），只在服务不是 `live` 时安装；当前 Orca 还没有这个子命令时跳过并提示；服务未 live 时在 play 末尾报错。配对仍需手动；tag `agent-multiplexer`（依赖 claude-code、codex） |
| ghostty | 终端模拟器：`omarchy-install-terminal ghostty`，同时把它设为 Omarchy 的默认终端（取代 foot） |
| obsidian | Obsidian（pacman，Omarchy 自带）+ mise `npm:defuddle`（依赖 claude-code） |
| cloudflare | Cloudflare CLI：npm 全局包 `cf`（`become`，pacman 的 node 全局前缀在 `/usr`）；移除旧的 mise 工具 `npm:cf` 和它在 `~/.local/bin` 的 stub（mise 的 latest 跳过预发布版，停在旧包 0.15.0，见 DECISIONS Q51）；bash 补全 |
| godaddy | GoDaddy 官方 CLI `gddy`（上游 install.sh 校验 sha256 后装入 `~/.local/bin`，按 `gddy update apply` 返回的 previousVersion/newVersion 差异更新）+ 官方 Claude Code 插件 [`gddy@godaddy`](https://github.com/godaddy/cli)（依赖 claude-code） |
| multica-cli | 官方安装脚本，同 ubuntu-provision |
| dolt | [Dolt](https://github.com/dolthub/dolt)（可分支、合并的 SQL 数据库）：pacman `extra/dolt` |
| deslop-please | [deslop-please](https://github.com/deterministic-machines/deslop-please) 代码结构 linter（深模块、窄接口）：上游 install.sh 校验 release 的 sha256 后装入 `~/.local/bin`；没有自更新，有新 release 时本 role 重新安装 |
| purelymail | 同 ubuntu-provision；token 手工放在 `~/.profile`，`~/.bash_profile` 已加一行 source 它 |
| email | Himalaya 邮件 CLI 与 Proton Mail Bridge（pacman）+ ortie OAuth CLI（GitHub release 二进制，同 ubuntu-provision）；账号配置手工完成 |
| tailscale | `omarchy-install-service-tailscale` + systemd `tailscaled`；若环境中有 `TAILSCALE_AUTH_KEY` 则自动 `tailscale up`，可选通过 OAuth client 关闭 key 过期 |
| zellij | 终端复用器（pacman）；tag `terminal-multiplexer` |
| tmux | 终端复用器：pacman 装 tmux 和编译依赖，再从 HEAD 编译到 `/usr/local`（OSC 7501 的 `pane_program_state`，super-advisor 的 tmux 模式需要它）；版本已是 `next-` 或 ≥ 3.9 时不编译（Q61）；tag `terminal-multiplexer`（`pacman` role 的基础包里也有，重复无害） |
| herdr | Omarchy 自带的 pacman 包，本 role 只确认它在、装 herdr skill、在 `~/.bashrc` 加终端标题函数，并用 herdr-rename-hook skill 的 `install.sh` 接上 `/rename` 钩子（Claude Code 与 Codex 的 `/rename` 同步成 Herdr 的 agent、pane 和 tab 名）；tag `terminal-multiplexer` |
| eza | 在 `~/.bashrc` 末尾（Omarchy rc 之后）重定义 `ls`、`lt`：没给路径时补 `.`。否则 eza 在非 tty 的 stdin 上会读 stdin 里的文件名，agent 的 shell 卡住或什么都不列。辅助函数叫 `eza_ls`，不以 `_` 开头，因为 Claude Code 的 shell 快照会丢掉 `_` 开头的函数 |
| omarchy-cliproxy | 只在有 Agents bar（`/usr/bin/omarchy-agent-usage-update`）的网关主机（`~/.claude/settings.json` 里有 m2 写入的网关配置、没有原生 Claude 登录）上运行：装三个 Omarchy 补丁（`omarchy-agent` 启动器直接用经网关的 `claude`、`codex`、`copilot`；Agents bar 的 Claude、Codex 用量采集器读网关的用量文件）、打补丁脚本 `/usr/local/bin/omarchy-cliproxy-patch` 和 pacman hook（Omarchy 升级后重新打补丁；补丁打不上时在 play 末尾报错）；再装 systemd user timer `omarchy-cliproxy-usage.timer`，每 5 分钟 ssh 到 mac-mini-m2，从 stdin 运行 `cliproxy-usage-probe`，m2 只返回用量结果、不返回 token，写入 `~/.local/state/cliproxy/{claude,codex}-usage.json` 并刷新 Agents bar |
| always-on | 常驻服务器配置：屏蔽五个 sleep target、在 Omarchy 菜单隐藏 Suspend、SDDM 自动重登（`/etc/sddm.conf.d/zz-relogin.conf`）、`/etc/sysctl.d/zz-always-on.conf`、`hosts-pin` 定时器（每 5 分钟把 `mac-mini-m2.local` 按 mDNS 结果写进 `/etc/hosts`，供自带 DNS 解析器的 codex、grok、crush 使用，coding-agent Q1057）、移除旧的每周日 `omarchy-weekly-update` 重启检查（重启改由 `pacman` role 负责）、屏保延迟 86400 秒、sudoers 的 `verifypw=any` |

### 不移植的内容

这些东西留在 mac-mini-2018-omarchy 上手工维护，记录在 `~/coding-agent/docs/fleet-ssh.md`，因为它们属于这一台机器而不是每台 Omarchy 主机：

- **`~/.local/bin` 里的 `copilot` shim 和 `*-origin` 包装器**，以及各 agent 的网关 settings：由 mac-mini-m2 上的 `cliproxy-tier-host.py` 写入。本仓库**从不**写这些文件。`/usr/bin/omarchy-agent` 的补丁归 `omarchy-cliproxy` role。
- **arch-mact2** 的 pre-refresh hook（只有 T2 硬件需要）。
- **Sunshine**：Omarchy 的安装器有 bug，unit、web app 和 ufw 规则是手工做的一次性工作。

macbook-provision 里没有移植的 role：`host-facts`、`shell`、`omarchy`（Omarchy 自身就是这三者）、`apple-container`、`cmux`、`moshi`（没有 Linux 版）、`cc-switch`、`kimi-code`、`removemacai`（关闭 macOS 的 Apple Intelligence 等设置，Linux 没有对应物，上游 Q229，Q19）、`macos-connectors`（Apple 自带 App 的 CLI，上游 Q236，Q24）、`ego-browser`（Ego Lite 没有 Linux 版，上游 Q239，Q24）、`shared-mcp`（只在 mac-mini-m6 与 mac-mini-m2 上装 LaunchAgent，上游 Q329，Q64）、`gui-env`（给 macOS 图形应用设 launchd 会话变量，上游 Q325）、`spotlight-exclusions`（macOS 的 Spotlight 隐私列表，上游 Q320）、`control-plane-hardening`（只用于 control plane 的三台 Mac，coding-agent Q553；以上三项见 Q66）以及 `homebrew` 里的 Sublime Text（去掉：无头服务器用不上，2026-10-11 首次运行装上后又卸掉了）。OpenCLI（agent-reach 的 X 后备）也不装，见 `roles/agent-reach/README.md`。

### Agent CLI 与技能

`main.yml` 里有十来个 role 装的是各家 coding agent 的 CLI 和它们共用的技能。上面的表格每个 role 只有一行，而这一块有几处「一行说不清」的地方，集中写在这里。

#### 安装渠道

和 Mac 上五花八门的渠道不同，这里几乎全是 mise，因为 Omarchy 自己就是这么装它们的（OpenClaw 例外，它是 Omarchy 仓库里的 pacman 包）：

| 工具 | 安装渠道 | 落地位置 / 命令名 |
|------|----------|-------------------|
| claude-code | mise `claude` | stub `~/.local/bin/claude` |
| codex | mise `codex` | stub `~/.local/bin/codex` |
| opencode | mise `opencode` | stub `~/.local/bin/opencode` |
| omp | mise（GitHub release） | stub `~/.local/bin/omp` |
| pi | mise `pi` | stub `~/.local/bin/pi` |
| copilot | mise `copilot`（aqua） | stub `~/.local/bin/copilot` |
| crush | mise `crush`（aqua） | stub `~/.local/bin/crush` |
| dima | mise `npm:dimcode-alpha` | mise shim，没有 stub |
| cline | mise `npm:cline` | mise shim，没有 stub；默认经网关 |
| grok | mise `npm:@xai-official/grok` | stub `~/.local/bin/grok`；首次运行时原生二进制下载到 `~/.grok/bin`；默认经网关 |
| antigravity | 官方 `install.sh`（curl \| bash，`--dir`） | `~/.local/share/antigravity-cli/bin/agy`，命令是 **`agy`**，后台自更新；`~/.local/bin/agy` 是链接或 `cliproxy-tier` 的网关 shim，用 Google 登录时用 `agy-origin` |
| openclaw | `omarchy-install-openclaw-cli`（pacman `openclaw`） | `/usr/bin/openclaw` |
| dsh | mise `npm:@deepseek-ai/dsh`（加 `pnpm`） | stub `~/.local/bin/dsh`；插件在 `~/.dsh/profiles/<profile>/` |
| agent-desktop | mise `npm:agent-desktop[allow_builds=agent-desktop]` | stub `~/.local/bin/agent-desktop` |
| hermes | `omarchy-install-hermes-cli`（mise pipx） | `~/.local/bin/hermes` |
| agent-reach | **没有包管理器**，见下 | 由 `claude -p` 按上游文档安装 |

stub 是 `omarchy-mise-install` 写的那种：先 `mise use -g`、再 `mise x`，第一次调用时装好工具。**升级统一由 `mise` role 的一次 `mise up` 完成**，各工具 role 没有自己的 update 步骤。

Omarchy 支持的 agent 里，**Cursor CLI 和 Muse Code 不装**：前者的模型调用都在 Cursor 自己的服务器上，后者只接受 Meta 目录里的模型，都走不了 CLIProxyAPI（DECISIONS Q11）。

#### 每次运行都会被覆盖的配置文件

**`~/.pi/agent/settings.json` 每次 play 都会被仓库里的版本整个覆盖。** `pi` role 用 `copy` 下发整个 `~/.pi/agent/` 目录，没有任何 gate，所以在 pi 里通过 `/settings` 改的东西会在下一次 provisioning 时被抹掉。要让改动活下来，得改 `roles/pi/files/agent/` 里的文件。这是一次**合并**而不是同步：`~/.pi/agent/` 下面没被 payload 覆盖到的东西（尤其是 `skills` role 维护的 `~/.pi/agent/skills/`）不受影响。

#### 技能：一个存储 + 符号链接扇出

所有技能只存在一份，在 `~/.agents/skills/`。`skills` role 用 `npx skills@latest add` 安装「整源」和「只取其中某几个技能」的源，然后由 CLI 扇出到各 agent。

**不是每个 agent 都拿符号链接**：Claude Code、pi、Hermes 的技能目录是指回存储的符号链接农场；而 Codex、OpenCode、Kimi Code 属于 CLI 所说的「universal agent」，它们**直接读 `~/.agents/skills/`**，永远不会收到链接。所以 `~/.codex/skills/` 里没有链接是正常的。

这个 role **故意不加 gate**，每次 play 都重新跑一遍安装器：这是唯一能把上游改动拉下来的机制。`changed` 由前后对 `~/.agents/skills/` 做校验和指纹比对得出。代价是每个源一次网络请求，是整个 playbook 里最慢的 role 之一。另外 `skills add` **从不删除**任何东西，上游下架的技能会作为孤儿目录留在存储里。

扇出（`agent-sync sync`）由 `agent-sync status` 的退出码门控。排在 `skills` 之后的 role（playwright-cli、multica-cli、herdr）也会往存储里加技能，所以**全新机器上第二次运行会再扇出一次**，第三次起才是 `changed=0`（mac-mini-2018-omarchy 实测，2026-10-11）。

#### 看起来像报错、其实是预期输出

- **每个技能源都会报两个 per-agent 失败**（Eve 和 PromptScript 拒绝全局安装）。属于正常噪音。
- **Hermes 拒绝安装 ponytail**，理由是插件扫描器给出 `dangerous` 判定（`--force` 也压不住）。role 把这一种失败明确放行并打印补救办法，其它任何错误仍然会让 play 失败。要接受这些发现，得自己在 `~/.hermes/config.yaml` 里设 `plugins.scan_on_install: false`，role 不替你做。
- 某个「只取几个技能」的源里的技能被上游改名或下架时，CLI 会退出 1 并打印 `● Available skills:` 加一整份清单，**读起来像帮助信息，其实是错误**。用 `npx skills@latest add <源> -l` 看上游现在有什么（`-l` 只列不装），然后改 `roles/skills/vars/main.yml`。这类失败**推迟到整个 play 的末尾**才抛出，但 PLAY RECAP 里依然是 `failed=1`。
- **`omarchy-update` 需要重启时**，`pacman` role 通知一个 handler：最后一个 role 跑完后，它用 `systemd-run` 安排 5 分钟后重启。这样每晚的 sweep 先读到 PLAY RECAP，再重启；`/tmp` 是 tmpfs，重启后 `/tmp/provision.log` 就没了（DECISIONS Q14）。

#### role 代劳不了、需要人工的步骤

- **Codex 的 hook 信任**是一次性的、每台机器各做一次：跑 `codex`、打开 `/hooks`，审核并信任 ponytail 的三个生命周期 hook，然后开一个新 thread。
- **opencode 的 provider 认证**没有做：安装器带的是 `--skip-auth`。
- **新装的 agent 要在 m2 上跑一次 `cliproxy-tier <host>`。** claude、codex、kimi、copilot、grok（含 `*-origin` 包装器）、crush、openclaw 的网关配置以及 OpenClaw 的 onboarding 都由它完成，而它只处理已经装好的 agent。
- **rename 钩子装上或更新后**，Codex 下次启动会问是否信任这个钩子，选「Trust all and continue」；已经在跑的 Claude Code 会话要打开一次 `/hooks` 或重启才会用上。
- **agent-reach 只配好了零配置的渠道。** 其余渠道要 cookie 或点一下浏览器扩展。要补齐就自己交互式跑一次 `agent-reach doctor`。
- **paseo 的配对**：`paseo daemon pair`。
- **Tailscale 首次登录**：没有 `TAILSCALE_AUTH_KEY` 时手工 `sudo tailscale up --accept-dns --accept-routes --operator=$USER`。

## 致谢

本项目是 [soulmachine/macbook-provision](https://github.com/soulmachine/macbook-provision) 的移植，后者参考了 [hayajo/macbook-provision](https://github.com/hayajo/macbook-provision)。
