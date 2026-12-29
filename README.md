# AppNexus

**AppNexus —— Ubuntu 应用枢纽**：一个面向 Ubuntu 26.04 的 GTK4 / libadwaita 桌面应用，把分散在 APT、Snap、Flatpak、AppImage、浏览器 Web 应用、Firefox PWA、Steam 与手动安装目录里的应用收拢到一处统一识别、搜索、安装、卸载和整理；同时内置压缩包助手，解压后即可为其中的可执行文件、AppImage 或 `.desktop` 入口一键创建应用菜单与桌面快捷方式。

> 参考了开源项目 [Appector](https://github.com/ell-shad/appector)（GPL-3.0）与 [Housekeeper](https://github.com/yuelinxin/housekeeper)（MIT）的产品思路，但代码完全重写、独立实现，以 MIT 许可发布。

![应用库](screenshots/01-library.png)

![应用详情](screenshots/08-details.png)

## 功能总览

### 1. 识别、搜索、查看与启动

一次扫描即可识别 11 类来源，并以统一的卡片列表展示名称、图标、来源徽标、版本、大小与说明：

| 来源 | 识别方式 | Ubuntu 26.04 |
| --- | --- | --- |
| APT / DEB | `dpkg-query` 已安装列表 + `.desktop` 归属映射（`dpkg -S`），区分 GUI 应用与库/命令行包 | 默认启用 |
| Snap | `snap list` + `/var/lib/snapd/desktop/applications` 入口，自动过滤 base / runtime | 自动检测 |
| Flatpak | `flatpak list --app` + exports 目录中的 `.desktop` 与图标 | 自动检测 |
| AppImage | `.desktop` 入口引用的 AppImage + `~/AppImages`、`~/Applications`、`~/.local/bin`、`/opt`、桌面/下载目录中的独立 AppImage（ELF + `AI\x02` 魔数） | 默认启用 |
| Chrome / Chromium Web 应用 | `.desktop` 中 `--app-id=` / `--app=` 启动参数（含 Flatpak 包装的 Chrome/Chromium） | 默认启用 |
| Firefox PWA | PWAsForFirefox 的 `firefoxpwa site launch <id>` 入口，以及 `firefox --app=<url>` 入口 | 默认启用 |
| Steam 游戏 | `steam://rungameid/<id>` 快捷入口 + `appmanifest_*.acf` 已安装游戏（含 `libraryfolders.vdf` 多库） | 默认启用 |
| 手动安装 | 未被 dpkg 接管且不属于上述类别的 `.desktop` 入口，以及 `~/.local/bin` 中独立可执行文件 | 默认启用 |
| RPM | `rpm -qa` + `rpm -qf` 归属映射 | 检测到 `rpm` 时启用 |
| Pacman | `pacman -Q` / `pacman -Qi` / `pacman -Qoq` | 检测到 `pacman` 时启用 |
| APK | `apk info -v` | 检测到 `apk` 时启用 |

应用库页面支持：

- 搜索：匹配名称、包名 / 应用 ID、版本、说明、安装路径与来源（支持空格分词）。
- 来源筛选、排序（名称 / 大小 / 来源 / 安装时间）与「显示全部软件包」开关（默认只展示带桌面入口的 GUI 应用，避免 1800+ 个库包干扰；打开后分块懒加载）。
- 详情对话框：来源、包名 / ID、版本、大小、安装范围、安装时间、安装位置、启动命令、桌面入口、管理方式，可一键启动、发送到桌面或卸载。
- **创建桌面快捷方式**：应用库每一行都有「创建桌面快捷方式」按钮，详情对话框有「发送到桌面」，勾选多个应用后可批量创建，命令行可用 `appnexus desktop-shortcut <应用…>`。优先复用应用自带的 `.desktop` 入口（保留中文名称，如 `~/Desktop/百度网盘.desktop`），没有入口的应用会根据 `Exec` 命令或安装路径生成启动器；自动设置可执行权限、GNOME `metadata::trusted` 标记，并避免重复创建。
- 启动：优先通过 `GDesktopAppInfo` 启动（正确处理 `Terminal=true`、`DBusActivatable` 与 Snap 环境变量），否则直接执行命令。
- 扫描结果缓存 1 小时，下次启动秒开并后台刷新；扫描失败或不可用的来源在侧边栏与页面中明确标注，不会拖垮整体。

![全部软件包视图](screenshots/03-library-all-packages.png)

### 2. 安装、卸载、重复检测与清单导出

- **在线搜索与安装**：同时查询 APT（`apt-cache search`）、Snap（`snap find`）、Flatpak（`flatpak search`）仓库，结果按来源标注并提示「已安装」；各来源独立超时（APT 12s / Snap 20s / Flatpak 20s），单个来源超时或不可用不影响其它来源。安装时 APT / Snap 通过 `pkexec` 请求管理员授权，Flatpak 默认安装到当前用户。
- **安装本地文件**：支持 `.deb`（`pkexec apt-get install ./file.deb`，自动解析依赖）、`.flatpak` / `.flatpakref`（`flatpak install --from`，可选为所有用户安装）、`.AppImage`（校验后复制到 `~/AppImages`、`chmod +x` 并创建快捷方式）。可以点击「选择本地安装包…」，也可以直接从文件管理器把安装包**拖入**「安装本地文件」区域（拖入时高亮，不支持的格式会提示原因）；安装前展示文件类型、大小、包名、版本、架构、依赖等信息并确认。
- **批量卸载**：应用库勾选多个应用后统一卸载；同管理器（APT、Snap、Flatpak）合并为一次提权调用，AppImage / Web 应用 / 手动入口移入回收站。卸载前有确认清单；`apt`、`dpkg`、`systemd`、`linux-image*` 等系统关键包会被阻止卸载；Steam 游戏给出在 Steam 客户端管理的指引。
- **重复应用检查**：按归一化名称、真实可执行文件路径与 Flatpak 安装范围分组（如本机同时通过 APT 与 Flatpak 安装的 `Resources`），给出重复原因、提示与逐项卸载 / 查看入口。
- **导出应用清单**：JSON（结构化备份）、CSV（表格，含公式注入防护）、Markdown（带来源统计的可读表格）；原子写入、权限 0600，可选包含全部软件包。

![安装应用：在线搜索与本地拖入](screenshots/05-install.png)

![安装应用：在线搜索结果](screenshots/05-install-search.png)

![重复应用](screenshots/04-duplicates.png)

![导出清单](screenshots/06-export.png)

### 3. 压缩包与桌面快捷方式

![压缩包与快捷方式](screenshots/07-archive-shortcuts.png)

- 支持解压 `.zip`、`.tar`、`.tar.gz` / `.tgz`、`.tar.xz`、`.tar.bz2`、`.tar.zst`、`.7z`、`.deb`、`.rpm`，默认解压到 `~/Applications/<压缩包名>`，可自行更换目录。
- **安全解压**：拒绝绝对路径与 `..` 越界条目（Zip Slip / Tar Slip）、跳过指向目标目录之外的符号链接与硬链接，解压后再次校验全部符号链接；限制文件数量与解压后总体积，拒绝加密 ZIP。
- 解压后自动探测可启动项：AppImage、`.desktop` 入口（自动把 `./bin/app` 等相对 `Exec` 改写为绝对路径，`.deb` 解压目录中指向 `/usr/bin/...` 但系统未安装的入口会标记「不可用」并说明原因）、ELF 可执行文件与可执行脚本。
- 一键创建（或全部创建）快捷方式：写入 `~/.local/share/applications/appnexus-<slug>.desktop`（自动去重、同命令复用），同时在桌面目录（`~/Desktop` 或 `~/桌面`）放置一份同名可执行副本，并在 GNOME 下写入 `metadata::trusted` 标记；创建后刷新桌面数据库，应用立刻出现在应用库「手动安装」分类中。
- 也可以直接对任意 AppImage / `.desktop` / 可执行文件创建快捷方式（界面或 `appnexus shortcut`）。

### 4. 应用迁移：把占用系统盘的应用搬到机械盘

![应用迁移](screenshots/09-migrate.png)

- 新增「应用迁移」页面：统计系统盘剩余空间与 `/opt` 应用、系统 Flatpak、AppImage / 用户目录、Snap 的占用，并列出可迁移项目与「固定在系统盘」的应用。
- 支持迁移：
  - `/opt` 下的 DEB 应用（如 Chrome、Edge、千问办公）：复制到目标盘 → 校验 → 原路径 bind mount → 写入 `/etc/fstab`（带 `# appnexus-migration:` 标记、`nofail` 与 `x-systemd.requires-mounts-for`），apt 更新、菜单与卸载照常生效；
  - 系统 Flatpak 存储（`/var/lib/flatpak`）：整体搬迁并 bind mount；
  - AppImage 与 `~/Applications` 用户目录：直接移动文件并改写 `.desktop` 中的 `Exec / Path / Icon` 路径，无需管理员权限。
- 目标位置预检按「目标实际所在的挂载点与文件系统」判断，而不是简单按路径前缀拦截：
  - 支持 `/run/media/<用户>/<卷标>`、`/media/<用户>/<卷标>` 这类桌面自动挂载的真实硬盘分区（ext4 / btrfs / xfs 等），也支持 `/mnt/...` 等固定挂载点；
  - 仍拒绝：系统目录（`/usr`、`/etc`、`/boot`、`/opt` 等）、NTFS / exFAT / FAT、`noexec` 挂载、与源目录同一文件系统/分区、剩余空间不足，以及 **tmpfs 等内存文件系统**（例如 `/run` 本身、`/tmp`、`/dev/shm`，重启后数据会丢失）；
  - 目标位于桌面自动挂载路径（`/run/media/...`、`/media/...`）或任何未写入 `/etc/fstab` 的挂载点时，给出提示并可在迁移页点击「**固定挂载到 /mnt/<卷标>**」：通过 pkexec 卸载自动挂载点、按 UUID 写入 `/etc/fstab`（`defaults,noatime,nofail`，带 `# appnexus-pinmount:` 标记）并挂载到 `/mnt/hdd01`；
  - **迁移前自动保证开机持久挂载**：迁移 `/opt` 应用或 Flatpak 存储时，如果目标磁盘仍是桌面自动挂载（重启后不会自动挂载），会先通过 pkexec 把磁盘按 UUID 固定挂载到 `/mnt/<卷标>`，保留原来的相对目录并自动更新迁移目标（例如 `/run/media/<用户>/HDD01/Apps/BaiduWangpan` → `/mnt/hdd01/Apps/BaiduWangpan`）；未固定挂载且无法固定挂载时直接拒绝迁移，避免出现「重启后应用消失」。迁移记录同时保存目标磁盘 UUID、挂载点与相对路径；
  - 若 `/run` 本身被挂载成真实文件系统（非默认 tmpfs），给出风险提示，建议改挂到 `/mnt/...`。
- 不参与迁移：文件位于 `/usr`、`/usr/lib` 的 DEB（dpkg 不支持重定位，页面会列出占用最大的几个并说明原因）、Snap（`/var/lib/snapd`）、疑似驱动/固件目录。
- 迁移记录保存在 `~/.local/share/appnexus/migrations.json`，每条记录可以「还原到系统盘」：
  - 正常挂载中：检查剩余空间 → 卸载 bind mount → 复制回系统盘并校验 → 移除 fstab 条目与目标副本；
  - **重启后挂载失效（源目录为空）也能还原**：自动按记录中的 UUID 临时挂载目标磁盘（即使桌面未挂载该盘），把目标数据完整复制回系统盘并校验后再移除 fstab 条目；原位置已有其它未迁移文件时拒绝覆盖并保留记录；
  - 只有目标盘与挂载都不可用时才显示「清理记录」，仅移除 fstab 条目与 AppNexus 记录，不删除应用文件。
- 管理员操作由 `migration_helper` 通过 pkexec 执行，只允许 `/opt/*`、`/var/lib/flatpak` 与固定挂载（`/mnt/*`），修改 fstab 前自动备份为 `/etc/fstab.appnexus-bak`；迁移先复制并校验，失败时恢复原目录并撤销 fstab 条目。

## 安装

### 方式一：安装 .deb（推荐）

```bash
sudo apt install ./dist/appnexus_0.2.2_all.deb
```

`apt` 会自动补齐依赖（`python3-gi`、`gir1.2-gtk-4.0`、`gir1.2-adw-1`、`desktop-file-utils`）。安装后从应用菜单搜索 **AppNexus**，或终端运行 `appnexus`。

### 方式二：用户级安装（无需管理员权限）

```bash
bash packaging/install-user.sh
~/.local/bin/appnexus
```

会安装到 `~/.local/share/appnexus`，并在 `~/.local/bin`、`~/.local/share/applications` 与图标目录写入启动器。

### 方式三：直接运行源码

```bash
python3 ./bin/appnexus            # 启动图形界面
python3 ./bin/appnexus --help     # 查看命令行用法
```

依赖：Python 3.10+、PyGObject、GTK 4.14+、libadwaita 1.5+（Ubuntu 26.04 自带 GTK 4.22 与 libadwaita 1.9，无需额外安装）。`flatpak`、`snap`、`zstd`、`7zip`、`rpm2cpio`+`cpio` 均为可选，仅对应来源/格式需要。

## 使用说明

### 图形界面

- 左侧导航：**应用库**、**安装应用**、**重复应用**、**导出清单**、**压缩包与快捷方式**；左上角刷新按钮重新扫描。
- 快捷键：`Ctrl+F` 搜索应用库、`Ctrl+R` 重新扫描、`Ctrl+1…6` 切换页面、`F1` 查看快捷键、`Ctrl+Q` 退出。
- 卸载、安装、解压等耗时操作都在后台线程执行，并以**任务对话框**实时显示命令输出；完成后自动刷新应用库。

### 命令行

```bash
appnexus scan                                  # 列出 GUI 应用与各来源状态
appnexus scan --all --json                     # 包含全部软件包，输出 JSON
appnexus search gimp --source apt              # 在线搜索（all / apt / snap / flatpak）
appnexus install ./example_1.0_all.deb --dry-run   # 查看本地安装包信息
appnexus install ./example_1.0_all.deb         # 安装本地 DEB / Flatpak / AppImage
appnexus install flatpak:org.gimp.GIMP         # 从仓库安装
appnexus uninstall gimp firefox                # 批量卸载（key / 包名 / 名称）
appnexus duplicates                            # 检查重复应用
appnexus export ~/appnexus-manifest.md         # 按扩展名导出 JSON / CSV / Markdown
appnexus extract ./MyTool-1.2.0-linux.tar.gz --shortcut
appnexus shortcut ./NeonNotes.AppImage --name "Neon Notes"
appnexus desktop-shortcut 百度网盘          # 为应用库中的已安装应用创建桌面快捷方式
appnexus desktop-shortcut gimp firefox --json
appnexus version
```

## 项目结构

```
AppNexus/
├── appnexus/
│   ├── models.py            # AppItem / ScanStatus 数据模型
│   ├── util.py              # 受控子进程、尺寸格式化、XDG 目录、回收站
│   ├── desktop.py           # .desktop 解析、Exec 处理、启动器写入
│   ├── archives.py          # 压缩包安全解压、可启动项探测、快捷方式创建
│   ├── scanners/            # 11 类来源扫描器 + 桌面入口分类器 + 并行编排/缓存
│   ├── managers/            # 搜索、安装、卸载、启动、重复检测、清单导出、应用迁移、桌面快捷方式
│   ├── migration_helper.py  # pkexec 管理员迁移助手（仅 /opt 与 /var/lib/flatpak）
│   ├── ui/                  # GTK4 / libadwaita 界面（应用库/安装/迁移/重复/导出/压缩包）
│   └── cli.py               # 命令行入口
├── bin/appnexus             # 源码运行与用户级安装启动器
├── data/                    # .desktop、SVG 图标、metainfo
├── packaging/               # build-deb.sh、install-user.sh、man 手册
├── tests/                   # 70 项单元测试（隔离 HOME，含迁移与桌面快捷方式逻辑）
├── dev/shoot.py             # 离线渲染界面截图（WidgetPaintable）
├── screenshots/             # 界面截图
└── dist/                    # 构建产物 appnexus_0.2.2_all.deb
```

## 安全与权限

- 所有外部命令使用参数数组直接调用（不经过 shell），统一设置英文 locale 与超时，单个扫描器失败不会影响整体。
- 涉及系统的操作（APT 安装/卸载、Snap 安装/卸载、系统级 Flatpak、系统目录入口删除、`/opt` 中的 AppImage）通过 `pkexec` 提权，需要桌面会话运行 Polkit 认证代理（GNOME / KDE 默认自带）。
- 卸载前确认；系统关键包黑名单；Steam 游戏只读。
- 解压路径穿越、越界符号链接、加密 ZIP、超大压缩包均在解压前拦截。
- 导出的清单文件权限为 `0600`，CSV 单元格做了公式注入防护。
- AppNexus 不会自动执行 AppImage 或压缩包中的任何程序来「探测」信息，只读取文件头与 `.desktop` 文本。

## 测试与验证

```bash
python3 -m unittest discover -s tests -v       # 70 项核心测试
python3 dev/shoot.py                            # 在隔离 HOME 中离线渲染 8 张界面截图
```

验证覆盖：真实环境扫描（Ubuntu 26.04，约 1840 个 APT 包 + Snap + Flatpak，耗时约 0.2~0.5 秒）、应用迁移（fstab 区块增删与幂等、目标预检含 `/run/media` 真实硬盘与 tmpfs 拒绝、固定挂载、复制校验与权限/符号链接保留、root 迁移/回滚模拟、AppImage/用户目录迁移与快捷方式改写、界面迁移与还原流程）、演示 HOME 中的 Chrome Web 应用 / Firefox PWA / Steam 快捷入口与游戏清单 / AppImage / 手动入口识别、重复检测、三种清单导出、解压路径穿越与符号链接拦截、快捷方式创建与去重、界面选择栏与真实卸载流程。

## 已知限制

- RPM / Pacman / APK 扫描器在 Ubuntu 上通常显示「不可用」；在对应发行版上可工作，但本项目主要针对 Ubuntu 26.04 测试。
- 在线安装依赖网络与仓库可用性；Flatpak 搜索在无法访问 Flathub 时会在 20 秒后超时并给出提示。
- Flatpak 应用图标依赖其 exports 目录；Web 应用与 PWA 使用浏览器或网站提供的图标名，找不到时回退为通用图标。
- 卸载 Flatpak 时不额外清理用户数据目录；卸载 Web 应用 / PWA 只移除应用菜单入口，浏览器数据保留。
- 应用迁移中 `/opt` 与 Flatpak 存储需要 pkexec 管理员授权；`/opt` 应用卸载后可通过「清理记录」移除残留 fstab 条目。迁移到机械盘后冷启动会变慢；目标分区必须是 Linux 文件系统（NTFS/exFAT 只能存普通文件）。在 `/run/media/...` 这类自动挂载路径上迁移 `/opt` 或 Flatpak 时，新版会自动先固定挂载到 `/mnt/...`；AppImage/用户目录只是普通路径移动，重新插盘挂载后即可使用。如果目标磁盘被拔出或损坏，依赖该磁盘的 `/opt` 应用在挂载恢复前不可用，但迁移记录会保留，可在挂载磁盘后通过「还原到系统盘」把数据搬回。
- 压缩包内的 `.sh` 脚本快捷方式默认以终端方式启动；某些需要特定工作目录或参数的程序需自行编辑 `.desktop`。

## 许可

[MIT](LICENSE)
