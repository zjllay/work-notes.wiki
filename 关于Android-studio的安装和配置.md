# * Android studio下载地址
https://developer.android.com/studio/
# * JDK下载地址
http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
# * 安装配置
## JDK配置：
1. classpath        .;%JAVA_HOME%\lib\dt.jar;%JAVA_HOME%\lib\tools.jar;
2. path             %USERPROFILE%\AppData\Local\Microsoft\WindowsApps
3. JAVA_HOME        C:\Program Files\Java\jdk1.8.0_141%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin;%ANDROID_SDK_HOME%\platform-tools;%ANDROID_SDK_HOME%\tools;%ANDROID_SDK_HOME%\build-tools\25.0.2;
## 问题1：CLASSPATH   
Failed to open zip file.
Gradle's dependency cache may be corrupt (this sometimes occurs after a network connection timeout.)
Re-download dependencies and sync project (requires network)
Re-download dependencies and sync project (requires network)
### 解决方案：
1. 找到用户目录，然后找到.gradle文件夹，删掉后重新打开Android studio
### gradle文件下载
1. https://gradle.org/
2. http://services.gradle.org/distributions/