# NEXTUTAU 桌面版热更新

`main` 分支是分发源。客户端在首次引导结束后扫描，之后在应用运行时按本地日期每天检查，离线时沿用未过期的已验证补丁。手动入口：**帮助 → 检查更新 → 热更新**。默认开启静默功能更新，内测需本人勾选。首次发布的三个示例均为 `percent: 0`，不会改变任何设备的行为。

```text
channel.json                   维护者编辑的发布列表
manifest.json                  客户端读取的签名清单，由发布器生成
Hotfix-00001/
  code/patch.json              补丁源码（声明式策略）
  Hotfix-00001.nuhtfx          热更新包，由发布器生成
```

## 制作与撤回

在桌面源码库根目录运行以下命令（.NET 10、PowerShell）。`$repo` 指向本仓库，`$key` 是仅限本机发布账号访问的 P-256 签名私钥。私钥和它的备份都不能放进 Git 或发给镜像。公钥内置在桌面客户端和发布器中。

```powershell
$repo = 'C:\NU\NEXTUTAU-Hotfix'
$key = Join-Path $env:LOCALAPPDATA 'NEXTUTAU-Hotfix-Signing\signing.pem'
$tool = 'scripts/HotfixPublisher/HotfixPublisher.csproj'
dotnet run --project $tool -- target '12345678-12345678-90ABCDEF-90ABCDEF'
# 编辑补丁源码，更新 channel.json 的 patches 列表，每次发布递增 revision。
dotnet run --project $tool -- build $repo $key
dotnet run --project $tool -- verify $repo
```

- 复制示例目录，修改目录名及 `code/patch.json` 的 `id`（必须完全相同；`Hotfix-` 后允许 1–64 位英文、数字、`-` 或 `_`）。不用手工维护 `.nuhtfx` 或 SHA-256。
- `channel.json` 只发布 `patches` 数组中列出的 ID。更新 `revision` 后执行 `build`、`verify`，检查变更，再将清单、补丁及对应源码一起发布到 `main`。不要把实际设备码写入仓库。清单在 `lifetimeDays` 天后失效（1–366 天）；长期使用需在过期前重新签发更高版本。
- 撤回在线补丁：从 `patches` 移除或把 `rollout.percent` 改为 0，再增加 `revision`、构建、校验、发布。客户端下次获取更新后解除该效果，依赖它的功能也会停用。不要回退清单版本。已替换程序的安装包需要发布修复版，不能靠移除条目降级。

## 定向与灰测

以下字段写在 `code/patch.json`。条件之间取交集，同一数组内任选一项即可；未配置不限制，空白名单 `[]` 表示不放行。**单设备投放**：将 `target` 命令输出的 64 位小写摘要放进 `devices.allow`，移除不需要的系统、语言和网段条件，将 `percent` 调为 `100`。`devices.deny` 优先于白名单。`channel.json` 也可设置全局 `devices`，单个补丁不能绕过全局限制。

```json
{
  "id": "Hotfix-00004",
  "title": "定向内测：紧凑工程标题",
  "kind": "beta",
  "from": "any",
  "rid": "any",
  "action": "compact-title",
  "minVersion": "26.1.0-canary.5.aurora.3.flash",
  "requires": ["Hotfix-00002"],
  "devices": { "deny": [] },
  "rollout": {
    "systems": ["windows", "macos", "linux"],
    "languages": ["zh", "en-US"],
    "networks": ["192.168.0.0/16", "2001:db8::/32"],
    "percent": 10,
    "group": "title-preview"
  }
}
```

- `from` 为精确的应用包版本（不是展示名称）或 `any`。`rid` 为 `win-x64` 等更新架构或 `any`。`beta` 至少指定 `minVersion`、`requires` 中的一项；同时指定则需同时满足。前置补丁必须在当前设备上实际生效，待重启包、不可用补丁和循环依赖不计入。程序级升级用 `minVersion` 表示前置版本。
- `languages` 匹配系统界面语言，`zh` 同时覆盖 `zh-CN` 和 `zh-TW`。`networks` 匹配本机活动非回环网卡的 IPv4/IPv6 CIDR，不调用公网 IP 查询接口。`percent` 范围 0–100，最多两位小数；以设备和 `group`（省略时为补丁 ID）稳定分组，10% 扩至 20% 会保留原有设备。
- 设备码在本机生成，规则在客户端判断，不发送设备码、硬件标识或网卡列表。网络服务仍可看到连接来源和请求的补丁路径。公开镜像分发不是保密或授权系统；不要存放密钥、个人信息或机密内测源码。

## 补丁能力

`fix` 支持 `backup-autosave`：临时改为自动保存到恢复副本，不改写原偏好。`feature`、`beta` 支持 `recent-search`（最近工程搜索）和 `compact-title`（标题仅显示文件名）。这些动作可即时生效；客户端不执行仓库中的任意脚本或 DLL。

替换程序逻辑时使用 `action: "package"`。仅支持已安装的 Windows Velopack 版；`from` 和 `rid` 必须精确，目标版本需更高。用 `dotnet run --project $tool -- asset <完整包路径>` 生成 `package.full` 的 `{fileName,size,sha256}`，可同样生成从指定基线构建的 `package.delta`。`package.version` 填目标包的 SemVer。将 `NEXTUTAU.Local-<版本>-<rid>[-beta]-full.nupkg` 及可选同名 `-delta.nupkg` 放在本仓库以该补丁 ID 命名的 GitHub Release 下，再分发签名清单。用户保存工程并确认后才下载、校验和重启安装。
