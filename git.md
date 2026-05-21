-- 常用git命令整理

git config --global user.name “leleda”

git config --global user.email “glelezgz@163.com”

-- 配置ssh端口
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy https://127.0.0.1:7890

-- 添加远程仓库位置
git remote add origin git@github.com:leleda/test.git

-- 重新指定远程仓库位置
git remote set-url github https://github.com/leleda/Git_python.git

#如何确认本地有哪些远程仓库
git remote -v

#查看远程仓库有哪些分支
git branch -a

-- 推送到远程仓库
git push -u github main

-- 删除远程别名
git remote remove github_test

-- 删除远程分支
git push github --delete master

-- 添加以及提交
git add lele.txt
git commit -m  "test code"


