# 天气查询

## 描述

查询指定城市的实时天气信息，包括温度、湿度、风力、天气状况等。

## 基本信息

- **技能 IRI**: `skill://demo/weather-query`
- **版本**: `1.0.0`
- **分类**: `信息` / `information`
- **安全级别**: `public`

## 输入

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| city | string | 是 | - | 城市名称，如"北京"、"上海" |
| unit | string | 否 | "celsius" | 温度单位，celsius(摄氏) 或 fahrenheit(华氏) |
| lang | string | 否 | "zh" | 返回语言，zh(中文) 或 en(英文) |

## 输出

| 字段 | 类型 | 说明 |
|------|------|------|
| city | string | 城市名称 |
| temperature | number | 当前温度 |
| humidity | integer | 湿度百分比 |
| wind_speed | number | 风速 |
| condition | string | 天气状况描述 |
| updated_at | string | 数据更新时间 |

## 权限

- **可用角色**: DA, USER
- **允许外网**: 是
- **允许 OSS**: 否
- **允许 MCP**: 否
