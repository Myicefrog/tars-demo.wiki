# Welcome to the tars-demo wiki!
熟悉一份源代码的最好的方式是自己亲手实现一遍，然而现在像tars这样代码动辄上万行，很难让新手短时间内入手。所以才有了写这篇文章的动机。我想用几个月的业余时间，从最基本的epoll模型开始，搭建tars的主框架。

目前进度：
完成epoll的ET LT模型

在tars命名规则下重建epoll，单线程，注意通知方式与经典不同

加入锁模型 线程模型 队列模型

上述三个模型与现有epoll模型联合调试

多线程调试初步完成，重构连接部分代码，使用BindAdapter

在map<int, BindAdapter>    _listeners体会使用指针的必要性

