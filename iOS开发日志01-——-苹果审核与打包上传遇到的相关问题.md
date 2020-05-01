###  1、打包一直卡在“Authenticating with the iTunes store...”
**原因**:

* 1、上传ipa包都是使用Java的iTMSTransporter程序来处理的;
* 2、iTMSTransporter上传应用时，依赖着jar文件;

所以一般这个问题的卡顿是出现在第一次升级系统之后，因为jar没有下载下来。

----

**解决方法**:

先去缓存的文件位置：
```
/Users/你的电脑用户名/Library/Caches/com.apple.amp.itmstransporter/
```
查看一下这个文件夹大大小，一般来说是3M左右，而实际上应该是在60M以上，所以，接下来就是把jar包下载到本地。
如果没有安装上传工具Transporter,则就使用xcode的iTMSTransporter，位置应该在：
```
/Applications/Xcode.app/Contents/SharedFrameworks/ContentDeliveryServices.framework/itms/bin/iTMSTransporter
```
直接将程序路径拖到命令行运行即刻;

如果有安装Transporter，则可以使用缓存文件中的iTMSTransporter。
一般位置在：
```
/Applications/Transporter.app/Contents/itms/bin/iTMSTransporter
```
运行结束后，应该会下载一堆缓存文件,下载结束后，应该就可以上传成功了。

如果说运行程序后，jar文件下载也始终很难下载下来，则可以直接通过浏览器下载下来，放到"/Library/Caches/com.apple.amp.itmstransporter/obr/2.2.0/"目录下,网站应该是:
```
 https://contentdelivery.itunes.apple.com/transporter/repositories/j2se8/2.0.0/bundles/org.xerial.sqlite-jdbc-3.27.2.1.jar
```



