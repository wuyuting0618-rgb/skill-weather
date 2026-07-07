# 天气查询技能

一个演示性质的 Wild Agent OS 技能，用于查询城市天气信息。

## 目录结构

```
skill-weather/
├── skill.yaml        # 技能定义文件（平台自动解析，必填）
├── README.md         # 项目说明
└── SKILL.md          # 补充文档（非平台必填）
```

> **注意**：Git 导入模式由后端自动解析 `skill.yaml`，`SKILL.md` 仅作为补充说明。

## 技能信息

- **名称**: 天气查询
- **IRI**: `skill://demo/weather-query`
- **版本**: 1.0.0
- **分类**: 信息
- **安全级别**: public

## 在 Wild Agent OS 中导入

1. 将此仓库推送到 GitHub
2. 登录 Wild Agent OS，进入「技能中心」
3. 点击「新建/导入技能包」
4. 填写 Git 仓库地址和分支
5. 点击导入

## 版本历史

- v1.0.0 - 初始版本，支持城市天气查询
