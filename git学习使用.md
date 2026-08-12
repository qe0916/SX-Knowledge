# Git基础知识和常用命令学习

## 基础知识

1. Git配置
- /etc/gitconfig 文件: 包含系统上每一个用户及他们仓库的通用配置。 如果使用带有 --system 选项的 git config 时，它会从此文件读写配置变量。
- ~/.gitconfig 或 ~/.config/git/config 文件：只针对当前用户。 可以传递 --global 选项让 Git 读写此文件。
- 当前使用仓库的 Git 目录中的 config 文件（就是 .git/config）：针对该仓库。
- 每一个级别覆盖上一级别的配置，所以 .git/config 的配置变量会覆盖 /etc/gitconfig 中的配置变量。

在 Windows 系统中，Git 会查找 $HOME 目录下（一般情况下是 C:\Users\$USER）的 .gitconfig 文件。 Git 同样也会寻找 /etc/gitconfig 文件，但只限于 MSys 的根目录下，即安装 Git 时所选的目标位置。

2. 修改Git的文本编辑器
   emacs是其他的文本编辑器,使用其他文本编辑器时,更改emacs处对应的位置即可
   
   ```
   git config --global core.editor emacs
   ```

3. 检查配置信息
   如果想要检查你的配置，可以使用 git config --list 命令来列出所有 Git 当时能找到的配置。
   输入 git config ："某一项的名字" 来检查 Git 的某一项配置

## Git常用命令

1. 创建版本库
   
   ```
   git clone <url>                  #克隆远程版本库
   git init                         #初始化本地版本库
   ```

2. 修改与提交
   
   ```
   git status                       #查看状态
   git diff                         #查看变更内容
   git add .                        #跟踪所有改动过的文件
   git add <file>                   #跟踪指定的文件
   git mv <old><new>                #文件改名
   git rm<file>                     #删除文件
   git rm --cached<file>            #停止跟踪文件但不删除
   git commit -m "commit messages"  #提交所有更新过的文件
   git commit --amend               #修改最后一次改动
   ```

3. 查看提交历史
   
   ```
   git log                    #查看提交历史
   git log -p <file>          #查看指定文件的提交历史
   git blame <file>           #以列表方式查看指定文件的提交历史
   ```

4. 撤销
   
   ```
   git reset --hard HEAD      #撤销工作目录中所有未提交文件的修改内容
   git checkout HEAD <file>   #撤销指定的未提交文件的修改内容
   git revert <commit>        #撤销指定的提交
   git log --before="1 days"  #退回到之前1天的版本
   ```

5. 分支与标签
   
   ```
   git branch                   #显示所有本地分支
   git checkout <branch/tag>    #切换到指定分支和标签
   git branch <new-branch>      #创建新分支
   git branch -d <branch>       #删除本地分支
   git tag                      #列出所有本地标签
   git tag <tagname>            #基于最新提交创建标签
   git tag -d <tagname>         #删除标签
   ```

6. 合并与衍合
   
   ```
   git merge <branch>        #合并指定分支到当前分支
   git rebase <branch>       #衍合指定分支到当前分支
   ```

7. 远程操作
   
   ```
   git remote -v                   #查看远程版本库信息
   git remote show <remote>        #查看指定远程版本库信息
   git remote add <remote> <url>   #添加远程版本库
   git fetch <remote>              #从远程库获取代码
   git pull <remote> <branch>      #下载代码及快速合并
   git push <remote> <branch>      #上传代码及快速合并
   git push <remote\> :<branch/tag-name\>  #删除远程分支或标签
   git push --tags                       #上传所有标签
   ```

最常用命令流程
初始化本地仓库：
git init
追踪所有文件
git add .
本地提交
git commit -m "提交信息"
命名本地分支
git branch -M 分支名
关联远程仓库
git remote add origin 仓库地址（为.git结尾的链接）
本地代码推送至远程仓库的对应分支
git push -u -origin 分支名字