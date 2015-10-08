## Version 3.2

1. esf变量前缀由`esf-`变更为`esui-`;
2. 移除`controlHelper`对象,原用到`controlHelper`对象的地方需使用控件对象实例的`helper`属性替换;
3. 添加对标签属性类型自动识别，对数字、布尔值进行自动类型转换，对特殊情况需用到字符串"1"，"true"等情况，属性声明时添加单引号，如`<div data-ui-value="'true'">`。

