
## 使用pywdbg的环境

* python3
* umsgpack package
* pywdbg directory

pywdbg使用python3编写，同时依赖于umsgpack这个包(用于高效的RPC交互)，这个包可通过pip3工具安装。

pywdbg需要导入wdbg模块，使用前确保pywdbg的目录已经在python的搜寻目录里：
* import sys; sys.path.append('PYWDBG目录')
* PATHONPATH环境变量

## 连接到调试器后台

* wdbg.connect
* wdbg.startup

pywdbg是wdbg调试器的前台，使用前需要先启动wdbg后台程序，根据输出的端口号调用wdbg.connect(addr, port)连接到后台，连接成功后会返回一个wdbg.WDbg对象

不过对于一般的本地调试，不需要手动去连接。使用wdbg.startup(arch = 'x86')函数，pywdbg可以自动搜寻wdbg的路径，然后wdbg作为子进程被启动，pywdbg调用connect连接到wdbg后台，返回结果和connect是一样的

## WDbg对象

WDbg对象代表了wdbg所提供的接口，所有的RPC调用都通过WDbg对象来进行，看起来就像本地调用一样

## API

* wdbg.connect(addr, port)
  - 连接到wdbg后台，addr为wdbg后台所在的IP地址，port为wdbg监听的端口号
  - 成功返回WDbg对象，否则返回None
* wdbg.startup(arch = 'x86')
  - 启动本地的wdbg并连接，arch为要启动的版本(32位的还是64位的)，只能为'x86'或者'x64'
  - 返回值和connect一样，成功返回WDbg对象，否则返回None

-------------------------------

* WDbg.cmdloop()
  - 启动命令行循环，和windbg的命令一致
  - 此函数会循环要求用户输入一行命令，并发送给wdbg后台执行，执行结果会通过wdbg内部的函数输出到控制台上
  - 按CTRL-C可以终止命令行循环
