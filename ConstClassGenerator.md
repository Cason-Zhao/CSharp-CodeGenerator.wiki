# 代码生成器之[常量类]
> 旨在生成形如[目标代码]中的代码

## 1、功能介绍：
输入形如下方的字符串，自动解析生成常量类。 
* A：`1:显示学生信息;2:显示教师信息;3:显示所有类型信息`
* B：`A:显示学生信息;B:显示教师信息;Z:显示所有类型信息`
* C：`A:1|显示学生信息;B:2|显示教师信息;Z:3|显示所有类型信息`

## 2、设计思路
* 使用正则表达式解析数据
* 输入字符串常用形式有三类。一般都是键值对的形式，使用，；等符号进行分割，键作为属性名称与属性值，而值通常作为属性说明。
    * A：`1:显示学生信息;2:显示教师信息;3:显示所有类型信息`
    * B：`A:显示学生信息;B:显示教师信息;Z:显示所有类型信息`
    * C：`A:1|显示学生信息;B:2|显示教师信息;Z:3|显示所有类型信息`
* 根据解析结果设置默认的常量属性类型
    * 如输入字符串为A类型，键全为整型数字，则常量属性类型默认为int
    * 如输入字符串为C类型，键全为字符串，则常量属性类型默认为int
* 根据解析结果决定是否属性名应添加前缀（纯数字或数字开头不可作为变量名）
    * 如输入字符串为A类型，键全为整型数字，则常量属性名称应添加前缀。默认为C
    * 如输入字符串为C类型，键全为字符串，则无需添加前缀。
* 正则表达式匹配的结果与常量元数据（属性名称，属性值，属性说明）的对应支持更改。
    * 正则表达式中有子表达式，子表达式会对应匹配结果的组👉可根据组的顺序配置更改对应关系；甚至可以在子表达式前添加字符串；
        * `(\S+?):(\S+?)|(\S+?)` `A:1|"学生", B:2|"老师";`
        * `$1对应A、B` `$2对应1、2` `$3对应“学生”、“老师”` 
        * 他们三个分别对应了属性名、属性值、属性说明
        * 现设置：`属性名：$1$2` `属性值：$2` `属性说明：显示$3信息`。那么生成的常量类的常量属性为：  
           ```csharp
           /// <summary>  
           /// 显示学生信息  
           /// <summary>  
           public const string A1= "1"; 
           /// <summary>  
           /// 显示老师信息  
           /// <summary>  
           public const string A2= "2"; 
           ```
* 支持用户自己输入正则表达式进行匹配生成。
* 支持用户输入正则表达式 加入常用正则库（应用所在一个文件夹中）。
* 支持设置类名、类说明、属性前缀
## 3、目标代码
> 常量类代码
```csharp 【代码】
/// <summary>
/// 显示人员信息级别控制
/// </summary>
public class XXXTypeConst
{
    /// <summary>
    /// 显示学生信息
    /// </summary>
    public const int T1 = 1;

    /// <summary>
    /// 显示老师信息
    /// </summary>
    public const int T2 = 2;

    /// <summary>
    /// 显示所有类型信息
    /// </summary>
    public const int T3 = 3;

    private static readonly Dictionary<int, string> _Names = new Dictionary<int, string>
    {
        {T1, "显示学生信息"},
        {T2, "显示老师信息"},
        {T3, "显示全部信息"},
    };
    
    /// <summary>
    /// 获取键值常量
    /// </summary>
    public static int[] GetAllKes()
    {
        return _Names.Keys.ToArray();
    }

    /// <summary>
    /// 获取名称
    /// </summary>
    public static string GetName(string key)
    {
        return !_Names.ContainsKey(key) ? string.Empty : _Names[key];
    }

    /// <summary>
    /// 获取常量 键、名称 列表
    /// </summary>
    public static List<KeyValuePair<int, string>> GetAllList(string key)
    {
        return _Names.ToList();
    }
}
```