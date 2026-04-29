# CASS 自动绘图插件

南方 CASS 自动绘图插件，基于 AutoCAD .NET API 开发，支持 CASS 9.1/11.0 版本。

## 功能

- 自动绘图：等高线、地形点、居民地等
- 面域提取：自动提取闭合多段线面积并排序
- 批量处理：批量处理图形数据
- 数据导出：导出到 Excel 表格

## 安装使用

1. 下载 `CassAutoPlugin.dll`
2. 将 DLL 复制到 CASS 安装目录下的任意位置
3. 打开 CASS/AutoCAD，在命令行输入 `NETLOAD`，选择该 DLL 文件
4. 输入命令 `CASSPLUGIN` 启动插件

## 命令列表

| 命令 | 功能 |
|------|------|
| CASSPLUGIN | 打开插件主界面 |
| EXTRACTAREAS | 提取面域面积 |
| BATCHDRAW | 批量绘图 |
| EXPORTEXCEL | 导出数据到 Excel |

## 环境要求

- AutoCAD 2014-2024 或 CASS 9.1/11.0
- .NET Framework 4.8
- Windows 7/10/11 x64
