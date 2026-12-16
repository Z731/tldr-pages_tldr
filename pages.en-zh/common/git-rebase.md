# git rebase

## English introduction

> Reapply commits from one branch on top of another branch.
> Commonly used to "move" an entire branch to another base, creating copies of the commits in the new location.
> More information: <https://git-scm.com/docs/git-rebase>.

## 中文介绍

> 将 commits 从一个分支合并到另一个分支上。
> 常用于跨分支的 commits 合并，在被合并分支的最头部构建新的 `commit`，表示合并完成。
> 更多信息：<https://git-scm.com/docs/git-rebase>.

## Command examples

- EN: Rebase the current branch on top of another specified branch:

`git rebase {{new_base_branch}}`

- 中文：在另一个分支的头节点合并当前分支：

`git rebase {{目标分支}}`

- EN: Start an interactive rebase, which allows the commits to be reordered, omitted, combined or modified:

`git rebase -i {{target_base_branch_or_commit_hash}}`

- 中文：启动交互式的合并任务，允许对提交的内容进行重新排序、省略、合并或修改：

`git rebase -i {{目标分支或 commit 的 hash}}`

- EN: Continue a rebase that was interrupted by a merge failure, after editing conflicting files:

`git rebase --continue`

- 中文：处理完冲突文件后，继续执行合并任务：

`git rebase --continue`

- EN: Continue a rebase that was paused due to merge conflicts, by skipping the conflicted commit:

`git rebase --skip`

- 中文：跳过冲突文件，继续执行合并任务：

`git rebase --skip`

- EN: Abort a rebase in progress (e.g. if it is interrupted by a merge conflict):

`git rebase --abort`

- 中文：终止正在执行中的合并任务（例如：对于正处于解决冲突中的任务，将其打断，恢复到合并前的状态）：

`git rebase --abort`

- EN: Move part of the current branch onto a new base, providing the old base to start from:

`git rebase --onto {{new_base}} {{old_base}}`

- 中文：将分支的部分 commits 生成新的 `commit`，移动到新分支的头节点：

`git rebase --onto {{目标分支}} {{当前分支}}`

- EN: Reapply the last 5 commits in-place, stopping to allow them to be reordered, omitted, combined or modified:

`git rebase -i {{HEAD~5}}`

- 中文：启动交互式的合并任务，对最近提交的 5 个 commits 进行重新排序、省略、合并或修改：

`git rebase -i {{HEAD~5}}`

- EN: Auto-resolve any conflicts by favoring the working branch version (`theirs` keyword has reversed meaning in this case):

`git rebase -X theirs {{branch_name}}`

- 中文：以当前分支优先的策略，自动处理分支间的冲突，执行合并：

`git rebase -X theirs {{分支名称}}`
