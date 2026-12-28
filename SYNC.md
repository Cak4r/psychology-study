# 在不同电脑上续学

[回到进度页](PROGRESS.md) · [课程目录](README.md)

## 学习开始时

首次使用见 [克隆命令](README.md)。私有仓库要求 GitHub 登录；若用 GitHub Desktop，可从自己的仓库列表选择 psychology-study 并克隆。只想先读几页，登录后在 GitHub 上点开 Markdown 也可以。

以后在本地仓库内先检查是否还有未保存的修改，再拉取更新。

```bash
git status --short
git pull --ff-only
```

如果显示本地有修改，先确认是哪台电脑留下的笔记。遇到分叉或冲突，保留两边的记录并对照合并，避免覆盖另一台电脑的进度。

## 离开这台电脑前

1. 请陪学助手更新 [PROGRESS.md](PROGRESS.md)，或手动改页首链接、进度表和最后一条记录。若在网页版 GitHub 编辑并提交，直接在另一台电脑拉取即可。
2. 本地编辑后，在仓库目录运行以下命令。提交前看一遍差异，只同步愿意放到私有 GitHub 的内容。

```bash
git diff -- PROGRESS.md
git add -- PROGRESS.md
git commit -m "更新心理学续学进度"
git push
```

3. 若首次提交提示需要 Git 身份，可在 GitHub Desktop 中配置作者身份，或在该仓库使用自己的 Git 用户名和邮箱。推送成功后，另一台电脑运行 `git pull --ff-only`，再读进度页。

**隐私提示**　`private/` 中的新文件默认由 Git 忽略。里面的草稿和个人记录仅在本机，换电脑后不会自动出现。原练习册是空白版，另存副本比直接覆盖方便。
