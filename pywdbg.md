
## 使用pywdbg的环境

* python3
* u-msgpack-python package
* pywdbg directory

pywdbg使用python3编写，同时依赖于u-msgpack-python这个包(用于高效的RPC交互)，这个包可通过pip3工具安装。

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

### 连接调试器

* wdbg.connect(addr, port)
  - 连接到wdbg后台，addr为wdbg后台所在的IP地址，port为wdbg监听的端口号
  - 成功返回WDbg对象，否则返回None
* wdbg.startup(arch = 'x86')
  - 启动本地的wdbg并连接，arch为要启动的版本(32位的还是64位的)，只能为'x86'或者'x64'
  - 返回值和connect一样，成功返回WDbg对象，否则返回None

### 常用API

下面几个是通过pywdbg包装过的API，其它接口和**RPC的API**用法一致

* WDbg.cmdloop()
  - 启动**命令循环**，和windbg的命令一致
  - 此函数会循环要求用户输入一行命令，并发送给wdbg后台执行，执行结果会通过wdbg内部的函数输出到控制台上
  - 按CTRL-C可以终止命令行循环

* WDbg.stepover() ------ 单步跳过
* WDbg.stepinto() ------ 单步进入
* WDbg.go() ------------ 继续运行

### 事件处理

* WDbg.event(name, func = None)
  - 若传递func参数，表示**注册事件处理函数**；若不传递，表示**获取事件处理函数**
  - 在注册事件处理函数之前需要先获取事件处理函数，可以在自己的事件处理函数中调用之前获取到的事件处理函数。当然，这不是必须的
  - name可接受的事件类型(字符串)，如果name参数不在这些里面，则会抛出异常
    * CREATE_PROCESS
    * CREATE_THREAD
    * EXIT_PROCESS
    * EXIT_THREAD
    * BREAKPOINT
    * EXCEPTION
    * LOAD_MODULE
    * UNLOAD_MODULE
    * SYSTEM_ERROR
  - 每个事件处理函数所接收的参数是不同的，不过第一个参数总是当前的RPC会话对象。具体的可以参考IDebugEventCallbacks，如果你不确定，可以使用变长参数
