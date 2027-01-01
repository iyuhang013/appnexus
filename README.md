# AppNexus 0.4.0

**AppNexus —— Ubuntu 应用枢纽**：一个面向 Ubuntu 26.04 LTS 的 GTK4 / libadwaita 桌面应用，把分散在 APT、Snap、Flatpak、AppImage、浏览器 Web 应用、Firefox PWA、Steam、RPM、Pacman、APK 与手动安装目录里的应用收拢到一处，统一识别、搜索、安装、卸载、迁移和整理；同时内置压缩包助手，解压后即可为其中的可执行文件、AppImage 或 `.desktop` 入口一键创建应用菜单与桌面快捷方式。

> 参考了开源项目 [Appector](https://github.com/ell-shad/appector)（GPL-3.0）与 [Housekeeper](https://github.com/yuelinxin/housekeeper)（MIT）的产品思路，但代码完全重写、独立实现，以 MIT 许可发布。

## 0.4.0 更新重点

- **Ubuntu 26.04 LTS 适配**：Python 3.14（原生支持 `compression.zstd`）、GNOME 50 / 纯 Wayland 默认会话、GTK 4.22 / libadwaita 1.9、APT 3.2、systemd 259、polkit 127。
- **修复 Flatpak 严重缺陷**：`flatpak list` 的系统安装 `installation` 列输出 `default`，旧版把它写成 `scope`，导致卸载系统级 Flatpak 时误走 `flatpak --user uninstall` 而失败；现正确映射为 `scope=system`，并支持自定义 Flatpak 安装实例（`--installation=<名称>`），不同安装实例不再被错误合并进同一条卸载命令。
- **安全卸载**：确认卸载对话框中的「删除本地数据」「清理依赖」默认**关闭**；点击卸载后先在后台线程检测关联数据与快捷方式，不再阻塞主线程；取消后不再继续执行剩余卸载组或 autoremove。
- **启动失败可诊断**：AppImage 缺少 `libfuse2t64` 时自动使用 `--appimage-extract-and-run`；进程 2 秒内异常退出会读取 stderr 给出可操作提示（FUSE 2、AppArmor 非特权用户命名空间限制、缺失动态链接库）。
- **应用迁移**：页面统计与目标预检全部改为后台线程 + 单遍统计（原实现每次刷新重复遍历 3 次 `/opt` 与 `/var/lib/flatpak`）；修复「清理记录」按钮实际调用还原流程导致永远失败的问题，新增仅移除对应 fstab 条目与迁移记录的清理流程；root 助手增加目标路径符号链接防护、文件系统校验、固定挂载旧挂载点保护。
- **压缩包安全**：覆盖解压时阻止符号链接父目录穿透并先移除同名旧符号链接；`.deb` 改用纯 Python 安全解析（ar + `data.tar.*`，无需 `dpkg-deb`）；`.tar.zst` 在旧 Python 上可用 `zstd` 兜底；7z 流式进度并可取消。
- **性能**：APT 与手动扫描共享一次 `dpkg -S` 归属查询；二进制 reverse-DNS 标识识别由「每个候选各扫一遍」改为单次正则扫描；任务对话框日志按 50ms 批量刷新并限制缓冲行数；安装/卸载/迁移/搜索均可取消且界面状态可靠复位。
- **其他修复**：搜索 `office` 不再误杀 `libreoffice`；Flatpak 搜索结果过滤运行时；Steam Flatpak 版启动命令正确；多架构同装软件包不再重复显示 GUI 应用；手动安装与 APT 覆盖的同名 `.desktop` 不再重复识别；GNOME 本地化优先级（`LANGUAGE` > `LC_ALL` > `LANG`）；Exec 中字面 `%` 正确转义为 `%%`。

## 功能总览

### 1. 识别、搜索、查看与启动

一次扫描即可识别 11 类来源，并以统一的卡片列表展示名称、图标、来源徽标、版本、大小与说明：

| 来源 | 识别方式 | Ubuntu 26.04 |
| --- | --- | --- |
| APT / DEB | `dpkg-query` 已安装列表 + `.desktop` 归属映射（`dpkg -S`），区分 GUI 应用与库/命令行包；读取 `/var/lib/dpkg/info/*.list` 时间作为安装时间 | 默认启用 |
| Snap | `snap list --unicode=never` + `/var/lib/snapd/desktop/applications`，自动过滤 base / runtime（含 `gnome-core26`、`mesa-2604`、`gpu-2604` 等） | 自动检测 |
| Flatpak | `flatpak list --app` + exports 目录中的 `.desktop` 与图标；区分 `system`（`default`）与 `user` 安装 | 自动检测 |
| AppImage | `.desktop` 入口引用的 AppImage + `~/AppImages`、`~/Applications`、`~/.local/bin`、`~/bin`、`/opt`、桌面/下载目录中的独立 AppImage（要求 ELF + `AI\x02` 魔数） | 默认启用 |
| Chrome / Chromium Web 应用 | `.desktop` 中 `--app-id=` / `--app=` 启动参数（支持 Flatpak 包装的 Chrome/Chromium） | 默认启用 |
| Firefox PWA | PWAsForFirefox `firefoxpwa site launch <id>`、Flatpak 包装的 `firefoxpwa`、`firefox --app=<url>` | 默认启用 |
| Steam 游戏 | `steam://rungameid/<id>` 快捷入口 + `appmanifest_*.acf`（含 `libraryfolders.vdf` 多库） | 默认启用 |
| 手动安装 | 未被 dpkg 接管且不属于其它类别的 `.desktop` 入口，以及 `~/.local/bin`、`~/bin` 独立可执行文件 | 默认启用 |
| RPM | `rpm -qa` + 批量 `rpm -qf` 归属映射 | 检测到 `rpm` 时启用 |
| Pacman | `pacman -Q` / `-Qi` + 单次 `pacman -Ql` 归属映射 | 检测到 `pacman` 时启用 |
| APK | `apk info -v` | 检测到 `apk` 时启用 |

- **搜索**：匹配名称、包名 / 应用 ID、版本、说明、安装路径、目标路径与来源（空格分词 AND 匹配）。
- **筛选与排序**：来源筛选、名称 / 大小 / 来源 / 安装时间排序（安装时间相同时按名称升序）。
- **显示全部软件包**：默认只展示带桌面入口的 GUI 应用；打开后分块懒加载（每批 80 个），支持全选 / 批量卸载 / 批量创建快捷方式。
- **详情对话框**：来源、包名 / ID、版本、大小、安装范围、安装时间、安装位置、启动命令、桌面入口、管理方式；可启动、发送到桌面或卸载。
- **启动**：优先 `GDesktopAppInfo`（处理 `Terminal=true`、`DBusActivatable`、Snap 环境）；AppImage 自动补齐可执行位并按需回退 `--appimage-extract-and-run`；启动闪退时读取 stderr 弹出原因提示。
- **缓存**：扫描结果缓存 1 小时（缓存格式版本 2，旧版缓存自动失效），启动秒开并后台刷新；单个来源失败不影响整体。

### 2. 安装、卸载、重复检测与清单导出

- **在线搜索与安装**：并行查询 APT（`apt-cache search` + `apt-cache show`）、Snap（`snap find`）、Flatpak（`flatpak search`）；各来源独立超时（APT 总计 12s / Snap 20s / Flatpak 20s），新搜索会自动取消仍在等待的旧搜索；Flatpak 结果自动过滤运行时（`.Platform` / `.Sdk` / `.Locale` 等）。
- **Flatpak 安装范围**：确认对话框可勾选「为所有用户安装」；默认安装到当前用户（`flatpak --user install`，与界面说明一致），系统范围使用 `--system` 并由 Polkit 授权。
- **安装本地文件**：支持 `.deb`（`pkexec apt-get install`，自动解析依赖与架构）、`.flatpak` / `.flatpakref`（可选系统范围）、`.AppImage`（校验后复制到 `~/AppImages` 并创建快捷方式）。可点击选择或从文件管理器拖入安装包；读取元数据在后台线程执行。
- **批量卸载**：应用库勾选多个应用后统一卸载；同一包管理器的卸载合并为一次提权调用；Flatpak 按安装实例分组执行；AppImage / Web 应用 / 手动入口移入回收站。系统关键包（`apt`、`dpkg`、`systemd`、内核镜像、引导加载器、桌面与 Snap 核心组件等）会被阻止卸载；不再误拦 `gnome-shell-extension-*`、`linux-headers-*` 等可安全卸载的扩展/开发包。
- **确认卸载对话框**：
  - **彻底删除本地数据（默认关闭）**：按包名、应用名、`.desktop` 中 Name / Icon / StartupWMClass / Exec 归一化匹配 XDG 配置 / 缓存 / 用户数据 / 状态目录（尊重 `XDG_*_HOME`，支持一级厂商子目录如 `~/.config/BraveSoftware/Brave-Browser`）、`~/.mozilla`、`~/.gimp-3.0`、`~/.vscode` 等隐藏目录、`~/.var/app/<ID>`、`~/snap/<名称>`、浏览器 Web 应用 profile 内应用数据、Firefox PWA 独立 profile，以及从可执行文件识别的 reverse-DNS 应用标识；结果写入 `~/.cache/appnexus/uninstall.log`。
  - **清理依赖与残留配置（默认关闭）**：APT 执行 `apt-get autoremove --purge`；Flatpak 卸载附带 `--unused` 并清理未使用运行时；RPM 执行 `dnf autoremove`。
  - **失效入口总会清理**：卸载成功后移除属于该应用的菜单入口、桌面快捷方式与自定义图标；不再仅凭名称相似误删其它应用的入口。
  - **手动安装卸载边界**：只移除 `~/Applications`、`~/.local/opt`、`~/opt` 下名称属于该应用的目录或程序文件，绝不删除 `~/Applications/bin`、`tools` 等共享容器目录中的其它文件。
- **重复应用检查**：按归一化名称、真实可执行文件路径、Flatpak 多安装范围分组并给出原因与卸载入口。
- **导出应用清单**：JSON / CSV（公式注入防护）/ Markdown（管道符转义）；原子写入、权限 `0600`。

### 3. 应用迁移：把占用系统盘的应用搬到机械盘 / 其他磁盘

- 统计系统盘剩余空间与 `/opt` 应用、系统 Flatpak、AppImage / 用户目录、Snap 的占用；单遍遍历完成候选、记录与概览（后台线程，不再卡顿）。
- **支持迁移**：
  - `/opt` 下的 DEB 应用：复制 → 校验 → 原路径 bind mount → 写入 `/etc/fstab`（`# appnexus-migration:` 标记、`nofail`、`x-systemd.requires-mounts-for`）；
  - 系统 Flatpak 存储（`/var/lib/flatpak`）：整体搬迁并 bind mount；
  - AppImage 与 `~/Applications` 用户目录：移动并改写 `.desktop` 中 `Exec / Path / Icon`，桌面快捷方式副本同步更新。
- **目标位置预检**（后台线程）：按实际挂载点与文件系统判断，支持 `/run/media/<用户>/<卷标>`、`/media/...` 与 `/mnt/...`；拒绝系统目录、NTFS/exFAT/FAT、`noexec`、同文件系统、空间不足以及 `tmpfs` 内存盘。
- **自动固定挂载**：迁移 `/opt` 或 Flatpak 前若目标盘仍为桌面自动挂载或未写入 fstab，先通过 pkexec 按 UUID 固定挂载到 `/mnt/<卷标>`（`defaults,noatime,nofail,x-systemd.device-timeout=10s`），保留相对目录并更新迁移目标；无法固定时拒绝迁移。
- **还原与清理记录**：
  - 正常挂载时：检查空间 → 卸载 bind mount → 复制回系统盘并校验 → 移除 fstab 条目与目标副本；
  - 重启后挂载失效（源目录为空）也能按记录 UUID 临时挂载目标盘还原数据；
  - 目标盘与挂载都不可用时提供「清理记录」：只移除对应 fstab 标记块与 AppNexus 记录，**不删除任何应用文件**；
  - 原位置已有其它文件时拒绝覆盖并保留记录。
- **管理员助手加固**：目标路径必须在 `/opt/*` 或 `/var/lib/flatpak` 对应的迁移根目录内，拒绝 `..`、符号链接组件穿透与系统目录；root 侧再次校验目标文件系统类型与 `noexec`；固定挂载仅允许 `/mnt/<名称>`，拒绝卸载 `/`、`/usr`、`/boot` 等受保护挂载点；修改 fstab 前备份为 `/etc/fstab.appnexus-bak`，失败自动回滚。

### 4. 压缩包与桌面快捷方式

- 支持 `.zip`、`.tar`、`.tar.gz` / `.tgz`、`.tar.xz` / `.txz`、`.tar.bz2` / `.tbz2`、`.tar.zst` / `.tzst`、`.7z`、`.deb`、`.rpm`，默认解压到 `~/Applications/<压缩包名>`。
- **安全解压**：拒绝绝对路径与 `..` 越界条目、跳过指向目标目录外的符号链接/硬链接、解压后复验全部符号链接、覆盖解压时阻止符号链接父目录穿透、限制文件数量（60000）与解压后体积（30 GiB）、拒绝加密 ZIP。
- **纯 Python `.deb` 解压**：直接解析 ar 归档与 `data.tar.{gz,xz,bz2,zst}`，共享同一套越界与符号链接校验；`.tar.zst` 在 Python 3.14 原生解压，旧版本回退 `zstd -dc`。
- 解压后自动探测可启动项：AppImage（校验 ELF 魔数）、`.desktop`（把 `./bin/app` 等相对 `Exec` 改写为绝对路径并保留 `%U` 等字段码与 `Path=` 工作目录；系统未安装的入口标记「不可用」）、ELF 可执行文件与可执行脚本。
- 一键创建（或全部创建）快捷方式：写入 `~/.local/share/applications/appnexus-<slug>.desktop`（去重、同命令复用），在桌面目录放置同名可执行副本，并写入 GNOME `metadata::trusted` 标记、刷新桌面数据库。
- 取消解压时：若目标目录是本次新建的，会自动清理未完成的半成品目录。
- 也可以直接对任意 AppImage / `.desktop` / 可执行文件创建快捷方式（界面或 `appnexus shortcut`）。

### 5. 为所有应用创建桌面快捷方式

- 应用库每一行、详情对话框「发送到桌面」、批量勾选创建、`appnexus desktop-shortcut <应用…>` 均可用；
- 优先复用应用自带的 `.desktop`（保留中文名称与本地化字段），否则依据 `Exec` / 安装路径 / Flatpak / Snap 包 ID 生成启动器（AppImage 自动附加 `%U`）；
- 自动设置可执行权限、GNOME `metadata::trusted`，重复创建复用已有副本。

## 安装

### 方式一：安装 .deb（推荐）

```bash
sudo apt install ./appnexus_0.4.0_all.deb
```

`apt` 会自动补齐依赖：`python3-gi`、`gir1.2-gtk-4.0`、`gir1.2-adw-1`、`desktop-file-utils`；推荐安装 `libfuse2t64`（AppImage 原生挂载）；`zstd`、`flatpak`、`snapd`、`pkexec`、`7zip`、`rpm2cpio` + `cpio`、`libarchive-tools` 均为可选建议，仅对应来源/格式需要。安装后从应用菜单搜索 **AppNexus**，或终端运行 `appnexus`。

### 方式二：从解包目录直接运行

```bash
PYTHONPATH=/usr/lib/appnexus python3 -m appnexus          # 位于 /usr/lib/appnexus 的源码
python3 bin/appnexus --help
```

依赖：Python 3.10+（Ubuntu 26.04 自带 3.14）、PyGObject、GTK 4.14+、libadwaita 1.5+（Ubuntu 26.04 自带 GTK 4.22 与 libadwaita 1.9，无需额外安装）。

## 命令行用法

```bash
appnexus scan                                  # 列出 GUI 应用与各来源状态
appnexus scan --all --json                     # 包含全部软件包，输出 JSON
appnexus scan --source flatpak                 # 只看指定来源
appnexus search gimp --source apt              # 在线搜索（all / apt / snap / flatpak）
appnexus install ./example_1.0_all.deb --dry-run   # 查看本地安装包信息
appnexus install ./example_1.0_all.deb         # 安装本地 DEB / Flatpak / AppImage
appnexus install flatpak:org.gimp.GIMP         # 从仓库安装（Flatpak 默认当前用户，可加 --system）
appnexus uninstall gimp firefox                # 批量卸载（key / 包名 / 名称）
appnexus uninstall gimp --remove-data --autoremove   # 显式清理本地数据与不需要的依赖
appnexus duplicates                            # 检查重复应用
appnexus export ~/appnexus-manifest.md         # 按扩展名导出 JSON / CSV / Markdown
appnexus extract ./MyTool-1.2.0-linux.tar.gz --shortcut
appnexus shortcut ./NeonNotes.AppImage --name "Neon Notes"
appnexus desktop-shortcut 百度网盘              # 为已安装应用创建桌面快捷方式
appnexus desktop-shortcut gimp firefox --json
appnexus version
```

## 项目结构

```text
AppNexus/
├── appnexus/
│   ├── models.py            # AppItem / ScanStatus 数据模型
│   ├── util.py              # 受控子进程（可取消/超时杀进程组）、尺寸格式化、XDG 目录、回收站
│   ├── desktop.py           # 容错 .desktop 解析、本地化优先级、Exec 引用、启动器写入
│   ├── archives.py          # 压缩包安全解压（含纯 Python .deb / zstd 兜底）、可启动项探测、快捷方式
│   ├── scanners/            # 11 类来源扫描器 + 桌面入口分类器 + 并行编排/缓存（版本 2）
│   ├── managers/            # 搜索、安装、卸载、启动、重复检测、导出、迁移、桌面快捷方式
│   ├── migration_helper.py  # pkexec 管理员迁移助手（迁移 / 还原 / 清理 fstab 记录 / 固定挂载）
│   ├── ui/                  # GTK4 / libadwaita 界面（应用库/安装/迁移/重复/导出/压缩包）
│   └── cli.py               # 命令行入口
├── bin/appnexus             # 源码运行与用户级安装启动器
├── data/                    # .desktop、SVG 图标、metainfo
├── packaging/               # build-deb.sh、install-user.sh、man 手册
├── tests/                   # 单元测试（隔离 HOME / XDG，含迁移、解压、卸载安全与 CLI）
├── dev/shoot.py             # 离线渲染界面截图
└── screenshots/             # 界面截图
```

## 安全与权限

- 所有外部命令使用参数数组直接调用（不经过 shell），统一设置英文 locale 与超时；超时/取消会终止整个进程组。
- 涉及系统的操作（APT / Snap 安装与卸载、系统级 Flatpak、迁移、固定挂载、清理 fstab 记录）通过 `pkexec` 提权，需要桌面会话中运行 Polkit 认证代理。
- 卸载前确认；默认不删除本地数据、不自动清理依赖；系统关键包黑名单；Steam 游戏只读。
- 解压路径穿越、越界符号链接、符号链接父目录穿透、加密 ZIP、超大压缩包均在写入前拦截。
- 导出的清单文件权限 `0600`，CSV 单元格做公式注入防护。
- AppNexus 不会自动执行 AppImage 或压缩包中的任何程序来探测信息，只读取文件头与 `.desktop` 文本。
- 修改 `/etc/fstab` 前备份为 `/etc/fstab.appnexus-bak`；迁移失败时恢复原目录并撤销 fstab 条目；清理记录只移除 fstab 标记块与本地记录，不删除任何应用文件。

## 测试与验证

```bash
python3 -m unittest discover -s tests -v       # 单元测试（隔离 HOME / XDG，含 CLI 端到端）
python3 -m py_compile <所有 .py 文件>            # 语法检查
```

测试覆盖：子进程大输入/超时/取消；`.desktop` 解析、本地化优先级、Exec 转义；11 类扫描器解析与多架构去重、Flatpak `default/user/自定义安装` 作用域、Snap 26.04 运行时过滤、AppImage 魔数校验、Steam Flatpak 启动命令、Web/PWA 分类；卸载安全边界（共享目录保护、默认不删数据、取消中断、Flatpak 安装实例分组）；AppImage FUSE 回退与闪退 stderr 诊断；迁移 fstab 增删幂等、清理记录、root 侧路径/符号链接校验、迁移与回滚闭环、单遍统计；压缩包越界与符号链接防护、纯 Python `.deb` 解压、`.tar.zst` 兜底、候选解析与快捷方式去重；搜索解析与取消；三种清单导出、重复检测与 CLI 子命令。

## 已知限制

- RPM / Pacman / APK 扫描器在 Ubuntu 上通常显示「不可用」；在对应发行版或安装了 `rpm` 命令时可工作，本项目主要针对 Ubuntu 26.04 测试。
- 在线安装依赖网络与仓库可用性；Flatpak 搜索在无法访问 Flathub 时会在 20 秒后超时并给出提示。
- Flatpak 应用图标依赖其 exports 目录；Web 应用与 PWA 使用浏览器或网站提供的图标名，找不到时回退为通用图标。
- 应用迁移中 `/opt` 与 Flatpak 存储需要 pkexec 管理员授权；目标分区必须是 Linux 文件系统（NTFS/exFAT 只能存普通文件）。
- AppImage 在 Ubuntu 26.04 上需要 `libfuse2t64` 才能原生挂载；未安装时自动回退 `--appimage-extract-and-run`（首次启动略慢）。受 AppArmor 非特权用户命名空间限制的 Electron AppImage 可能仍无法启动，建议优先使用官方 `.deb`。
- 压缩包内的 `.sh` 脚本快捷方式默认以终端方式启动；某些需要特定工作目录或参数的程序需自行编辑 `.desktop`。

## 许可

[MIT](LICENSE)

产品思路参考了开源项目 [Appector](https://github.com/ell-shad/appector)（GPL-3.0）与 [Housekeeper](https://github.com/yuelinxin/housekeeper)（MIT），代码完全重写、独立实现。
