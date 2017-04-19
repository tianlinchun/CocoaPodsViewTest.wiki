### 创建CocoaPods的制作过程
1. 创建仓库
在GitHub上创建一个CocoaPodsViewTest的仓库，注意在创建时需要添加_lisense_类型。
* Repository name 
仓库名CocoaPodsViewTest，必填;
* Description 
仓库的描述信息，可选的;
* 仓库的公开性 
这里只能选Public，一个是因为Private是要money的，再一个Private别人看不到还共享个毛；
* 是否创建一个默认的README文件
 一个完整地仓库，都需要README说明文档，建议选上。当然不嫌麻烦的话你也可以后面再手动创建一个；
* 是否添加.gitignore文件
 .gitignore文件里面记录了若干中文件类型，凡是该文件包含的文件类型，git都不会将其纳入到版本管理中。是否选择看个人需要；
* license类型
正规的仓库都应该有一个license文件，Pods依赖库对这个文件的要求更严，是必须要有的。因此最好在这里让github创建一个，也可以自己后续再创建。这里我使用license类型是MIT。
2. 本地项目创建
使用xcode创建一个CocoaPodsViewTest的项目
3. 关联本地项目到GitHub仓库（或者将GitHub仓库git clone ... 下来）
* git init
* git remote add origin git@github.com:tianlinchun/CocoaPodsViewTest.git
* git fetch
* git merge origin/master master

4.##**添加Pods依赖库所需文件**
依赖库所需的文件格式为{project}.podspec格式,每个Pods依赖库必须有这个描述文件

添加{project}.podspec文件

pod spec create CocoaPodsViewTest
//Specification created at CocoaPodsViewTest.podspec
这样就生成了CocoaPodsViewTest.podspec文件,打开该文件添加内容,并删除不需要的:

Pod::Spec.new do |s|

  s.name         = "CocoaPodsViewTest"
  s.version      = "0.0.1"
  s.summary      = "A short description of CocoaPodsViewTest."

  s.description  = <<-DESC
添加该项目的简单描述，必须有
                   DESC

  s.homepage     = "https://github.com/tianlinchun/CocoaPodsViewTest"
  s.license      = "MIT"
  s.author       = { "tianlinchun" => "260628258@qq.com" }
  s.platform     = :ios,'6.0'

  s.source       = { :git => "https://github.com/tianlinchun/CocoaPodsViewTest.git", :tag => "#{s.version}" }
  s.source_files  = "CocoaPodsViewTest/CocoaPodsViewTest/CocoaPodsViewTest/*.swift}"//表示源文件的路径，注意这个路径是相对podspec文件而言的。
  #s.exclude_files = "CocoaPodsViewTest/Exclude"//表示源文件的路径，注意这个路径是相对podspec文件而言的。
  s.framework    = "UIKit"//需要用到的frameworks，不需要加.frameworks后缀。
  s.requires_arc = true
end
s.source_files指向循环滚动的核心代码放在项目的CocoaPodsViewTest/CocoaPodsViewTest/CocoaPodsViewTest/*.{swift}

提交到github

至此,需要的文件基本都准备好了,那么现在提交到github上

5.pod验证
pod lib lint
pod lib lint --allow-warnings (忽略警告)

// CocoaPodsViewTest passed validation.
如果有报错,会明确指出哪个地方出错,按提示信息修改

6.然后提交代码到github
git commit -am "version 0.0.1"
git push -u origin master

7. 打上标签
git tag 0.0.1
git push --tags
git push origin master
不出问题的话,就可以在github上看到最新提交的内容了

8. ##**上传{project}.podspec到CocoaPods官方仓库中**
要想一个CocoaPodsViewTest真正可以用,就得把生成的CocoaPodsViewTest.podspec文件提交到Cocoapods官方的Specs仓库中,才能被search到并使用

按照git的规则,要想向别人的仓库中添加文件,fork一份,添加修改,然后push给作者,等待审核,然而这条路已经被堵死了..
CocoaPods为我们提供了另外一个更方便安全的方法 trunk

8.1 Trunk的Register

如果第一次使用的话那么就需要注册了,需要cocoapods 0.33版本以上才支持

接下来的几个步骤需要自备梯子,否则可能会够不着
pod trunk register 260628258@qq.com 'tianlinchun' --description='my mbp' --verbose
以上命令是注册所需的,替换你的邮箱,用户名,以及描述内容, --verbose可以输入详细的debug

Please verify the session by clicking the link in the verification email that has been sent to 260628258@qq.com
你应该很快就会受到一封来自 CocoaPods 的邮件以验证你发起的“会话”。点击邮件提供的链接，完成你的账号验证。之后 CocoaPods 将会给你发来友好的欢迎信息：好棒，设置完成！

完成后需要去邮箱验证一下能继续往下操作
注册成功以后,可以使用

8.2 pod trunk me
查看注册信息,以及发布过得的Pods

8.3 提交{project}.podspec

在{project}.podspec文件的路径下执行

pod trunk push CocoaPodsViewTest.podspec
pod trunk push CocoaPodsViewTest.podspec --allow-warnings
这条命令做了如下三件事:

验证本地的podspec文件,也可以使用 pod lib lint验证
上传podspec文件到trunk服务
将{project}.podspec文件转为{poject}.podspec.json文件
如果没有报错的话,那么基本就妥了
使用
 🎉  Congrats

 🚀  CocoaPodsViewTest (0.0.1) successfully published
 📅  April 18th, 21:29
 🌎  https://cocoapods.org/pods/CocoaPodsViewTest
 👍  Tell your friends!

9.终端执行 pod search CocoaPodsViewTest就可以找到了,如果没有找到 pod setup再试一下


10.当需要其他人来共同维护你的代码,需要提供权限,
pod trunk add-owner CocoaPodsViewTest chrislian@163.com
参考链接:
[ CocoaPods详解之----制作篇](http://blog.csdn.net/wzzvictory/article/details/20067595)
[Publish Your Pods on CocoaPods with Trunk](http://www.tuicool.com/articles/jUN3aa)