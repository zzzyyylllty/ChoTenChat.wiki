# What is Kether?

> [!NOTE]
> This tutorial **only introduces ChoTenTech and TabooLib native** actions.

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
