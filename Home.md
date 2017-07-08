## GitHub Practice
###基础架构的改变

GitHub的服务器主要运行Ubuntu，都通过Puppet管理，自动化配置是关键所在，这样才能快速实现任何修改，尤其是安全更新和新功能发布方面。

Roberts认为，抛开运营团队不谈，GitHub网络最牛逼的是GitHub自己开发的聊天机器人程序——Hubot，可以完成图片查找、日志搜索等各种任务。从某种程度上，Hubot完全改变了GitHub的运营方式。GitHub的安全团队还在OS X桌面系统使用Puppet（Github开源项目Boxen），可以管理散布于不同地理位置的笔记本电脑，方便开发者的项目协作。

###安全方法与工具的改变

对于任何一个提供软件下载的站点，人们首先会质疑这个网站是作何确保软件没有被植入恶意程序。对于GitHub这样的代码托管站点，这个问题尤为突出。GitHub采取的方法是重点保护项目的创建者和管理者，增加了两步认证等安全访问控制手段，没有授权访问，恶意用户就无法向代码库中注入恶意代码或木马程序。对于那些突破认证环节的例外事件，GitHub的安全团队会快速响应，与项目拥有者、整个社区和支持团队一起分析被感染代码，并尽快下架。

在日常工作中GitHub的安全团队使用的工具既有商业化的，也有开源的，甚至还包括自行开发的内部工具。

例如GitHub的安全团队喜欢使用Splunk分析日志，同时也使用ELK进行分析，数据分析方面还经常使用Graphite。GitHub的应用安全团队还经常使用Brakeman、Burp proxy以及大量定制化的代码和工具。

事件响应方面GitHub的安全团队喜欢使用Maltego进行调查，使用Cuckoo Sanbox进行恶意软件分析，使用OSXCollector和Autopsy进行取证分析，同时还在研究Google的GRR项目在远程取证方面的应用。

## References
* [安全专业人士最爱的19个GitHub开源项目](http://www.yuntoutiao.com/yun/yunanquan/5688.html) 
* [掘金](https://juejin.im)
* http://vipread.com
* https://toutiao.io 开发者头条，程序员分享平台
* http://www.yunweipai.com/ 运维派
* http://www.hackdig.com 黑客技术
* https://www.sec-un.org/ 
* http://www.199it.com
* http://www.dtcj.com/ 很多研究报告
* https://community.qingcloud.com/category/9/qingcloud-insight


