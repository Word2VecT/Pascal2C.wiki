### 1. 保证仓库为最新

首先，确保你本地 Git 仓库为最新。

```bash
git pull origin main
```

### 2. 创建新分支

从主分支创建一个新的分支。

```bash
git checkout -b <new-branch-name>  # 创建并切换到新分支，分支名采用 <方法名_名字缩写>，如：symbol_table_tangzinan
```

保证你的分支也是最新

```bash
git pull origin main
```

### 3. 开发并提交更改

在新分支上进行开发，完成后提交更改。

```bash
# 进行代码修改
git add .  # 或者添加具体的文件，例如 git add <file-name>
git commit -m "描述你的更改" # 规定格式：合适的 emoji + 你的内容，注意有空格，如：✨ new feature
```

### 4. 推送分支到远程仓库

将你本地的分支推送到远程仓库，以便进行代码审查或备份。

```bash
git push --set-upstream origin <new-branch-name> # 第一次在新分支提交
git push #后续提交
```

### 5. 合并分支

完成开发并通过代码审查后，可以将分支合并回主分支。

#### 5.1 切换到主分支并更新

确保主分支是最新的。

```bash
git checkout main
git pull origin main
```

#### 5.2 合并分支

将你的开发分支合并到主分支。

```bash
git merge <new-branch-name>
```

### 6. 解决冲突（如果有）

在合并过程中，如果遇到冲突，Git 会提示你解决冲突。解决后，提交合并结果。

```bash
# 打开相关文件并解决冲突
git add <resolved-files>
git commit -m "解决合并冲突"
```

### 7. 推送更新到远程

将合并后的主分支推送到远程仓库。

```bash
git push origin main
```

### 8. 删除本地和远程分支（可选）

如果不再需要该分支，可以删除它。

```bash
git branch -d <new-branch-name>  # 删除本地分支
git push origin --delete <new-branch-name>  # 删除远程分支
```