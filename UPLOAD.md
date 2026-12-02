# 上传到 GitHub（三种方式任选）

仓库名建议 `roamread-wordbooks`，**必须 Public**（jsDelivr 免费版只服务公开仓库）。

## 方式 A · 网页上传（不用装 Git，最省事）

1. 打开 https://github.com/new → Repository name 填 `roamread-wordbooks` → 选 **Public** →
   不要勾 "Add a README file"（本仓库已有）→ Create repository。
2. 在空仓库页面点 **uploading an existing file**（或 Add file → Upload files）。
3. 把本目录下的 `books` 文件夹、`catalog.json`、`meta.json`、`README.md`、`NOTICE.md`、
   `LICENSE` 一起拖进上传区（拖文件夹会递归上传，19 个书文件会一起进去）。
4. 底部 Commit message 填 `wordbooks: 19 languages core vocabulary (TUFS, CC BY 4.0)` →
   **Commit changes**。
5. 打 tag（jsDelivr 要靠 tag 才稳）：仓库页右侧 **Releases → Create a new release** →
   Tag 填 `v1` → Target 选 `main` → Title 填 `v1` → **Publish release**。

## 方式 B · Git 命令行（后续更新最方便）

本机目前没有 Git。装法二选一：

- 安装包：https://git-scm.com/download/win（一路默认即可）
- 或 PowerShell：`winget install --id Git.Git -e --source winget`（若 winget 不可用就用安装包）

装完新开一个 PowerShell 窗口：

```powershell
cd V:\agent_project\wordbooks-repo
git init
git add .
git commit -m "wordbooks: 19 languages core vocabulary (TUFS, CC BY 4.0)"
git branch -M main
git remote add origin https://github.com/<你的用户名>/roamread-wordbooks.git
git push -u origin main
git tag v1
git push origin v1
```

推送时会要求登录：用 **Personal Access Token**（GitHub → Settings → Developer settings →
Personal access tokens → Fine-grained tokens → 勾 `Contents: Read and write`）作为密码；
或先执行 `git config --global credential.helper manager`，会弹浏览器授权。

## 方式 C · GitHub Desktop

装 https://desktop.github.com → File → Add local repository → 选本目录 → Publish repository
（取消勾选 "Keep this code private"）→ 再到网页打 `v1` release。

## 验证

浏览器直接打开（把 `<user>` 换成你的用户名）：

```
https://cdn.jsdelivr.net/gh/<user>/roamread-wordbooks@v1/catalog.json
https://raw.githubusercontent.com/<user>/roamread-wordbooks/v1/catalog.json
```

能返回 `{"schema":1,...}` 就通了。命令行等价：

```bash
curl -s https://cdn.jsdelivr.net/gh/<user>/roamread-wordbooks@v1/catalog.json | head -c 300
```

## 填进 App

- App 内：设置 → 词书仓库 → 地址填
  `https://cdn.jsdelivr.net/gh/<user>/roamread-wordbooks@v1/`（**末尾带 `/`**）→ 保存 → 测试连接。
- 或出包时写死：`core/data/build.gradle.kts` 里的 `WORD_BOOK_BASE_URL`（CR v17 §6.3）。

## 之后每次更新

```bash
python tools/gen_wordbook_catalog.py --build .
python tools/gen_wordbook_catalog.py --check .      # 必须 OK
git add -A && git commit -m "catalog: bump v2"
git tag v2 && git push origin main v2
```

**不要只改 `main` 不打 tag**：jsDelivr 对分支有约 12 小时缓存，用户看不到更新。

## 排错

| 现象 | 原因 |
|---|---|
| jsDelivr 404 | tag 没推上去，或路径大小写不符（`books/de-core.json` 必须完全一致） |
| jsDelivr 403 | 仓库是 Private |
| 目录能取到但下载书 404 | `catalog.json` 里的 `path` 与实际文件名不一致，跑 `--check` |
| 改完内容还是旧的 | CDN/App 本地缓存，换 tag 或 App 设置里"清除目录缓存" |
| raw.githubusercontent 打不开 | 国内常见，用 jsDelivr 主源；备源可用 `https://gcore.jsdelivr.net/gh/...` |
