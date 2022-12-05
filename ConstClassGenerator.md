# 常量类代码生成器
> 旨在生成形如下方的代码

> 代码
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