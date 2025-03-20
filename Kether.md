# Kether

_Kether is a scripting language built into the TabooLib framework, created by IzzelAliz. It can easily implement various functions (such as sending action bar or title information, changing player game mode, obtaining variables, etc.), and it also has a good extension API, which can make it easier for other developers to develop their own action statements._

_It has been proven that developing one's own action statements is not an easy task, but learning statements is indeed very simple._

[Kether Shell List](https://kether.tabooproject.org/list.html)

Let's get started!

## How to eval kether

ChoTenChat provides a convenient command for testers to easily execute Kether scripts.

* Execute by command's executor: `/chotenchat api eval <script>` (or `/chotenchatapi eval <script>`)
* Execute by a selected player: `/chotenchat api evalByPlayer <player> <script>` (or `/chotenchatapi evalByPlayer <player> <script>`)

## Simple

Let's start to learn some simple usage.

### Tell Message

Just run `tell <message>` script.It's quite simple, isn't it?

![4fe50f372ee876786739fc21b170de16](https://github.com/user-attachments/assets/a906e398-412a-4a10-85b0-58c2d29eb515)

But wait a minute...

What if there are spaces in the message to be sent? If use `tell abc def` directly,it's only tell abc...

![QQ_1742425521036](https://github.com/user-attachments/assets/b5e72496-db8f-4068-a06b-5f0726ba2446)

The reason for this is that he only parsed the `abc` string and treated `def` as another script.

How to solve that? easy. `tell "abc def ghi"` instead.

![QQ_1742425699075](https://github.com/user-attachments/assets/5da06674-81af-4733-a276-074e0e7ce756)

excellent! You should now understand how to send messages to players. Let's continue.

### Return, Papi & Color

The kether will use return values on the `ACTION`.

You can look it here:

![QQ_1742431048258](https://github.com/user-attachments/assets/8569dd64-a0b3-48e8-88d0-6ae30d715088)

Action can be a script. For example:

`color {action}` will return legacy formatted string.(Ex: `color "&a a test message"` returns `"§a a test message"`)

So I can use `tell color "&aTEXT"`, it equals `tell "§aTEXT"`

> [!CAUTION]
> The legacy color code (§) is not supported on adventure platform.Use it will throw Exception.

Another shell is `papi {action}`.You can use `papi "Player Name is %player_name%"` to parse placeholders in a string.

So you can use `tell papi "Player Name is %player_name%"`, `command papi "say %player_name% Loves ChoTen-Chan."`, etc...

### Minimessage

[What Is Minimessage?](https://docs.advntr.dev/minimessage/index.html)

If you are a legacy of an old version, you can use `tell color "&aTEST"` to use the color codes of the old version. But please remember that the Adventure platform we are using does not support it, so when you try to use `/chotenchat api eval tell color "&atest"`, an error will be thrown, which is normal. In practical situations, it may be usable, but we cannot guarantee it!

You can use minimessage tell by `minitell {action}`.

![QQ_1742430728098](https://github.com/user-attachments/assets/2590999a-ffce-4517-ad26-e9429f55b53a)

* Example Kether Shell: `minitell "<gradient:#88bbff:#cc66ff:#ff6666>Ame-Chan love P-Chan forever."`

```kotlin
// Minitell Source Code
@KetherParser(["minitell", "mtell"], shared = true)
fun actionMiniTell() = combinationParser {
    val mm = MiniMessage.miniMessage()
    it.group(text()).apply(it) { str ->
        now {
            val sender = script().sender?.castSafely<CommandSender>()
            (sender as Audience).sendMessage(mm.deserialize(str))
        }
    }
}
```

> [!TIP]
> It is a **shared** action provided by ChoTenChat. This means you can use it in other places including Kether script execution. But we do not recommend it because the ChoTenChat plugin may be removed by you or the version may not be supported, in which case Minitell will become invalid. **Please use `tell color` elsewhere.**

### Commands

Simple.

command {action} [as (console|player|op)]

Example:
* `command "say I love ChoTen-Chan!"` - Normal Command (as Player)
* `command papi "say My name is %player_name%,I love ChoTen-Chan!"` - Solve papi
* `command "say Love ChoTen-Chan from console!" as console` - Execute command as console

> [!WARNING]
> It is not recommended to execute commands as an OP. This may lead to illegal permission acquisition.# What is Kether?

_Kether is a scripting language built into the TabooLib framework, created by IzzelAliz. It can easily implement various functions (such as sending action bar or title information, changing player game mode, obtaining variables, etc.), and it also has a good extension API, which can make it easier for other developers to develop their own action statements._

_It has been proven that developing one's own action statements is not an easy task, but learning statements is indeed very simple._

[Kether Shell List](https://kether.tabooproject.org/list.html)

Let's get started!

## How to eval kether

ChoTenChat provides a convenient command for testers to easily execute Kether scripts.

* Execute by command's executor: `/chotenchat api eval <script>` (or `/chotenchatapi eval <script>`)
* Execute by a selected player: `/chotenchat api evalByPlayer <player> <script>` (or `/chotenchatapi evalByPlayer <player> <script>`)

## Simple

Let's start to learn some simple usage.

### Tell Message

Just run `tell <message>` script.It's quite simple, isn't it?

![4fe50f372ee876786739fc21b170de16](https://github.com/user-attachments/assets/a906e398-412a-4a10-85b0-58c2d29eb515)

But wait a minute...

What if there are spaces in the message to be sent? If use `tell abc def` directly,it's only tell abc...

![QQ_1742425521036](https://github.com/user-attachments/assets/b5e72496-db8f-4068-a06b-5f0726ba2446)

The reason for this is that he only parsed the `abc` string and treated `def` as another script.

How to solve that? easy. `tell "abc def ghi"` instead.

![QQ_1742425699075](https://github.com/user-attachments/assets/5da06674-81af-4733-a276-074e0e7ce756)

excellent! You should now understand how to send messages to players. Let's continue.

### Return, Papi & Color

The kether will use return values on the `ACTION`.

You can look it here:

![QQ_1742431048258](https://github.com/user-attachments/assets/8569dd64-a0b3-48e8-88d0-6ae30d715088)

Action can be a script. For example:

`color {action}` will return legacy formatted string.(Ex: `color "&a a test message"` returns `"§a a test message"`)

So I can use `tell color "&aTEXT"`, it equals `tell "§aTEXT"`

> [!CAUTION]
> The legacy color code (§) is not supported on adventure platform.Use it will throw Exception.

Another shell is `papi {action}`.You can use `papi "Player Name is %player_name%"` to parse placeholders in a string.

So you can use `tell papi "Player Name is %player_name%"`, `command papi "say %player_name% Loves ChoTen-Chan."`, etc...

### Minimessage

[What Is Minimessage?](https://docs.advntr.dev/minimessage/index.html)

If you are a legacy of an old version, you can use `tell color "&aTEST"` to use the color codes of the old version. But please remember that the Adventure platform we are using does not support it, so when you try to use `/chotenchat api eval tell color "&atest"`, an error will be thrown, which is normal. In practical situations, it may be usable, but we cannot guarantee it!

You can use minimessage tell by `minitell {action}`.

![QQ_1742430728098](https://github.com/user-attachments/assets/2590999a-ffce-4517-ad26-e9429f55b53a)

* Example Kether Shell: `minitell "<gradient:#88bbff:#cc66ff:#ff6666>Ame-Chan love P-Chan forever."`

```kotlin
// Minitell Source Code
@KetherParser(["minitell", "mtell"], shared = true)
fun actionMiniTell() = combinationParser {
    val mm = MiniMessage.miniMessage()
    it.group(text()).apply(it) { str ->
        now {
            val sender = script().sender?.castSafely<CommandSender>()
            (sender as Audience).sendMessage(mm.deserialize(str))
        }
    }
}
```

> [!TIP]
> It is a **shared** action provided by ChoTenChat. This means you can use it in other places including Kether script execution. But we do not recommend it because the ChoTenChat plugin may be removed by you or the version may not be supported, in which case Minitell will become invalid. **Please use `tell color` elsewhere.**

### Commands

Simple.

# What is Kether?

_Kether is a scripting language built into the TabooLib framework, created by IzzelAliz. It can easily implement various functions (such as sending action bar or title information, changing player game mode, obtaining variables, etc.), and it also has a good extension API, which can make it easier for other developers to develop their own action statements._

_It has been proven that developing one's own action statements is not an easy task, but learning statements is indeed very simple._

[Kether Shell List](https://kether.tabooproject.org/list.html)

Let's get started!

## How to eval kether

ChoTenChat provides a convenient command for testers to easily execute Kether scripts.

* Execute by command's executor: `/chotenchat api eval <script>` (or `/chotenchatapi eval <script>`)
* Execute by a selected player: `/chotenchat api evalByPlayer <player> <script>` (or `/chotenchatapi evalByPlayer <player> <script>`)

## Simple

Let's start to learn some simple usage.

### Tell Message

Just run `tell <message>` script.It's quite simple, isn't it?

![4fe50f372ee876786739fc21b170de16](https://github.com/user-attachments/assets/a906e398-412a-4a10-85b0-58c2d29eb515)

But wait a minute...

What if there are spaces in the message to be sent? If use `tell abc def` directly,it's only tell abc...

![QQ_1742425521036](https://github.com/user-attachments/assets/b5e72496-db8f-4068-a06b-5f0726ba2446)

The reason for this is that he only parsed the `abc` string and treated `def` as another script.

How to solve that? easy. `tell "abc def ghi"` instead.

![QQ_1742425699075](https://github.com/user-attachments/assets/5da06674-81af-4733-a276-074e0e7ce756)

excellent! You should now understand how to send messages to players. Let's continue.

### Return, Papi & Color

The kether will use return values on the `ACTION`.

You can look it here:

![QQ_1742431048258](https://github.com/user-attachments/assets/8569dd64-a0b3-48e8-88d0-6ae30d715088)

Action can be a script. For example:

`color {action}` will return legacy formatted string.(Ex: `color "&a a test message"` returns `"§a a test message"`)

So I can use `tell color "&aTEXT"`, it equals `tell "§aTEXT"`

> [!CAUTION]
> The legacy color code (§) is not supported on adventure platform.Use it will throw Exception.

Another shell is `papi {action}`.You can use `papi "Player Name is %player_name%"` to parse placeholders in a string.

So you can use `tell papi "Player Name is %player_name%"`, `command papi "say %player_name% Loves ChoTen-Chan."`, etc...

### Minimessage

[What Is Minimessage?](https://docs.advntr.dev/minimessage/index.html)

If you are a legacy of an old version, you can use `tell color "&aTEST"` to use the color codes of the old version. But please remember that the Adventure platform we are using does not support it, so when you try to use `/chotenchat api eval tell color "&atest"`, an error will be thrown, which is normal. In practical situations, it may be usable, but we cannot guarantee it!

You can use minimessage tell by `minitell {action}`.

![QQ_1742430728098](https://github.com/user-attachments/assets/2590999a-ffce-4517-ad26-e9429f55b53a)

* Example Kether Shell: `minitell "<gradient:#88bbff:#cc66ff:#ff6666>Ame-Chan love P-Chan forever."`

```kotlin
// Minitell Source Code
@KetherParser(["minitell", "mtell"], shared = true)
fun actionMiniTell() = combinationParser {
    val mm = MiniMessage.miniMessage()
    it.group(text()).apply(it) { str ->
        now {
            val sender = script().sender?.castSafely<CommandSender>()
            (sender as Audience).sendMessage(mm.deserialize(str))
        }
    }
}
```

> [!TIP]
> It is a **shared** action provided by ChoTenChat. This means you can use it in other places including Kether script execution. But we do not recommend it because the ChoTenChat plugin may be removed by you or the version may not be supported, in which case Minitell will become invalid. **Please use `tell color` elsewhere.**

### Commands

Simple.

command {action} [as (console|player|op)]

Example:
* `command "say I love ChoTen-Chan!"` - Normal Command (as Player)
* `command papi "say My name is %player_name%,I love ChoTen-Chan!"` - Solve papi
* `command "say Love ChoTen-Chan from console!" as console` - Execute command as console

> [!WARNING]# What is Kether?

_Kether is a scripting language built into the TabooLib framework, created by IzzelAliz. It can easily implement various functions (such as sending action bar or title information, changing player game mode, obtaining variables, etc.), and it also has a good extension API, which can make it easier for other developers to develop their own action statements._

_It has been proven that developing one's own action statements is not an easy task, but learning statements is indeed very simple._

[Kether Shell List](https://kether.tabooproject.org/list.html)

Let's get started!

## How to eval kether

ChoTenChat provides a convenient command for testers to easily execute Kether scripts.

* Execute by command's executor: `/chotenchat api eval <script>` (or `/chotenchatapi eval <script>`)
* Execute by a selected player: `/chotenchat api evalByPlayer <player> <script>` (or `/chotenchatapi evalByPlayer <player> <script>`)

## Simple

Let's start to learn some simple usage.

### Tell Message

Just run `tell <message>` script.It's quite simple, isn't it?

![4fe50f372ee876786739fc21b170de16](https://github.com/user-attachments/assets/a906e398-412a-4a10-85b0-58c2d29eb515)

But wait a minute...

What if there are spaces in the message to be sent? If use `tell abc def` directly,it's only tell abc...

![QQ_1742425521036](https://github.com/user-attachments/assets/b5e72496-db8f-4068-a06b-5f0726ba2446)

The reason for this is that he only parsed the `abc` string and treated `def` as another script.

How to solve that? easy. `tell "abc def ghi"` instead.

![QQ_1742425699075](https://github.com/user-attachments/assets/5da06674-81af-4733-a276-074e0e7ce756)

excellent! You should now understand how to send messages to players. Let's continue.

### Return, Papi & Color

The kether will use return values on the `ACTION`.

You can look it here:

![QQ_1742431048258](https://github.com/user-attachments/assets/8569dd64-a0b3-48e8-88d0-6ae30d715088)

Action can be a script. For example:

`color {action}` will return legacy formatted string.(Ex: `color "&a a test message"` returns `"§a a test message"`)

So I can use `tell color "&aTEXT"`, it equals `tell "§aTEXT"`

> [!CAUTION]
> The legacy color code (§) is not supported on adventure platform.Use it will throw Exception.

Another shell is `papi {action}`.You can use `papi "Player Name is %player_name%"` to parse placeholders in a string.

So you can use `tell papi "Player Name is %player_name%"`, `command papi "say %player_name% Loves ChoTen-Chan."`, etc...

### Minimessage

[What Is Minimessage?](https://docs.advntr.dev/minimessage/index.html)

If you are a legacy of an old version, you can use `tell color "&aTEST"` to use the color codes of the old version. But please remember that the Adventure platform we are using does not support it, so when you try to use `/chotenchat api eval tell color "&atest"`, an error will be thrown, which is normal. In practical situations, it may be usable, but we cannot guarantee it!

You can use minimessage tell by `minitell {action}`.

![QQ_1742430728098](https://github.com/user-attachments/assets/2590999a-ffce-4517-ad26-e9429f55b53a)

* Example Kether Shell: `minitell "<gradient:#88bbff:#cc66ff:#ff6666>Ame-Chan love P-Chan forever."`

```kotlin
// Minitell Source Code
@KetherParser(["minitell", "mtell"], shared = true)
fun actionMiniTell() = combinationParser {
    val mm = MiniMessage.miniMessage()
    it.group(text()).apply(it) { str ->
        now {
            val sender = script().sender?.castSafely<CommandSender>()
            (sender as Audience).sendMessage(mm.deserialize(str))
        }
    }
}
```

> [!TIP]
> It is a **shared** action provided by ChoTenChat. This means you can use it in other places including Kether script execution. But we do not recommend it because the ChoTenChat plugin may be removed by you or the version may not be supported, in which case Minitell will become invalid. **Please use `tell color` elsewhere.**

### Commands

Simple.

# What is Kether?

_Kether is a scripting language built into the TabooLib framework, created by IzzelAliz. It can easily implement various functions (such as sending action bar or title information, changing player game mode, obtaining variables, etc.), and it also has a good extension API, which can make it easier for other developers to develop their own action statements._

_It has been proven that developing one's own action statements is not an easy task, but learning statements is indeed very simple._

[Kether Shell List](https://kether.tabooproject.org/list.html)

Let's get started!

## How to eval kether

ChoTenChat provides a convenient command for testers to easily execute Kether scripts.

* Execute by command's executor: `/chotenchat api eval <script>` (or `/chotenchatapi eval <script>`)
* Execute by a selected player: `/chotenchat api evalByPlayer <player> <script>` (or `/chotenchatapi evalByPlayer <player> <script>`)

## Simple

Let's start to learn some simple usage.

### Tell Message

Just run `tell <message>` script.It's quite simple, isn't it?

![4fe50f372ee876786739fc21b170de16](https://github.com/user-attachments/assets/a906e398-412a-4a10-85b0-58c2d29eb515)

But wait a minute...

What if there are spaces in the message to be sent? If use `tell abc def` directly,it's only tell abc...

![QQ_1742425521036](https://github.com/user-attachments/assets/b5e72496-db8f-4068-a06b-5f0726ba2446)

The reason for this is that he only parsed the `abc` string and treated `def` as another script.

How to solve that? easy. `tell "abc def ghi"` instead.

![QQ_1742425699075](https://github.com/user-attachments/assets/5da06674-81af-4733-a276-074e0e7ce756)

excellent! You should now understand how to send messages to players. Let's continue.

### Return, Papi & Color

The kether will use return values on the `ACTION`.

You can look it here:

![QQ_1742431048258](https://github.com/user-attachments/assets/8569dd64-a0b3-48e8-88d0-6ae30d715088)

Action can be a script. For example:

`color {action}` will return legacy formatted string.(Ex: `color "&a a test message"` returns `"§a a test message"`)

So I can use `tell color "&aTEXT"`, it equals `tell "§aTEXT"`

> [!CAUTION]
> The legacy color code (§) is not supported on adventure platform.Use it will throw Exception.

Another shell is `papi {action}`.You can use `papi "Player Name is %player_name%"` to parse placeholders in a string.

So you can use `tell papi "Player Name is %player_name%"`, `command papi "say %player_name% Loves ChoTen-Chan."`, etc...

### Minimessage

[What Is Minimessage?](https://docs.advntr.dev/minimessage/index.html)

If you are a legacy of an old version, you can use `tell color "&aTEST"` to use the color codes of the old version. But please remember that the Adventure platform we are using does not support it, so when you try to use `/chotenchat api eval tell color "&atest"`, an error will be thrown, which is normal. In practical situations, it may be usable, but we cannot guarantee it!

You can use minimessage tell by `minitell {action}`.

![QQ_1742430728098](https://github.com/user-attachments/assets/2590999a-ffce-4517-ad26-e9429f55b53a)

* Example Kether Shell: `minitell "<gradient:#88bbff:#cc66ff:#ff6666>Ame-Chan love P-Chan forever."`

```kotlin
// Minitell Source Code
@KetherParser(["minitell", "mtell"], shared = true)
fun actionMiniTell() = combinationParser {
    val mm = MiniMessage.miniMessage()
    it.group(text()).apply(it) { str ->
        now {
            val sender = script().sender?.castSafely<CommandSender>()
            (sender as Audience).sendMessage(mm.deserialize(str))
        }
    }
}
```

> [!TIP]
> It is a **shared** action provided by ChoTenChat. This means you can use it in other places including Kether script execution. But we do not recommend it because the ChoTenChat plugin may be removed by you or the version may not be supported, in which case Minitell will become invalid. **Please use `tell color` elsewhere.**

### Commands

Simple.

command {action} [as (console|player|op)]

Example:
* `command "say I love ChoTen-Chan!"` - Normal Command (as Player)
* `command papi "say My name is %player_name%,I love ChoTen-Chan!"` - Solve papi
* `command "say Love ChoTen-Chan from console!" as console` - Execute command as console

> [!WARNING]
> It is not recommended to execute commands as an OP. This may lead to illegal permission acquisition.
> Whether in Kether or any other plugin.

## Beginner

### Inline

Do you remember the `return` part? ok,let's use it.

You can use inline action to resolve kether in the script.

Do you remeber `tell papi "%player_name%?"` it may also be `tell inline "{{ sender }}"`.

But how should this be used? Just a "sender"? Look below.

### Vars

Example:
* set test yes
* set test to yes

That's simple,yet?

You can use this to show vars with the **inline**:

`set amebirth to 20000505 set chotenbirth to 20000707 minitell inline "<dark_purple>AmeBirth: <yellow>{{ &amebirth }} <aqua>ChoTenBirth: <yellow>{{ &chotenbirth }}"`

![QQ_1742456130741](https://github.com/user-attachments/assets/9d46a009-e973-4127-a3d3-1a6c63b358fa)

Great. Now you should learned.

### Math

What should we do if we want to perform mathematical operations in Kether?

Let's use math script.

* math add [ 1 2 3 ]
* math mul [ 1 2 3 ]

looks complex. but we just need to know:

* `math + [ 1000 5000 ]` = return ( 1000 + 5000 )
* `math - [ 10000 5000 ]` = return ( 10000 - 5000 )
* `math * [ 1 2 3 ]` = return ( 1 * 2 * 3 )
* `math / [ 5000 50 50 ]` = return ( 5000 / 50 / 50 )

So For Example ChoTenChan had 900000 followers yesterday and gained 100000 followers today. Currently, she has XXX Follers we can use:

* minitell inline "<yellow>Now ChoTenChan has <aqua>{{ math + [ 900000 100000 ] }}</aqua> followers."

![QQ_1742456572461](https://github.com/user-attachments/assets/f8f658c9-2b0a-4792-818c-3e3adb0de073)

variable version: `set yesterday to 900000 set today to 100000 minitell inline "<gray>ChoTenChan had {{ &yesterday }} followers yesterday and gained {{ &today }} followers today.Currently, she has <aqua>{{ math + [ &yesterday &today ] }}</aqua> followers"`

![QQ_1742456764621](https://github.com/user-attachments/assets/9bd01f0d-2848-4fdc-9d83-76f4af6d3bdd)

### If & check

TODO