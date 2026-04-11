# 快速开始


## 系统要求

- Minecraft Bedrock Server 1.21.x
- LeviLamina 1.9.x
- legacy-script-engine-nodejs

## 安装步骤

### 1. 下载插件

从 Releases 下载最新版本的 LitematicaBE

### 2. 安装目录结构

将插件文件解压到服务器的 `plugins/` 目录：

```
bedrock-server-1.21.x/
├── bedrock_server_mod.exe
├── plugins/
│   ├── LeviLamina/
│   ├── legacy-script-engine-nodejs/
│   └── LitematicaBE/
```

### 3. 安装资源包

将 `LitematicaBE.mcpack` 导入到游戏客户端，并在全局资源中启用该资源包。

### 4. 启动服务器

启动服务器后，插件会自动加载并创建必要的配置文件。

## 基本使用

### 加载原理图

1. 将 `.litematic` 文件放入 `plugins/LitematicaBE/schematics/` 目录
2. 在游戏中打开主菜单
3. 选择"加载投影"浏览并加载原理图

### 常用命令

| 命令 | 功能 |
|------|------|
| `/litematica` | 打开主菜单 |
| `/lit` | `/litematica` 的简写 |
| `/litematica load <文件>` | 加载指定原理图 |
| `/litematica place` | 放置投影 |
| `/litematica toggle` | 切换投影显示/隐藏 |
| `/litematica easyplace` | 切换轻松放置模式 |

### 木剑操作

在逐层渲染模式下，使用木剑右键可以切换层级：
- **抬头（俯视）**：向下切换（层数-1）
- **低头（仰视）**：向上切换（层数+1）

## 下一步

- 查看 [命令参考](Commands) 获取完整命令列表
- 阅读 [核心模块](Core-Modules) 了解详细配置
- 阅读 [常见问题](FAQ) 解决使用问题
