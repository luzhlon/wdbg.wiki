
这些API为DBGENG提供的功能以外的接口

* peinfo([module,] attribute ...)
  - 获取module的PE文件属性，可指定多个
  - 若module为指定，则获取索引为0的module的信息
  - 目前可获取的属性有'EntryPoint' 'ImageSize' 'Machine' 'Subsystem'
  - 返回按attribute顺序排列的属性值列表
