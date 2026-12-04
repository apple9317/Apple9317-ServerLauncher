# Apple9317-ServerLauncher

一个基于控制台的 Minecraft 多服务器启动与管理工具，专为 MCSM 面板环境设计，可同时管理多个 Minecraft 服务端实例。同时也可在其他运行环境（如VPS）使用

## 项目来源与致谢

本项目基于 [BHMultiServerLauncher](https://github.com/BlackHoleEra-Team/BHMultiServerLauncher) 修改而来，遵循 GPL-3.0 许可证。

- 原作者：[BlackHoleEra-Team](https://github.com/BlackHoleEra-Team/BHMultiServerLauncher)
- 修改作者：apple9317

修改内容：新增 `stop`/`stop <服务器> force`/`reload`/`update` 命令，改进进程管理与配置读取，并调整构建与发布流程。

## 功能特点

- 🚀 **多服务器管理**：同时启动和管理多个 Minecraft 服务端
- 📝 **集中式日志**：所有服务器日志统一存储和管理
- ⌨️ **交互式控制台**：提供简洁易用的命令控制界面
- 🔧 **灵活配置**：支持自定义启动参数和工作目录
- ⚡ **自动启动**：支持配置服务器自动启动

## 快速开始

### 安装要求

- Java 运行环境

### 启动方式

```bash
java -jar Apple9317-ServerLauncher.jar servers-config.json
```

## 配置文件说明

创建 `servers-config.json` 文件来配置您的服务器：

```json
{
  "logDirectory": "server-logs",
  "servers": [
    {
      "name": "服务器名称",
      "workingDirectory": "服务器工作目录",
      "startCommand": "启动命令",
      "autorun": true
    }
  ]
}
```

### 配置字段说明

- `logDirectory`: 服务器日志存储目录
- `servers`: 服务器配置数组
  - `name`: 服务器标识名称
  - `workingDirectory`: 服务器文件所在目录
  - `startCommand`: 启动服务器的命令
  - `autorun`: 是否随启动器自动启动

### 配置示例

```json
{
  "logDirectory": "server-logs",
  "servers": [
    {
      "name": "Velocity",
      "workingDirectory": "Velocity",
      "startCommand": "java -Xmx200M -jar Velocity.jar nogui",
      "autorun": true
    },
    {
      "name": "Main-World",
      "workingDirectory": "./",
      "startCommand": "java -Xmx4G -jar leaves.jar nogui",
      "autorun": true
    },
    {
      "name": "Main-World2",
      "workingDirectory": "Main-World2",
      "startCommand": "java -Xmx1750M -jar purpur-1.20.4-2176.jar nogui",
      "autorun": true
    }
  ]
}
```

## 命令列表

| 命令 | 参数 | 描述 |
|------|------|------|
| `list` | 无 | 列出所有已配置的服务器 |
| `start` | `<服务器名称>` | 启动指定的服务器 |
| `stop` | `<服务器名称>` | 依次发送 `stop`/`end`/`exit`，让服务器正常关闭 |
| `stop` | `<服务器名称> force` | 强制结束服务器进程（需二次确认） |
| `send` | `<服务器名称> <命令>` | 向指定服务器发送控制台命令 |
| `broadcast` | `<命令>` | 向所有服务器发送同一命令 |
| `status` | `<服务器名称>` | 查看指定服务器的状态信息 |
| `reload` | 无 | 重新加载配置文件（不影响正在运行的服务器） |
| `update` | `<服务器名称>` / `all` / 无 | 关闭并重新启动服务器以应用更新；`update`/`update all` 只处理 `autorun: true` 的服务器，不填参数会先要求二次确认 |
| `quit`/`exit` | 无 | 安全退出启动器程序(请确保全部服务端均已停止) |

## 使用示例

1. **列出所有服务器**:
```
   list
```

2. **启动特定服务器**:
```
   start Velocity
```

3. **向服务器发送命令**:
```
   send Main-World say Hello everyone!
```

4. **广播命令到所有服务器**:
```
   broadcast say Server maintenance in 10 minutes!
```

5. **检查服务器状态**:
```
   status Main-World2
```

6. **正常关闭服务器**:
```
   stop Main-World2
```

7. **强制关闭无响应的服务器**(需要再次输入同一命令确认):
```
   stop Main-World2 force
```

8. **重新加载配置文件**(不会影响正在运行的服务器):
```
   reload
```

9. **更新（重启）服务器**(关闭后重新启动，用于应用服务端更新):
```
   update Main-World2
```
```
   update all
```
（只输入 `update` 等同于 `update all`，但会先给出警告并要求二次确认：30 秒内再次输入 `update` 才会重启全部服务器，避免误触；`update all` 为显式指定，直接执行。两者都只处理 `autorun: true` 的服务器，`autorun: false` 的服务器既不停止也不启动；如需更新这类服务器，请显式指定 `update <服务器名称>`）

## 构建

需要 JDK 21+ 与 Maven。`pom.xml` 中已把 `maven-assembly-plugin` 绑定到 `package` 阶段，因此每次构建都会自动额外生成带依赖的 jar：

```bash
mvn package
```

产物：

- `target/Apple9317-ServerLauncher-1.2.4.jar` —— 普通 jar，运行时需要额外提供 `org.json`
- `target/Apple9317-ServerLauncher-1.2.4-jar-with-dependencies.jar` —— 内含 `org.json`，可直接运行：

```bash
java -jar target/Apple9317-ServerLauncher-1.2.4-jar-with-dependencies.jar servers-config.json
```

没有安装 Maven 时，可在 Git Bash 等 bash 环境中执行 `./build.sh`，脚本会退化为 `javac` + `jar` 的离线打包，产物路径与 Maven 构建一致。

仓库还带有 GitHub Actions 工作流（`.github/workflows/build.yml`）：每次 push 都会自动构建并上传 `jar-with-dependencies` 产物，推送 `v*` 标签时会自动创建 Release 并附加该 jar。

## 注意事项

- 确保所有配置的工作目录存在且包含正确的服务器文件
- 启动命令应使用相对于工作目录的路径
- 退出程序前请确保全部服务器已被关闭！
- 日志文件会自动保存在指定的日志目录中
- `stop <服务器名称>` 会依次发送 `stop`、`end`、`exit`，分别等待 15/10/10 秒；若服务器仍未退出，会提示改用 `force`
- `stop <服务器名称> force` 会直接结束进程及其子进程，未保存的数据可能丢失；需要在 30 秒内再次输入同一命令完成二次确认
- `reload` 会重新读取启动时指定的配置文件；解析失败时保留原配置，已从配置中移除但仍运行的服务器需要手动使用 `stop` 关闭
- `update [服务器|all]` 会先按 `stop` 的方式正常关闭目标服务器（超时则自动强制结束进程树），确认旧进程退出后重新启动；同一时间只允许执行一个 update 任务
- 只输入 `update`（重启全部服务器）会先要求二次确认：30 秒内再次输入 `update` 才执行，超时需重新确认；`update all` 直接执行
- `update`/`update all` 只处理 `autorun: true` 的服务器：`autorun: false` 的服务器既不停止也不启动，如需更新请显式执行 `update <服务器名称>`
- 正在执行 update 的服务器状态显示为「更新中」，此时手动 `start` 该服务器会被拒绝，避免重复拉起进程

## 常见问题

### `send` 命令没反应 / 正常 `stop` 无法让服务器退出

如果 `startCommand` 指向的是包装脚本（例如面板的启动脚本），并且脚本里用 `&` 把 Java 进程放到后台运行，那么 `send` 写入的命令就传不到服务器进程：

- POSIX shell 规定，后台命令（异步列表）在没有显式重定向时，标准输入会被指向 `/dev/null`
- 启动器写入 stdin 的命令因此被丢弃，服务器看不到 `stop`/自定义命令，表现为“发送成功但没有反应”

修复方式是在脚本里显式把 stdin 转交给 Java 进程（保留后台运行与崩溃重试逻辑）：

```sh
exec 3<&0                       # 保存调用者的 stdin
"$JAVA" "$@" <&3 &              # 后台启动时显式使用它
```

或者直接让 Java 前台运行（`exec "$JAVA" "$@"`），此时 stdin 天然可用。修改脚本后需要重启服务器（重新执行一次启动命令）才会生效。

---

如有问题或建议，请提交 Issue。
