# What is Kether?

_Kether is a scripting language built into the TabooLib framework, created by Mr. Hailuo. It can easily implement various functions (such as sending action bar or title information, changing player game mode, obtaining variables, etc.), and it also has a good extension API, which can make it easier for other developers to develop their own action statements._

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
