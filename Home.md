Welcome to the devops-platform wiki!

First designed 1 year ago.Db service includes sqlite and redis.Web frame is webpy.
The controller (or is called as agentserver) used paramiko + shell ,做出来之后发现有一个类似的东西叫做Ansible.它也是用paramiko模块进行的设计.(My English is so sick...- -.)

最近接触saltstack,支持salt-api,可以使用restful api进行远程调度.
在交互过程需要进行认证，salt-master服务器上通过自制crt和key 进行账户认证，获取token，后续请求需携带token进行交互。
近期准备将salt-api的调用集成到自己的平台中，替换掉之前类似ansible的集群管理方式。
增加一个salt－api管理的界面，并且制作一个自动安装包。


   