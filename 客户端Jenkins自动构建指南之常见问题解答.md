1、构建过程中，不断出现"xcodebuild"想要访问您的钥匙串中的秘钥“xcode apple id access”弹窗，如下图：
![](./images/attach-29.png)

解决办法：输入钥匙串密码，点击始终允许，之后便不会再弹出此窗啦。

2、为什么在构建步骤Execute Shell中直接使用Shell文件调用传参，而不是引入后调用方法调用传参。  
答：因为使用后者方式调用会在再Jenkins的日志输出中显示所有的Shell命令，这是我们不希望出现的，所以使用此方法来避免这种情况出现。   

3、在Jenkins日志中，如何输出带颜色的文字。  
答：安装Jenkins插件AnsiColor，此插件将支持[ANSI escape sequences](https://link.zhihu.com/?target=https%3A//en.wikipedia.org/wiki/ANSI_escape_code)颜色输出。

4、为什么在Shell的调用中使用的是文件传参，而不是方法传参？   
答：因为如果使用方法传参，那么所有的执行命令都将在Jenkins日志中输出，这对于产品使用者来说是一个不好的体验，另外这对于一个强迫症开发人员来说也是不可接受的，而文件传参则可以解决此问题。  