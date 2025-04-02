
# What is Kether?

> [!NOTE]
> This tutorial **only introduces ChoTenChat and TabooLib native** actions.

The **Kether** is not a plugin, it's a **scripting language** used by plugins developed using the **Taboolib framework** (such as TrMenu, TrChat, Adyeshach).

Of course, ChoTenChat is also a product of Taboolib and, as expected, supports Kether.

Although it is not omnipotent, it can perform most of the things you want to perform.

> [!NOTE]
> Kether Actions List:
> * [Kether Actions](https://kether.tabooproject.org/list.html)
>
> Other Kether Tutorials:
> * [Nitwikit](https://nitwikit.8aka.org/Java/lang/kether) (Chinese)
> * [SacredCraft](https://www.yuque.com/sacredcraft/kether) (Chinese)
> * [Feng Xi's unofficial TabooLib Dev Doc](https://taboolib.feishu.cn/wiki/PfrSw0c8VixY5NkeLuWcfYXNn4g) (For Developer,Chinese)
> * [Feng Xi's unofficial TabooLib Dev Doc - Register Custom KetherAction](https://taboolib.feishu.cn/wiki/RYDWwwT4ZiOpsakCEyRcXWOjnu1) (For Developer,Chinese)
>
> Other Kether Script Expansion Plugins:
> * [Vulpecula](https://www.yuque.com/lanscarlos/vulpecula-wiki-v2) (Free)
> * [Aboleth](https://xv5zac7cto.feishu.cn/docx/doxcnP4k0XN7IK7pcugdodQlJLh) (100 CNY)

# Prepare
## Eval Kether Script

ChoTenChat provides a convenient command for testers to easily execute Kether scripts.

* Execute by command's executor: `/chotenchat api eval <script>` (or `/chotenapi eval <script>` for all my plugins)
* Execute by a selected player: `/chotenchat api evalByPlayer <player> <script>` (or `/chotenapi evalByPlayer <player> <script>` for all my plugins)

## Evaling ChoTen Kether Command

Example:
> /chotenapi eval tell color "&6But then I had a great idea, I used F5"

![QQ_1743578408921](https://github.com/user-attachments/assets/6a91ebc8-e121-49bf-a78c-c5810b0c65e5)

* `ChotenChat -> Return: Kotlin1822.Unit` It tells you the return value of the script. In this script,it returnd UNIT (Nothing).

> [!TIP]
> The `Return:` will only show in using ChoTen API command (`/chotenapi eval` etc.)
>
> You can also use `/... evalSilent` or `/... evalByPlayerSilent` to run silently (without prompting)
# Basic

The Action, aka statements,It looks like:

> tell {action}
> color {action}

the actions can be merged,such as:

> tell color {action}

# Beginner

## Tell

Tell a message to sender.It's easy.just use:

> tell {action} | send {action} | message {action}

Example:

> /chotenapi eval tell "Sunk coster Sunken Costess"

![QQ_1743578645712](https://github.com/user-attachments/assets/f026998b-b1da-482a-8d25-1a05f6b7a863)

## Color

If you only use `tell` to output colored sentences, you need to manually write Bukkit color symbols (&) as section breaks (§), which is too troublesome. Don't worry, the `color` action will solve this problem.

> color[ed] {action}

Examples:

> color "&a I am ChoTenChan's fans."
>
> color "&{GREEN} I am ChoTenChan's fans."
>
> color "&{#7FB80E} I am ChoTenChan's fans."
>
> color "&{000,255,000} I am ChoTenChan's fans."

![QQ_1743578733893](https://github.com/user-attachments/assets/a5e10406-2038-47f2-a4d4-e02e88352301)

We can observe that the return value has changed. 

> [!INFO]
> It's actually To `§a I am ChoTenChan's fans`
>
> The ChoTenChat output will replace legacy color code for compable minimessage platform

And at this point,we can perform a tell operation using the return value (which is the string converted from the color code).

> `tell color "&aI am ChoTenChan's fans."`

Let's try it out:

> `/chotenapi eval tell color "&a Iam ChoTenChan's fans."`

![QQ_1743578702524](https://github.com/user-attachments/assets/fdd64a4d-abf1-45ac-998d-8cc2d80063a9)

> [!CAUTION]
> The legacy color code (§) is not supported on adventure platform.Use it will throw Exception.

## Papi

Tell a message to sender.It's easy.just use:

> papi {action}

Example:

> /chotenapi eval papi "%player_name%"

![QQ_1743579269281](https://github.com/user-attachments/assets/d176d971-c192-4338-be9f-ce88c7a51144)

Returned my name "AmeChan", right?

You can use it with others like `tell color papi "&dhello &e%player_name%"`

![QQ_1743579327529](https://github.com/user-attachments/assets/e84d88de-a780-443e-b33b-f0855d2660b8)

## MiniTell

Since Minimessage does not support old color codes, how can we convert them? 

Don't worry, we have two options: one is to use `MiniTell`, and the other is to use `CompText`.

> minitell {action}

Examples:

> `minitell "<gradient:#66ccff:#ff00ff>ChoTenChan Forever!"`
>
> `minitell "<gradient:#66ccff:#ff0000>ChoTenChan Forever!"`

> `/chotenapi eval minitell "<gradient:#66ccff:#ff00ff>ChoTenChan Forever!"`

![QQ_1743578850053](https://github.com/user-attachments/assets/8c9d8da1-1044-4791-a24f-91de604b41e5)

> [!WARNING]
> The `minitell` is provided by `ChoTenChat`. it's no longer usable if you deleted this plugin or plugin incomptable.

## Inline

Run kether in text.

> inline {action}

If we use `sender` it may also return player's name:

![QQ_1743579476408](https://github.com/user-attachments/assets/639a5499-6696-4331-8201-8d9ad0b9ea6d)

So for displaying name may also use it. and inline can used here:

Examples:

> `tell inline "You are {{ sender }}."`

> `/chotenapi eval tell inline "You are {{ sender }}."`

![QQ_1743579553385](https://github.com/user-attachments/assets/29c3d527-d1eb-44a6-8e1f-1534d8986047)

It can also be used to display the results of some mathematical operations, which we will discuss later!

# Advanced

## Variables

> set test yes (set variable `test`'s value to `yes`)
>
> set test to yes 
>
> &test (get var "test"'s value)

> [!IMPORTANT]
> The variable will be **destroyed immediately** when the **Kether environment** is shut down.
>
> You can understand that after the statement is executed, the variable **will not be stored**.

Do you remember `inline`? It can used here.

> set amebirth to 20000505 set chotenbirth to 20000707 minitell **inline** "<dark_purple>AmeBirth: <yellow>{{ &amebirth }} <aqua>ChoTenBirth: <yellow>{{ &chotenbirth }}"

> /chotenapi eval set amebirth to 20000505 set chotenbirth to 20000707 minitell **inline** "<dark_purple>AmeBirth: <yellow>{{ &amebirth }} <aqua>ChoTenBirth: <yellow>{{ &chotenbirth }}"

![QQ_1743579914225](https://github.com/user-attachments/assets/97e6b76d-b4d0-4fa7-8b4a-80fc4fc84819)

## Math

What should we do if we want to perform mathematical operations in Kether?

Let's use math script.

> math add [ 1 2 3 ]
>
> math mul [ 1 2 3 ]

looks complex. but we just need to know:

> math + [ 1000 5000 ] = return ( 1000 + 5000 )
>
> math - [ 10000 5000 ] = return ( 10000 - 5000 )
>
> math * [ 1 2 3 ] = return ( 1 * 2 * 3 )
>
> math / [ 5000 50 50 ] = return ( 5000 / 50 / 50 )

So For Example ChoTenChan had 900000 + 100000 followers , we can use this to calcurate:

> math + [ 900000 100000 ]

> /chotenapi eval math + [ 900000 100000 ]

![QQ_1743580169189](https://github.com/user-attachments/assets/c8ee084b-aae5-4c4d-a920-85792f1020b9)

> minitell inline "<yellow>Now ChoTenChan has <aqua>{{ math + [ 900000 100000 ] }}</aqua> followers."

> /chotenapi eval minitell inline "<yellow>Now ChoTenChan has <aqua>{{ math + [ 900000 100000 ] }}</aqua> followers."

![QQ_1743580244651](https://github.com/user-attachments/assets/44caf654-9dae-41e7-b621-81fd1e071e1f)

## Commands

> command {action} [as (console|player|op)]

Example:

> command "say Super Super!" - Normal Command (as Player)
>
> command "say Super Super!" as op - OP Command (as Player as OP)
>
> command papi "say Express %player_name%!" - Solve papi
>
> command "say Expression From Console!" as console - Execute command as console

> [!WARNING]
> It is not recommended to execute commands as an OP. This may lead to illegal permission acquisition. Whether in Kether or any other plugin.