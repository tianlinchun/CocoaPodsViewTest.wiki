### 创建CocoaPods的制作过程
1. 创建仓库
在GitHub上创建一个CocoaPodsViewTest的仓库，注意在创建时需要添加_lisense_类型。
2. 本地项目创建
使用xcode创建一个CocoaPodsViewTest的项目
3. 关联本地项目到GitHub仓库
* git init
* echo "# CocoaPodsViewTest" >> README.md
* git commit -am "first commit"
* git remote add origin git@github.com:tianlinchun/CocoaPodsViewTest.git
* git fetch
* git merge origin/master master