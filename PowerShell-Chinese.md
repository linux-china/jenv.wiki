jenv刚开始只支持Unix Like的操作系统，在Windows下也是通过Cygwin完成的，但是考虑到好多Windows程序员的习惯性，同时Cygwin支持也有不少bug，
所以开发了原生支持Windows系统的PowerShell版本。 PowerShell在Windows 7以后的系统都自带啦，因此普遍性和使用上更贴近Windows的用户。

### 安装 jenv PowerShell版本
首先打开PowerShell，然后运行以下命令：
     
      (new-object Net.WebClient).DownloadString("http://get.jenv.io/GetJenv.ps1") | iex

这样jenv就安装好啦，当然我们需要关闭PowerShell，然后重新打开就可以啦，然后输入 'jenv help'进行测试。
如果出现PowerShell脚本无法执行的情况，主要是Windows的安全策略问题，请以管理身份运行PowerShell，然后执行：

      set-executionpolicy remotesigned

调整以下脚本的执行策略即可。

## jenv对Windows做了什么？

* jenv其实就是一个PowerShell的Module，这样就可以在PowerShell实现jenv需要的功能，相关的代码你可以在
C:\Users\用户名\Documents\WindowsPowerShell\Modules\jenv 下找到。
* jenv在 C:\Users\用户名\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1添加'jenv init'钩子，负责jenv的初始化
* jenv另外需要一个目录保存Java环境设计的开发工具等，如jdk, ant, maven等，这个目录默认是c:\jenv，当然你可以修改这个目录，参考jenv Tips


### jenv Tips

* jenv默认是安装到c:\jenv目录下，这对很多程序员是不能接受的，你可以通过创建一个环境变量JENV_DIR然后指向新的目标目录，如d:\jenv，然后将c:\jenv移动到新的目录下即可。
* 由于jenv powershell版本一直还处于开发中，所以你可能需要执行'jenv selfupdate'进行更新jenv自身的更新
* 由于jenv采用同步机制更新软件仓库的元信息，这样才能保证工具的最新版本信息，所以你需要定期执行'jenv repoupdate'更新仓库。

### jenv命令

* list: 列出某一candidate包含的版本，如 jenv list maven
* install: 安装某一candidate的版本，如 jenv install maven 3.2.1
* default: 将candidate的某一版本设置为默认，如 jenv default java 1.8.0_05
* use: 临时使用candidate的某一版本，如 jenv use java 1.6.0_45
* repoupdate: 更新jenv的工具仓库，主要是保持本地仓库元信息与中心仓库同步
* uninstall: 卸载某一candidate的版本，如 jenv uninstall maven 2.2.1
* current: 当前candidate使用的版本，如 jenv current maven

