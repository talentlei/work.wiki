##安装thrift
1. 简介

Thrift是Facebook的一个开源项目，主要是一个跨语言的服务开发框架。它有一个代码生成器来对它所定义的IDL定义文件自动生成服务代 码框 架。用户只要在其之前进行二次开发就行，对于底层的RPC通讯等都是透明的。目前它支持的语言有C++, Java, Python, PHP,   Ruby, Erlang, Perl, Haskell, C#, Cocoa, Smalltalk, and OCaml.

1. 下载thrift

> wget http://labs.renren.com/apache-mirror//thrift/0.9.0/thrift-0.9.0.tar.gz

1. 安装依赖包

> sudo apt-get install libboost-dev libboost-test-dev  libboost-program-options-dev libevent-dev automake libtool flex bison  pkg-config g++ libssl-dev ant

1. 解压

> tar -zxvf thrift-*.tar.gz

进入目录cd thrift-*

1. 安装编译

> ./configure

> make

> sudo make install

遇到错误

没有规则可以创建“libtutorialgencpp.la”需要的目标“../../lib/cpp/libthrift.la

##gcc-4.1.2 安装
http://blog.csdn.net/firefoxbug/article/details/7519565