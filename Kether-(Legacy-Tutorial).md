> [!CAUTION]
> This tutorial is remaking,please look new Kether page.

# What is Kether?

![1b5ea41d77335a34891391c2ed04bbe0](https://github.com/user-attachments/assets/da12e1d4-5d3f-4959-9a46-5ef76680b397)

_Kether is a scripting language built into the TabooLib framework, created by IzzelAliz. It can easily implement various functions (such as sending action bar or title information, changing player game mode, obtaining variables, etc.), and it also has a good extension API, which can make it easier for other developers to develop their own action statements._

_It has been proven that developing one's own action statements is not an easy task, but learning statements is indeed very simple._

> [!TIP]
> [Kether Shell List](https://kether.tabooproject.org/list.html)
>
> [Kether PlayGround](https://kether.tabooproject.org/list.html) (Unusable now)
>
> [Chinese Tutorial](https://nitwikit2.8aka.org/Java/process/maintenance/lang/kether/kether)

Let's get started!

## How to eval kether

ChoTenChat provides a convenient command for testers to easily execute Kether scripts.

* Execute by command's executor: `/chotenchat api eval <script>` (or `/chatapi eval <script>`)
* Execute by a selected player: `/chotenchat api evalByPlayer <player> <script>` (or `/chatapi evalByPlayer <player> <script>`)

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

> [!WARNING]
> Please make sure you installed this Papi Expansion.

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
* `set test yes`
* `set test to yes`
* `&test` (get var "test"'s value)

That's simple,yet?

> [!IMPORTANT]
> The variable will be **destroyed immediately when the Kether environment is shut down**. You can understand that after the statement is executed, the variable will not be stored.

You can use this to show vars with the **inline**:

`set amebirth to 20000505 set chotenbirth to 20000707 minitell inline "<dark_purple>AmeBirth: <yellow>{{ &amebirth }} <aqua>ChoTenBirth: <yellow>{{ &chotenbirth }}"`

![QQ_1742456130741](https://github.com/user-attachments/assets/9d46a009-e973-4127-a3d3-1a6c63b358fa)

Great. Now you should learned.

### Math

What should we do if we want to perform mathematical operations in Kether?

Let's use math script.

* `math add [ 1 2 3 ]`
* `math mul [ 1 2 3 ]`

looks complex. but we just need to know:

* `math + [ 1000 5000 ]` = return ( 1000 + 5000 )
* `math - [ 10000 5000 ]` = return ( 10000 - 5000 )
* `math * [ 1 2 3 ]` = return ( 1 * 2 * 3 )
* `math / [ 5000 50 50 ]` = return ( 5000 / 50 / 50 )

So For Example ChoTenChan had 900000 followers yesterday and gained 100000 followers today. Currently, she has XXX Follers we can use:

* `minitell inline "<yellow>Now ChoTenChan has <aqua>{{ math + [ 900000 100000 ] }}</aqua> followers."`

![QQ_1742456572461](https://github.com/user-attachments/assets/f8f658c9-2b0a-4792-818c-3e3adb0de073)

variable version: `set yesterday to 900000 set today to 100000 minitell inline "<gray>ChoTenChan had {{ &yesterday }} followers yesterday and gained {{ &today }} followers today.Currently, she has <aqua>{{ math + [ &yesterday &today ] }}</aqua> followers"`

![QQ_1742456764621](https://github.com/user-attachments/assets/9bd01f0d-2848-4fdc-9d83-76f4af6d3bdd)

### Check

check a value.

Example:

* `check papi "%player_name%" == "AmeChan"`
* `check 3 >= 2` (Always True)

> [!WARNING]
> Please make sure you installed this Papi Expansion, too.

> [!IMPORTANT]
> The equal symbol **isn't =, it's ==**.

If my player name is "AmeChan", it return true, otherwise false.

![QQ_1742457344781](https://github.com/user-attachments/assets/e8912e58-e052-4e51-b296-cbabf9105295)

### If

OK,well,the most important part.

* `if {action} then {action} [else {action}]`

Looks complex,right? Explain:

`if <condition> then <execute some script> else <otherwise execute some script>`

Examples:

* `if check papi "%player_name%" == "AmeChan" then minitell "<green>Good night,Ame Chan!" else minitell "<red>You are not Ame Chan!"`

![QQ_1742457713867](https://github.com/user-attachments/assets/2db9962e-a87a-4a0e-859a-7d264feb3ddb)

> [!IMPORTANT]
> If you want to execute multiple statements simultaneously, please add curly braces to avoid confusion.
> 
> Example: `if true then { tell "first action" tell "second action" } else { tell "first else action" tell "second else action" }`

### List

The writing of the list is very common.

* `[ <ListItem1> <ListItem2> <ListItem3> ... ]`

You can use Join action to merge all return values from the action list into a string return, using spaces as separators by default.

* `join {action list} [by {token}]`

Example:

* `minitell inline ""<yellow>The AmeChan Name's aliases: <aqua>{{ join [ OMGkawaiiAngel-chan Chouzetsu Saikawa Tenshi-chan Choten-chan raincandy_U x_angelkawaii_x Abyss@fmPf1KVp6 Rain ] by "<gray>, <aqua>" }}""`

![QQ_1742458832862](https://github.com/user-attachments/assets/1b9792bd-25db-498e-beba-fd098c4e3abb)

> [!TIP]
> You can use multiple quotation marks for priority classification to avoid incorrect parsing between different quotation marks.

### Permission

Use the return value of the action as permission to determine whether the executor holds the permission.

* `perm {action}`
* `permission {action}`

You can Use with If, right? Example:

* `if permission "needy.girl.overdose" then minitell "<green>Have Permission" else minitell "<red>Haven't Permission"`

![QQ_1742461104239](https://github.com/user-attachments/assets/fd2e5db9-7e33-4e67-8007-7c42ba7f1623)

## Advanced

### Any & All

What if we have to simultaneously judge multiple conditions and only need to satisfy one or all of them? Nested multiple layers of if? Of course not, we have a simpler method.

#### Any

**Any:** Check if _**ANY**_ of the return values in the operation list contain **true**.

Speak in human language: Execute all actions once, and if any result is true, return true (for any).

* `any {action list}`

Example:

* `any [ false true ]` // Returns TRUE (Because have an action return true)
* `any [ false false false false true ]` // Returns TRUE (Because have an action return true)
* `any [ check 1 == 2 check 114 == 514 ]` // Returns FALSE (Because have NOT any action return true)
* `if any [ check 1 == 1 check 2 == 2 ] then minitell "Any judgment passed."` // ANY return TRUE, send _Any judgment passed_ message.
* `if any [ check papi "%player_name%" == "AmeChan" check papi "%player_name%" == "ChoTenChan" ] then minitell papi "<green>My name is <aqua>%player_name%</aqua> ,I am AmeChan or ChoTenChan." else minitell "<red>I am not AmeChan or ChoTenChan."` // If My name is AmeChan or ChoTenChan send _My name is %player_name%,I am AmeChan or ChoTenChan._ message, otherwise send _I am not AmeChan or ChoTenChan._.

![QQ_1742506678669](https://github.com/user-attachments/assets/ac060a9e-88dd-4977-8287-219691ee78e6)

#### All

**All:** Check if _**ALL**_ of the return values in the operation list contain **true**.

Speak in human language: Execute all actions once, and if all results is true, return true (for all).

* `all {action list}`

Example:

* `all [ false true ]` // Returns TRUE (Because have all action return true)
* `all [ true true true true false ]` // Returns FALSE (Because have an action return false)
* `if all [ check papi "%player_name%" == "AmeChan" check papi "%player_health%" >= 20 ] then minitell papi "My name is %player_name%,my health is %player_health%, My name is AmeChan and health >=20" else minitell "Im not Ame or Health NOT >=20"` // If My name is AmeChan and health >= 20 send _My name is %player_name%,my health is %player_health%, My name is AmeChan and health >=20_ message else send _Im not Ame or Health NOT >=20"_.

![QQ_1742506962900](https://github.com/user-attachments/assets/55d969be-adec-4ea4-b8cf-656edbe493c8)

> [!TIP]
> Do not forget player chat 255 characters limit.

### Async

Execute actions in asynchronous plans that are not subject to lifecycle control.

After the program runs, all unfinished Async actions will be closed directly.

Example:

* `async { tell "I love..." sleep 1s tell "And ChoTenChan" } tell "AmeChan"`

Will only tell:

* `I love...`
* `AmeChan`

(No `And ChoTenChan`,becaust the program ended, the async closed directly.)

![QQ_1742509578774](https://github.com/user-attachments/assets/58db06f3-e3c4-4822-a6c0-c3a31c8c6701)

### While

* `while <condition> then <repeat until condition is false>`

Example:

* `while player sneaking then { tell sneaking sleep 1s }`
* `while check papi "%player_health%" <= 6 then { minitell papi "<red>Your health is %player_health%,it's low,healing 1 HP..." player health add 1 }`

![QQ_1742509224087](https://github.com/user-attachments/assets/a7de37ab-b5da-44eb-a14c-b60144d8a0bd)

> [!CAUTION]
> Never run action contains **sleep in main(Sync) thread**!

## End

Now you should learned basic usage of Kether. But remember, the kether is very powerful.

You can look practise instance below.

And I just tells <= 5% actions of kether.you can look all actions/shells below:

> [!TIP]
> [Kether Shell List](https://kether.tabooproject.org/list.html)

## Practise

### Trmenu: Tell Message by left click
> [!NOTE]
> This practise required [TrMenu V3](https://hhhhhy.gitbook.io/trmenu-v3/)

Build a icon,and left click will tell messages

```
Title: '&{#00DDFF}TEST MENU'

Layout:
  - '         '
  - '    M    '
  - '         '
PlayerInventory: []
Icons:
  'M':
    display:
      material: structure_void{model-data=10000}
      name: '&bClick to say!'
      lore:
        - '&7 JUST A LORE '
    actions:
      left:
        - 'tell color "&bI LOVE AME-CHAN!"'
```

Show:

![QQ_1742507687336](https://github.com/user-attachments/assets/894c683c-5dc6-43f5-89a1-7ff717246f68)
