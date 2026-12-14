
# Git 入门学习笔记与复习小报告

> 记录时间：2026-12-15
> 目标：掌握日常开发与团队协作最核心的 Git 工作流

---

## 一、核心心智模型（30 秒回忆）

1. **Git vs GitHub**
   - **Git**：装在自己电脑上的本地版本管理工具（时光机 + 平行宇宙，断网也能用）。
   - **GitHub**：云端代码托管网站（用来备份、展示和多人协作）。
2. **三个核心区域（日常存档路线）**
   ```text
   工作区 (写/改代码) --[git add]--> 暂存区 (待提交购物车) --[git commit]--> 本地仓库 (永久存档)
   ```
3. **分支（Branch）的本质**
   - 就像“一张书桌（项目文件夹）+ 多个抽屉（分支）”。
   - 在新抽屉（如 `feature-a`）里随便开发试错，不会影响主抽屉（`master`/`main`）；做完再合并回来。
4. **本地与云端协作路线**
   ```text
   本地仓库 --[git push 推送上传]--> GitHub 远程仓库 (origin)
   本地仓库 <--[git pull 拉取更新]-- GitHub 远程仓库 (origin)
   ```

---

## 二、高频命令速查手册

### 1. 首次配置与建仓

- `git config --global user.name "名字"` / `user.email "邮箱"`：设置全局身份（只需一次）
- `git config --global --list`：查看当前全局配置
- `git init`：把当前普通文件夹初始化为 Git 仓库（生成隐藏的 `.git`）
- `git clone <仓库网址>`：从 GitHub 一键下载完整项目（自带 `.git`，不用再 `init`）

### 2. 日常存档闭环（每天高频）

- `git status`：随时查看当前状态（红＝未追踪/未暂存，绿＝已在暂存区）
- `git diff`：逐行对比改动内容（`+` 新增，`-` 删除；刷屏卡住按 `q` 退出）
- `git add <文件名>` 或 `git add .`：把指定文件或全部改动放进暂存区
- `git commit -m "本次修改说明"`：将暂存区正式存档进本地仓库
- `git log` / `git log --oneline`：查看历史存档记录（`--oneline` 为清爽单行版）

### 3. 后悔药与防泄密

- `git restore <文件名>`：丢弃工作区**未存档**的修改（无法找回，慎用）
- `git restore --staged <文件名>`：把文件从暂存区退回工作区（保留修改内容）
- `git reset --soft HEAD~1`：撤回最近 1 次 `commit`，保留代码改动
- `git reset --hard HEAD~1`：彻底回退到上 1 个存档，连带清空改动（慎用）
- **`.gitignore` 文件**：写入不想交给 Git 的文件名或规则（如 `.env`、`*.log`、`node_modules/`），保护密码不泄露

### 4. 分支与解决冲突

- `git branch`：查看所有分支（`*` 表示当前所在分支）
- `git switch -c <新分支名>`：新建并立刻切换到新分支（老写法：`git checkout -b`）
- `git switch <分支名>`：切换到已有分支
- `git merge <来源分支名>`：先把当前分支切到目标分支，再把来源分支合并进来
- `git branch -d <分支名>`：删除已合并完成的旧分支
- **遇到合并冲突（CONFLICT）3 步法**：
  1. 打开冲突文件（可在 VS Code 直接点按钮选择保留版本），删掉 `<<<<<<<`、`=======`、`>>>>>>>` 三条分隔线并保存；
  2. 执行 `git add <冲突文件>`；
  3. 执行 `git commit -m "resolve conflict"` 完成合并。（想反悔退出合并用 `git merge --abort`）

### 5. 联网与 GitHub 协作

- `git remote -v`：查看当前仓库绑定的云端地址（默认简称 `origin`）
- `git remote add origin <仓库网址>`：给本地新建的仓库绑定云端地址
- `git push -u origin master`：首次推送并绑定默认分支；之后只需敲 `git push`
- `git pull`：拉取云端最新代码并合并到本地

---

## 三、新手必记的 5 条避坑铁律

1. **密码文件绝不入库**：`.env`、`.env.bak` 等敏感文件第一时间写进 `.gitignore`。
2. **去掉教程里的尖括号**：`<文件名>`、`<网址>` 里的 `< >` 只是占位符，敲命令时要删掉。
3. **不要在仓库里套娃**：`git clone` 新项目前，先 `cd` 退出当前 Git 仓库目录。
4. **先 Commit 再 Push**：`git push` 只会上传已经 `commit` 过的存档。
5. **开工先 Pull**：每天开始写代码前先 `git pull`，能避开绝大多数冲突。

---

## 四、后续进阶待学清单（实际用到再查）

- [ ] `git stash`：临时暂存写到一半的代码
- [ ] Pull Request (PR) & Code Review：团队协作代码审核流程
- [ ] `git revert`：安全撤销已推送到远程的提交
- [ ] `git reflog`：找回误删或误回退的提交
- [ ] `git tag` & `git rebase`：版本标签与提交历史整理
