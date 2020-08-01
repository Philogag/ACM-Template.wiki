## Git 工具使用说明

### 初始工作
+ `git init`: 初始化本地代码仓库  
+ `git clone 远程地址 本地文件夹`: 拉取远程仓库到本地文件夹  

### 本地仓库管理
+ `git add .`: 为所有本地修修改添加索引 
+ `git commit -t "备注"`: 为当前所有已添加的索引创建快照  
+ `git log`: 查看所有commit记录

#### 本地分支管理
+ `git branch`
    + `--list`: 查看分支列表
    + `-m oldname newname`: 重命名分支
    + `-d name`: 删除分支(需要切换到其他分支)
    
+ `git checkout 分支名称`: 切换到分支
    + `-b `: 新建并切换到分支
    + 使用commit id~的前几位~作为分支名称可以从commit创建临时分支

+ `git reset --hard HEAD^`: 将当前分支退回到上一次commit
+ `git reset --hard HEAD^ ^`: 退回到上上次commit
+ `git reset --hard HEAD^ n`: 退回到n次commit前的状态  

***警告: reset操作会导致中间commit的代码丢失***

### 远程仓库
+ `git remote`
    + `add 仓库别名 远程仓库地址`: 链接一个远程仓库
+ `git push 仓库别名 本地分支`: 将本地分支推送到远程仓库的默认分支
+ `git push 仓库别名 本地分支:远程分支`: 将本地分支推送到远程仓库的指定分支
+ `git push`: 快速推送(仅当链接过本地分支与远程分支之后有效)
> p.s.
> git会记录每一个分支的最后一次推送所对应的远程分支, 用作下次快速推送的目标

+ `git fetch 仓库别名`
    + 下载指定远程仓库的所有分支
    + 可指定远程分支

+ `git pull <仓库别名> <远程分支名>:<本地分支名>`
    + 拉取远程仓库的分支并入指定本地分支
    + 本地分支省略时并入当前活动分支