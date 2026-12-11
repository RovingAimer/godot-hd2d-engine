# Godot HD2D 4.8 本机源码与构建

`4.8-hd2d.local.1` 基于 Godot `4.8-stable` 的 `6b1d9928daae3867beddb1110a99468b4b09cf34`。本分支保留 WORLD/READABLE_3D、景深响应和远景边缘补偿，沿用上游 Vulkan Shader 创建的锁域。验收安装的三个目标共用同一份源码差异。 [构建标识与二进制摘要](BUILD_MANIFEST.json)

Windows x86_64 构建使用 Python 3.14.8、SCons 4.9.1（`dfd6b7e45985eb73462d2efa878651c92745099c`）、MSVC 工具集 14.35.32215（SCons 选择 `14.3`）和 Windows SDK 10.0.26100.0。

## 复现验收构建

Godot 将当前 Git HEAD 与该提交时间写入版本。要恢复已验安装的运行时标识，先在引擎仓库旁建一个新工作树，让 HEAD 保持在上游提交，再从本分支重建并应用代码差异。以下 PowerShell 从本分支的源码根目录运行。`$replay`、`$python`、`$scons` 分别为新工作树位置、Python 可执行文件和 SCons 入口。

```powershell
$upstream = '6b1d9928daae3867beddb1110a99468b4b09cf34'
$reviewed = '50aebda7a6865a28003463f34280d36b875b2ecc'
git worktree add --detach $replay $upstream
if ($LASTEXITCODE -ne 0) { throw '创建复现工作树失败' }
$env:HD2D_REPLAY = $replay
$env:HD2D_REVIEWED = $reviewed
@"
import hashlib, os, pathlib, subprocess
args = ["--no-color", "--no-ext-diff", "--no-renames", "--binary", "--full-index", "--src-prefix=a/", "--dst-prefix=b/"]
patch = subprocess.check_output(["git", "diff", *args, "$upstream", os.environ["HD2D_REVIEWED"], "--", "scene/3d", "servers/rendering"])
assert hashlib.sha256(patch).hexdigest() == "579f2a4549f8df914b4aff1c45fccbbad506dda266da1c8f85005c51554beef3"
subprocess.run(["git", "-C", os.environ["HD2D_REPLAY"], "apply", "--index", "-"], input=patch, check=True)
"@ | & $python -B -
if ($LASTEXITCODE -ne 0) { throw '源码差异与验收摘要不符' }
$env:BUILD_NAME = 'hd2d.migration'
Remove-Item Env:GODOT_VERSION_STATUS -ErrorAction SilentlyContinue
foreach ($target in 'editor', 'template_release', 'template_debug') {
    $stem = "bin/godot.windows.$target.x86_64.hd2d"
    & $python -B $scons -C $replay "target=$target" platform=windows arch=x86_64 accesskit=no d3d12=no angle=no extra_suffix=hd2d msvc_version=14.3 vulkan=yes -j8 "$stem.exe" "$stem.console.exe"
    if ($LASTEXITCODE -ne 0) { throw "构建失败 $target" }
    & (Join-Path $replay "$stem.console.exe") --version
    if ($LASTEXITCODE -ne 0) { throw "版本核对失败 $target" }
}
```

期望三个版本输出均为 `4.8.stable.hd2d.migration.6b1d9928d`。按清单将编辑器和控制台入口置于 `editor/`，在同目录创建空的 `._sc_`。保留两套模板原件，并分别复制到 `editor/editor_data/export_templates/4.8.stable/windows_release_x86_64.exe` 与 `windows_debug_x86_64.exe`。随包保留上游 `LICENSE.txt`、`COPYRIGHT.txt`、`AUTHORS.md`。

从本分支提交直接构建时，版本将包含本分支提交的 Git 标识。为该次输出另记二进制摘要；已验安装继续使用随附清单的精确字节。
