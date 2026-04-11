# 常见问题

## 安装部署问题

### 粒子无法显示

排查步骤：
1. 检查资源包是否正确导入并启用
2. 检查游戏版本是否匹配（1.21.0+）
3. 目前存在部分方块无法显示，请反馈给我们！

### 插件加载失败

排查步骤：
1. 检查 LeviLamina 是否正确安装并加载
2. 检查 manifest.json 格式是否正确
3. 查看详细错误日志

### 原理图加载后不显示

排查步骤：
1. 检查是否成功放置投影
2. 检查资源包是否已启用
3. 检查是否在可视范围内

## 功能使用问题

### 轻松放置无反应

排查步骤：
1. 确认轻松放置模式已开启
2. 检查是否正确放置了方块
3. 查看服务器日志

### 木剑操作无反应

确保：
- 手持木剑（minecraft:wooden_sword）
- 未在冷却中（0.2秒冷却）

### 投影加载失败

检查原理图文件：
- 文件格式是否为 .litematic
- 文件是否完整未损坏
- 放入目录是否为 `plugins/LitematicaBE/schematics/`

## 性能问题

### 加载大型投影时卡顿

解决方案：

等待更新

## 配置问题

### 配置文件位置

- 主配置：`plugins/LitematicaBE/config.json`
- 玩家数据：`plugins/LitematicaBE/data/player_data.json`
- 投影数据：`plugins/LitematicaBE/data/projections.json`

### 重置配置

使用命令：`/litematica:config reset`
