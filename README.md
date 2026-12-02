# ReVIctory-Ecentrix 备份（2026-12-02）

`F:\ReVIctory-Ecentrix`（Ecentrix/ReVIctory main `67d50e7` + 汉化提交 `e830cfe`）的单独备份。

## 分卷

备份为一个 7z 压缩包（301,464,754 B，约 287.5 MB），按 38 MB 切成 8 块，放在 `volumes\`：

`ReVIctory-Ecentrix-20261202.part01` … `part08`

每块的 SHA256 见 `volumes\SHA256SUMS.txt`。

## 合并与解压

Windows（cmd）：

```bat
copy /b ReVIctory-Ecentrix-20261202.part01+ReVIctory-Ecentrix-20261202.part02+ReVIctory-Ecentrix-20261202.part03+ReVIctory-Ecentrix-20261202.part04+ReVIctory-Ecentrix-20261202.part05+ReVIctory-Ecentrix-20261202.part06+ReVIctory-Ecentrix-20261202.part07+ReVIctory-Ecentrix-20261202.part08 ReVIctory-Ecentrix-20261202.7z
7z x ReVIctory-Ecentrix-20261202.7z
```

PowerShell：

```powershell
$parts = Get-ChildItem ReVIctory-Ecentrix-20261202.part* | Sort-Object Name
$out = [IO.File]::Create("$PWD\ReVIctory-Ecentrix-20261202.7z")
foreach($p in $parts){ $in=[IO.File]::OpenRead($p.FullName); $in.CopyTo($out); $in.Close() }
$out.Close()
7z x ReVIctory-Ecentrix-20261202.7z
```

解压得到 `ReVIctory-Ecentrix-20261202-0752\`，内含：

- `ReVIctory-Ecentrix-all.bundle`：完整 git 历史（main + 汉化 + perf-rx9070xt），可直接 `git clone`
- `ReVIctory-Ecentrix-worktree.tar.gz`：工作树快照（含 FSR DLL，不含 target/.git）
- `deploy\`：`victory.exe`（104,995,328 B，SHA256 `C758F997…42918`）、`victory.toml`、启动脚本、部署说明
- `data\7952987A\`：存档 `saves` + `storage` 共 19 个文件
- `cache-pipelines\`：已用/已知管线缓存（6,462 条已用管线就绪）
- `.zh\`：汉化原文件备份与界面截图
- `SHA256SUMS.txt`（48 项）、`备份说明.md`

## 校验

```powershell
Get-Content .\volumes\SHA256SUMS.txt | ForEach-Object {
  $h,$p = $_ -split ' \*',2
  if((Get-FileHash $p -Algorithm SHA256).Hash.ToLower() -ne $h){ "BAD $p" }
}
```

解压后的完整校验见备份内 `SHA256SUMS.txt`。

## 恢复

```powershell
git clone <解压目录>\ReVIctory-Ecentrix-all.bundle F:\ReVIctory-Ecentrix
cd F:\ReVIctory-Ecentrix
cargo build --locked --release -p victory
Copy-Item .\victory.toml .\target\release\victory.toml
# 存档与管线缓存复制回 F:\ReVIctory-Ecentrix-Data\{data,cache}
```

详见备份内 `备份说明.md`。
