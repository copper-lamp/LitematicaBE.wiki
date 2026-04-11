# 命令参考

## 主命令

| 命令 | 功能 | 权限 |
|------|------|------|
| `/litematica` 或 `/lit` | 打开主菜单(GUI) | 所有人 |
| `/litematica menu` | 打开 GUI 菜单 | 所有人 |
| `/litematica load <文件名>` | 加载原理图 | 所有人 |
| `/litematica place [文件名]` | 在当前位置放置投影 | 所有人 |
| `/litematica placeat <x> <y> <z>` | 在指定坐标放置投影 | 所有人 |
| `/litematica rotate` | 切换到旋转模式 | 所有人 |
| `/litematica build` | 切换到建造模式 | 所有人 |
| `/litematica easyplace` | 切换轻松放置模式 | 所有人 |
| `/litematica clear` | 清除当前投影显示 | 所有人 |
| `/litematica list` | 列出所有投影 | 所有人 |
| `/litematica info` | 显示当前投影信息 | 所有人 |
| `/litematica remove <ID>` | 删除投影 | 创建者/OP |

## 操作模式

### 放置模式

加载原理图后，使用放置模式将投影放置到世界中。

### 旋转模式

- 切换到旋转模式后
- 点击投影可将其旋转 90°

### 建造模式

- 切换到建造模式后
- 抬头点击 = 上一层
- 低头点击 = 下一层
- 平视点击 = 切换全部/单层显示

## 木剑操作

| 操作 | 功能 |
|------|------|
| 手持木剑 + 点击 | 执行当前模式操作 |
| 手持木剑 + 蹲下 + 点击 | 打开主菜单 |

## 轻松放置模式

- 开启后，在投影范围内放置方块时：
  - 自动从背包中选择正确的方块类型
  - 自动从潜影盒中提取方块
  - 阻止在错误位置放置方块
- 使用 `/litematica easyplace` 或 GUI 菜单开启/关闭

## 配置命令

| 命令 | 功能 |
|------|------|
| `/litematica:config reload` | 重新加载配置文件 |
| `/litematica:config reset` | 重置为默认配置 |
| `/litematica:config get <key>` | 获取指定配置值 |

## 日志清理命令

| 命令 | 功能 |
|------|------|
| `/litematica:logclean status` | 查看日志清理状态 |
| `/litematica:logclean clean` | 手动触发日志清理 |
| `/litematica:logclean config` | 查看日志清理配置 |
