# DSH `pwsh` → MSYS2 bash（C 版最小配置）

已在 DSH 0.3.0-rc.4 / Windows 上验证。保留原 `pwsh-sandbox` 执行器，只把 `pwshPath` 指向 `bash_patch.exe`。这个 C 程序：

1. 从 `wmain(int argc, wchar_t **argv)` 取得原始 argv
2. 取 `-Command` 后面的 `argv[5]`
3. 剥掉固定的 PowerShell 编码 preamble 前缀（`[Console]::OutputEncoding = ...; $OutputEncoding = ...; `）
4. 剩下原样作为 `bash.exe -c <payload>` 的命令字符串
5. `CreateProcessW` 启动、透传 stdio、返回 bash 退出码

只需要两个文件：`bash_patch.c` 和本说明；再自己编出 `bash_patch.exe`。

## 1. 编译

在 PowerShell：

```powershell
$prof = $env:DSH_PROFILE_DIR    # 例如 C:\Users\ig\.dsh\profiles\desktop
$msys = 'F:\msys64'             # 按新环境的 MSYS2 目录修改
```

把 `bash_patch.c` 复制到 `$prof`，然后编辑它顶部的 bash 路径：

```c
#define BASH_EXE L"F:\\msys64\\usr\\bin\\bash.exe"
```

编译（MSYS2 UCRT64 gcc）：

```powershell
$env:PATH = "$msys\ucrt64\bin;$env:PATH"
& "$msys\ucrt64\bin\gcc.exe" -O2 -static -Wall -Wextra -municode -o "$prof\bash_patch.exe" "$prof\bash_patch.c"
```

- `-municode`：用 `wmain` 入口，选项保持 UTF-16 宽字符 argv（中文不会被转成 ANSI 代码页）
- `-static`：不需要额外的 gcc runtime DLL
- C 版不依赖 `bash_patch.sh`

## 2. 在 profile 的 `cordis.patch.yml` 末尾追加

```yaml
- id: pwsh-sandbox
  config:
    pwshPath: 'C:\Users\ig\.dsh\profiles\desktop\bash_patch.exe'
```

把路径换成 `$prof\bash_patch.exe` 的绝对路径。

- DSH 的 patch 是**整段替换**目标的 `config`，不是深合并；若该行原来还有其它字段，要一起写回。
- 不要改 `name` / `disabled`。
- `pwshPath` 只能写可执行文件路径，不能带命令行参数。

## 3. MSYS2 `.bashenv` 的 PATH 设置

在 MSYS2 HOME 的 `.bashenv`（例如 `F:\msys64\home\ig\.bashenv`）里，在 `. /etc/profile` 之前加：

```bash
MSYS2_PATH_TYPE=inherit
```

完整文件可按旧环境写：

```bash
export CHERE_INVOKING=1
export MSYSTEM=UCRT64
MSYS2_PATH_TYPE=inherit
. /etc/profile
```

`cygpath -w ~` / `echo $BASH_ENV` 可以找路径。没有这一行时，`/etc/profile` 会把 PATH 重置为只含 MSYS2 的目录，`node`、`npm` 等就找不到了。若新环境的 `BASH_ENV` 没指向这个文件，需要设置 `BASH_ENV`（或者把 PATH 修正逻辑放回 C 的启动环境里）。

## 4. 重启 DSH 并验证

重启后让 `pwsh` 工具执行（此时它实际是 bash 语法）：

```bash
echo "$BASH_VERSION"; echo "pwd=$PWD"; node --version; (exit 7)
```

应看到 MSYS2 bash 版本、cwd、node 版本，以及 `[exit code: 7]`。

报错排查：

- `bash_patch: unexpected argv`（退出码 64）→ DSH 的 argv 变了；C 里检查的是 `argc >= 6 && argv[4] == L"-Command"`。
- `[Console]::OutputEncoding: 未找到命令` → preamble 没剥掉；对比 DSH `dsh-pwsh-local` 的 `ENCODING_PREAMBLE` 与 `bash_patch.c` 里的 `PREAMBLE`。
- `node: command not found` → 第 3 步的 `.bashenv` / PATH 没生效。

## 5. 可选：精简 `pwsh` 工具的描述

不改也能运行，但模型看到的描述仍是 “Execute a PowerShell command…”。旧 npm 安装的 `@deepseek-ai/dsh-tool-pwsh`：`lib/index.js` + `src/index.ts`，共 4 处：

- `pwshDescription(...)` → `return "Run a bash command (bash -c) and return its stdout/stderr. Use bash syntax; each call runs in a fresh shell.";`
- `tool:pwsh` 段的 `text` → `Use bash syntax. Non-zero exits are reported as \`[exit code: N]\` markers.`
- `description` 参数描述 → `Short description of this command (shown in the UI).`
- `command` 参数描述 → `The bash command to execute.`

这是改安装包文件，升级会被覆盖；改完要重启 DSH 才会加载。Desktop 版在 `app.asar` 里，不要照抄旧 npm 路径。

## 回滚

把 `cordis.patch.yml` 里的 `pwsh-sandbox` 段删除，或把 `pwshPath` 改回可用的 PowerShell 路径；删掉 `bash_patch.c/.exe` 和 `.bashenv` 中的那一行即可。
