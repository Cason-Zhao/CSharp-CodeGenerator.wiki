# Welcome to the CSharp-CodeGenerator wiki!
> 本仓库旨在生产各种各样的代码生成器。  
> [官网API](https://learn.microsoft.com/zh-cn/visualstudio/extensibility/open-folder?view=vs-2022)

## 一、分组
分为Winform、Vsix、

## 二、Vsix
* 生成代码片段（在文件中右键单击）
* 单项目文件（在项目文件夹中右键单击、或项目右键单击）
* 多项目文件（右键单击项目）
* 项目（单击解决方案）

## 三、插件列表
1. 常量类生成器
2. 筛选生成器(Model、Param、Dal、Action、View)
    1. 连接库（支持筛选、放入选择区）
    2. 从选择区中的表、视图选择字段
    3. 字段区支持拖入模板区、参数区
    4. 根据上述配置生成相应代码（视图各项根据数据类型及名称及对应类生成）
3. MVC业务生成器（BLL：Cmd、Model、DAL、Control、View）  
    直接通过该生成器生成相应的代码供前端开发人员使用

