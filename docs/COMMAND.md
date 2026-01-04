# YLib Command System

YLib 提供了一套基于**注解驱动**的命令管理系统，极大地简化了子命令的注册、权限管理、参数自动补全以及帮助菜单生成。

## 核心概念

*   **CommandManager**: 负责注册主命令。
*   **SubCommand**: 业务逻辑接口，每个子命令类必须实现此接口。
*   **@CommandOptions**: 核心注解，配置子命令的名称、权限、别名等。
*   **@CommandComplete**: 配置参数自动补全。

---

## 快速上手

### 1. 编写子命令

创建一个类实现 `SubCommand` 接口。
**注意**：`@CommandOptions` 注解必须标记在 `execute` 方法上。

```java
import cn.yvmou.ylib.api.command.SubCommand;
import cn.yvmou.ylib.api.command.CommandOptions;
import org.bukkit.command.CommandSender;

public class ReloadCommand implements SubCommand {

    @Override
    @CommandOptions(
        name = "reload",               // 子命令名称: /main reload
        permission = "myplugin.reload",// 权限节点
        usage = "/myplugin reload",    // 用法说明
        description = "重载插件配置",    // 描述
        alias = {"rl", "restart"}      // 别名: /main rl
    )
    public boolean execute(CommandSender sender, String[] args) {
        // 执行逻辑
        sender.sendMessage("配置已重载！");
        return true;
    }
}
```

### 2. 注册命令

在插件启动时，使用 `CommandManager` 注册主命令和所有子命令。

```java
public void onEnable() {
    CommandManager cmdManager = YLib.getInstance().getCommandManager();

    // 注册主命令 "myplugin"，并挂载子命令
    cmdManager.registerCommands("myplugin",
        new ReloadCommand(),
        new HelpCommand(),
        new GiveCommand()
    );
}
```

---

## 自动补全 (Tab Completion)

使用 `@CommandComplete` 注解可以轻松实现参数补全。

### 静态补全

```java
import cn.yvmou.ylib.api.command.CommandComplete;
import cn.yvmou.ylib.api.command.CommandComplete.Tab;

// ... 在 execute 方法上添加
@CommandComplete({
    @Tab(index = 0, value = {"all", "self", "others"}), // 第一个参数补全
    @Tab(index = 1, value = {"10", "20", "50"})         // 第二个参数补全
})
public boolean execute(CommandSender sender, String[] args) { ... }
```

### 动态补全 (PresetType)

支持使用预设类型进行动态补全，如在线玩家名。

```java
import cn.yvmou.ylib.api.command.PresetType;

@CommandComplete({
    @Tab(index = 0, type = PresetType.PLAYER) // 自动补全所有在线玩家名
})
public boolean execute(...) { ... }
```

---

## 配置文件集成 (commands.yml)

`CommandManager` 会自动在插件目录下生成 `commands.yml`。
管理员可以在该文件中**覆盖**代码中的注解配置：

*   修改命令权限
*   修改命令别名
*   修改命令描述
*   禁用特定子命令 (`register: false`)

这使得服务器管理员无需修改代码即可定制命令行为。
