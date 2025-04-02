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

* Execute by command's executor: `/chotenchat api eval <script>` (or `/chatapi eval <script>`)
* Execute by a selected player: `/chotenchat api evalByPlayer <player> <script>` (or `/chatapi evalByPlayer <player> <script>`)

## Evaling ChoTen Kether Command

Example: 
* `/chotenchat api eval tell "I love you,Ame Chan."`
* `/chatapi eval tell "I love you,Ame Chan."`

Result:

![QQ_1742706780595](https://github.com/user-attachments/assets/1c63e4ff-3986-4987-afa7-991bfd25e8f5)

* `ChotenChat -> Kether: xxx` tells you what script is running. We are running `tell "I love you,Ame Chan."`, right?
* `ChotenChat -> Return: Kotlin1822.Unit` It tells you the return value of the script. In this script,it returnd UNIT (Nothing).

> [!TIP]
> The `Kether: xxx` and `Return:` will only show in using debug command (`/chatapi eval` etc.)
> 
> You can also use `/... evalSilent` or `/... evalByPlayerSilent` to run silently (without prompting)
# Basic

The Action, aka statements,It looks like:

* tell {action}
* color {action}

the actions can be merged,such as:

* tell color {action}

## Tell

Tell a message to sender.It's easy.just use:

> tell {action} | send {action} | message {action}

Example:

* tell "But then, I had a great idea! I used F5!"

> /chotenchat api eval tell "But then, I had a great idea! I used F5!"

<img src="https://github.com/user-attachments/assets/5e9fb81a-c163-41fd-be22-ee01598973d4" height="300px">

## Color

If you only use `tell` to output colored sentences, you need to manually write Bukkit color symbols (&) as section breaks (§), which is too troublesome. Don't worry, the `color` action will solve this problem.

> color[ed] {action}

Examples:

* color "&a I am ChoTenChan's fans."
* color "&{GREEN} I am ChoTenChan's fans."
* color "&{#7FB80E} I am ChoTenChan's fans."
* color "&{000,255,000} I am ChoTenChan's fans."

> [!CAUTION]
> Minimessage Platform Not Support legacy color code.

<img src="https://github.com/user-attachments/assets/dfc349e8-6ac4-4eff-acad-c17b426c26c9" height="200px">

We can observe that the return value has changed. (To `§a I am ChoTenChan's fans`)

And at this point,we can perform a tell operation using the return value (which is the string converted from the color code).

* `tell color "&a I am ChoTenChan's fans."`

Let's try it out:

> `/chatapi eval tell color "&a I am ChoTenChan's fans."`

<img src="https://github.com/user-attachments/assets/7f2da8c7-e963-4f8d-86d0-21d7044c7364" height="200px">

> [!CAUTION]
> The legacy color code (§) is not supported on adventure platform.Use it will throw Exception.
> From Version 0.2.1 ChoTenChat no longer support it.

## MiniTell

Since Minimessage does not support old color codes, how can we convert them? 

Don't worry, we have two options: one is to use `MiniTell`, and the other is to use `CompText`.

> minitell {action}

Examples:

* `minitell "<gradient:#66ccff:#ff00ff>ChoTenChan Forever!"`
* `minitell "<gradient:#66ccff:#ff0000>ChoTenChan Forever!"`

> `/chatapi eval minitell "<gradient:#66ccff:#ff00ff>ChoTenChan Forever!"`

<img src="https://github.com/user-attachments/assets/2db01210-86ea-46db-a6d3-6669fd1faebc" height="200px">

> [!WARNING]
> The `minitell` is provided by `ChoTenChat`. it's no longer usable if you deleted this plugin or plugin incomptable.

I