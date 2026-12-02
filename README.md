# ReVIctory-Ecentrix 备份仓库

ReVIctory-Ecentrix（VIctory 的 Ecentrix 分支 + 汉化 + 部署产物）的离线快照。仓库不包含游戏文件，恢复后需要自备游戏本体。

## 快照

### 1. `volumes/20261202-1932/`（最新）

- 时间：2026-12-02 19:32（本地）
- 源码 HEAD：`61c0fbd` — Merge ufz0: in-place GPU gather for scattered section pages (test-only)
- 大小：290.8 MB，8 个分卷（`ReVIctory-Ecentrix-20261202-1932.7z.001` … `.008`）
- 内容：480.3 MB 原始快照 → 完整 git 历史 bundle、工作树 tar.gz、`deploy/victory.exe`（12-02 16:55 构建）、存档、管线缓存、`.zh` 汉化与截图
- 同目录附 `备份说明.md`、`SHA256SUMS.txt`（55 个文件）

相对上一份的变化：新增 20 个提交（`e830cfe` → `61c0fbd`）、重新编译的 victory.exe、更新的管线缓存与存档、新增界面截图。

### 2. `volumes/`（2026-12-02 07:52）

- 源码 HEAD：`e830cfe`（main）
- 大小：287.5 MB，8 个分卷（`ReVIctory-Ecentrix-20261202.part01` … `part08`）
- 同目录附 `SHA256SUMS.txt`

## 恢复

```powershell
# 1. 合并并解压（分卷放在同一目录）
7z x ReVIctory-Ecentrix-20261202-1932.7z.001 -oF:\

# 2. 从 bundle 恢复源码
git clone F:\ReVIctory-Ecentrix-20261202-1932\ReVIctory-Ecentrix-all.bundle F:\ReVIctory-Ecentrix
cd F:\ReVIctory-Ecentrix
cargo build --locked --release -p victory
Copy-Item .\victory.toml .\target\release\victory.toml

# 3. 恢复存档与管线缓存
Copy-Item <解压目录>\data\7952987A F:\ReVIctory-Ecentrix-Data\data\ -Recurse
Copy-Item <解压目录>\cache-pipelines F:\ReVIctory-Ecentrix-Data\cache\pipelines -Recurse
```

也可以跳过编译，直接用 `deploy\victory.exe`。

## 校验

```powershell
Get-Content SHA256SUMS.txt | ForEach-Object {
    $h,$p = $_ -split ' \*',2
    if ((Get-FileHash $p -Algorithm SHA256).Hash.ToLower() -ne $h) { "BAD $p" }
}
```

分卷本身可用 `7z t` 验证；Git blob 哈希已与本地 `git hash-object` 逐一比对。