常规操作
0.在git或码云创建远程仓库 dev

1.git pull									//获取到远程新增的分支

2.git checkout -b *** {origin/***}			//创建并切换到***分支(同时关联远程分支) --->查看关联关系 git branch -vv

3.开发ing

4.git status 								//查看当前分支的修改情况(见上)

5.git add ***								//(可能多次)将修改文件添加到本地仓库(可采用 git add -all 一次性提交但要确保不要提交无用文件)
	想删除则用 git rm ***

6.git commit -m "提交说明"					//提交到本地仓库

7.git push origin dev						//合入到远程仓库 dev

8.git checkout master						//切回 master 分支

9.git merge dev								//合并 dev 分支

10.git push									//推送

11.git branch -d dev						//删除本地分支dev(强制方式:git branch -D dev)

12.git push origin --delete dev				//删除远程分支dev



-------配置命令
git config --list			查看Git所有配置

git config --global --unset	删除全局配置项

git config --global --edit	编辑配置文件


打标签
https://git-scm.com/book/zh/v2/Git-%E5%9F%BA%E7%A1%80-%E6%89%93%E6%A0%87%E7%AD%BE