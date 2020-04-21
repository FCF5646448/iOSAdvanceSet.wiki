### 问题描述：
集成腾讯移动直播SDK时，将所有frameworks拖进项目之后，编译发现一直报**"..xx/ImSDK.framework bundle format unrecognized, invalid, or unsuitable”**的问题。导致一直无法跑起来。


经过反复推敲与查找，发现ImSDK.framework与carthage下的几个库都编译到了.app包里的framework下了。（ps：可以在“资源库/Developer/Xcode/DerivedData/xxxxxxx项目名称/Build/Product/Debug_xx.iphones/xxx.app”找到对应的.app，然后查看包内容，就可以看到一个大概的编译过程）。


所以去Xcode的Build Phases中查看Embed Frameworks,发现正好ImSDK.framework也被Code sign On Copy勾选上了。所以去掉勾选，删掉ImSDK.framework，重新编译就通过了！！


### 剧情翻转

后续发现是因为APP导入了两个ImSDK.framework导致的问题。所以删除重复的就OK了。所以重复导入的framework也会导致上诉问题哦！！