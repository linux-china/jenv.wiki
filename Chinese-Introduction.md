jenv: Java enVironment Manager，管理Java的开发环境。 当你从github clone出代码后，发现build.xml, pom.xml和build.gradle等文件，你突然发现Ant，Maven和Gradle还米有安装，太悲催啦。 你发现一个gist非常不错，想要运行一下，突然发现gist是Groovy代码，靠，还没有安装Groovy。开发完成后，应用要做jdk 1.5的兼容，突然发现1.5的环境还没有。所有这些和环境相关的问题就是jenv要解决的问题，而且以一种非常简单的方式。

###为何要选择jenv？
建立一个Java的开发环境不容易，你首先要安装Jdk，接下来你要下载各种工具，如ant，maven等，接下来是各种web server，你需要浪费很多的时间在下载安装。安装的过程也非常繁复，你需要设置各种XXX_HOME，修改PATH变量等。过一段时间后，遇到工具升级，你又要重新修改XXX_HOME，调整PATH变量，又会浪费你不少时间。选择jenv后，你会拥有：

* 安装Java的版本非常容易，不管是6，7还是8
* 安装工具很容易，Ant、Maven、Tomcat非常简单，一个指令完成，没有XXX_HOME设置，不需要调整PATH
* 维护版本很容易，只需要安装新版本，然后卸载老版本就可以啦，其他没有工作
* 目录是标准和规范的，所有的candidate都安装在.jenv/candidates目录下，并且安装candidate/version进行目录划分，这对IDE也非常友好，在IDE中可以直接扫描出指定版本的jdk、tomcat、maven等等。
* 扩展容易。你可以fork jenv，在公司内部形成一个特定版本的jenv来管理内部的开发。如tomcat是经过调整的，已经包含数据源、mail session等，公司内部特定的工具等
* 清静啦：.bash_profile中没有那么多设置啦，PATH也没有那么长啦，你不用再做繁琐低级的工作啦。

###jenv基本介绍：
jenv命令主要包含三个部分： command, candidate 和 version。command为命令，如install ,list等，表示要执行某一操作； candidate就是应征者的名称，如java，ant等，表示可以被安装的开发包或者工具，是命令的操作对象；version是应征者的版本，如3.0.4, 2.2.1等，某些指令需要用到版本，如安装，设置为默认等。 所有的命令可以通过 jenv help获取。 所有的应征者的信息通过 jenv candidates获取，某一candidate的版本列表通过 jenv list canidate_name 来获取。

###jenv安装和更新
jenv的安装非常简单，你只需要打开你喜欢的控制台(xterm,iTerm等)，然后输入 curl -s get.jvmtool.mvnsearch.org | bash  就可以完成安装，然后你重新打开控制台或一个控制台tab或者在控制台输入 source $HOME/.jenv/bin/jenv-init.sh 即可。升级也非常简单，只需要执行 jenv selfupdate，然后重新打开terminal即可。由于jenv采用离线方式存储相关的数据，所以建议你每1-2天进行更新，当然jenv后期会加入更新提示，提示用户进行更新。
jenv支持bash completion，你只要在.bash_profile中添加source "$HOME/.jenv/commands/completion.sh"即可，接下来使用TAB完成command, candidate和version的自动提示。

###jenv的基本操作
jenv安装完毕后，接下来我们就需要安装Java开发环境，首先我们要了解jenv支持哪些候选者，输入 jenv candidates 就可以看到candidate列表。 接下来我们输入 jenv list java 查看可用的java版本，jenv会根据你当前操作系统情况下载对应的版本，主要是OS和32位64位的区别。执行 jenv install java 1.7.0_13 安装指定版本的Java，安装完毕后执行java --version或者echo $JAVA_HOME进行查看。

前面已经介绍啦 jenv candidates 是显示所有应征者列表， jenv list candidate_name 是显示某一candidate的版本列表， jenv install candidate_name version 是安装某一版本的candidate。接下来还有一个就是jenv use和jenv default。由于一个candidate有多个版本，如果我们想做版本切换，那么就使用jenv use candidate_name version，这样就可以切换到candidate的指定版本上。如果我们想设置某一版本作为candidate的默认版本，这样在系统启动后就可以直接使用默认的candidate，如对应的XXX_HOME和PATH的调整。通过 jenv default candidate_name version 就可以设置candidate的默认版本。你可以通过 jenv current candidate_name 来查看默认版本的信息。 如果你想卸载candidate的某一版本，通过 jenv uninstall canidate_name version即可完成。

处于便捷考虑还提供了下面的一些指令：

* cd:  进入到candidate的安装目录。 有的时候我们需要修改软件的相关配置，我们需要进入安装目录，使用 jenv cd candidate_name [version]  即可。 如果省略version则会进入默认版本的安装目录。 

### jenv集成了哪些candidate
jenv支持哪些candidate？jenv主要是管理Java下的SDK和Tool，Library不在所属的范围，Java中Library主要是通过maven和gradle进行管理，所以没有必要让jenv来管理Library。 jenv支持的SDK和Tool各种各样，没有特定的要求，当然并不是所有的工具都会包含到，如果遗漏了一些工具，你可以给我(@linux_china) 留言，我会及时加上。由于一些工具的商业授权问题，可能不会被包含，希望谅解。

### jenv和git的集成
有些时候我们的candidate是保存在git仓库中的，我们通过版本控制来控制candidate更新，这个时候我们可以通过install命令安装这些candidate。由于这些candidate还没有被中央仓库创建，所以我们需要在 ~/.jenv/db下创建一个candidates_local的文件，然后添加candidate名称。接下来我们就可以通过以下命令安装基于git的candidate：
    
    $jenv install candidate_name version git@github.com:linux-china/groovy_scripts.git
以后更新也很简单，执行：

    $jenv update candidate_name
###IntelliJ IDEA集成
jenv的命名和目录是标准的。应征者名称都是产品的名称，版本也是对应的。所有的candidate都安装在.jenv/candidates目录下，并且以candidate_name/version这个目录进行组织。有了标准后，就会被其他工具所识别。jenv IntelliJ Plugin会自动扫描jenv安装目录，自动发现可用的Java版本、各种Web Server等，自动为Groovy Plugin，Scala Plugin等设置对应语言的安装目录，在IDEA中几乎不需要进行任何设置就会完成所有相关的依赖设置。