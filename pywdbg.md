
## 使用pywdbg的环境

* **python3**
* **u-msgpack-python** package
* **sys.path**

pywdbg使用python3编写，同时依赖于u-msgpack-python这个包(用于高效的RPC交互)，这个包可通过pip3工具安装。

pywdbg需要导入wdbg模块，使用前确保pywdbg的目录已经在python的搜寻目录里：
* import sys; sys.path.append('PYWDBG所在目录')
* PATHONPATH环境变量

## 连接到调试器后台

pywdbg是wdbg调试器的前台，使用前需要先启动wdbg后台程序，然后pywdbg连接到后台才能正常工作。不过这个过程对于用户是透明的，用户只需要调用wdbg.startup函数便可使pywdbg自动启动wdbg并连接

* wdbg.startup(arch = 'x86', path = None)
  - 启动本地的wdbg并连接，arch为要启动的版本(32位的还是64位的)，只能为'x86'或者'x64'；path为wdbg程序的完整路径，若指定了path参数，arch参数则被忽略
  - 返回值和connect一样，成功返回WDbg对象，否则返回None
* wdbg.connect(addr, port)
  - 连接到wdbg后台，addr为wdbg后台所在的IP地址，port为wdbg监听的端口号
  - 成功返回WDbg对象，否则返回None

## WDbg对象

WDbg对象代表了wdbg所提供的接口，所有的RPC调用都通过WDbg对象来进行，这可以让用户感觉调用API更直观一些，更像本地函数调用

### 常用API

* WDbg.cmdloop()
  - 启动**命令循环**，和windbg的命令一致
  - 此函数会循环要求用户输入一行命令，并发送给wdbg后台执行，执行结果会通过wdbg内部的函数输出到控制台上
  - 按CTRL-C可以终止命令行循环
* WDbg.create(path) ---- **创建进程**并调试
* WDbg.attach(p) ------- 若p为整数，则将p作为系统PID来**附加进程**；若p为字符串，则将其视为程序路径，创建进程并附加调试
* WDbg.attachkernel(opt) 附加到**内核调试**，opt为附加内核调试的选项，一般为
* WDbg.stepover() ------ 单步跳过
* WDbg.stepinto() ------ 单步进入
* WDbg.go() ------------ 继续运行
* WDbg.end_detach() ---- 与调试目标分离
* WDbg.end_terminate() - 终止调试目标(杀死进程)

### 断点处理

* WDbg.addbp(pos, **opts) 使用此函数添加断点，pos为要下断的地址，可以为整数或者字符串(比如kernel32!CreateFileA)，执行成功后会返回一个Breakpoint对象

Breakpoint对象有如下属性：
* callback 应该为接收一个参数的callable对象，断点触发时被调用，参数为对应的Breakpoint对象。若返回K.STATUS.GO状态码，断点不会交给用户处理（调试器不会中断），被调试程序继续运行
* id 此断点的ID
* pos 调用addbp时传入的pos值

Breakpoint对象的方法：
* enable(b = true) 启用或禁用此断点
* remove() 移除此断点 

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
