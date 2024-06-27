
Henry edited this page on May 1 · [12 revisions](https://github.com/vimhe/BusinessDialogueSystem/wiki/Home/_history)
Welcome to the Bussiness Dialog System wiki!
Bussiness Dialog System - Readme - 2024
Create C++ Project
image

Install the Plugin
Open Unreal Editor. Click Edit -> Plugins to open the plugin window. Search for Table Dialog System and put a check mark at it.

Test Example Map
Open Unreal Editor. Open folder (In Unreal Editor folder tab): All\Engine\Plugins\TableDialogSystem\Maps\NewMap Open Launcher Level

Create New Dialog
Open Asset BP_DialogConfig.
image

AutoPlayTime ：
Variable AutoPlayTime <= 0 requires clicking to enter the next paragraph, AutoPlayTime > 0 means the dialogue automatically plays.

EventTrigger ：
The variable EventTrigger is true and needs to be triggered by an event to enter the next section. image

DialogContentArray
ChatID: unique id
ChatName: speaker name
ChatText:speaker content
ChatSound: play ChatText sound
OptionMap: Key is opetion content, Value is ChatID
Open BP_GameConfig
image Type Writer: typewriter effect

Open BP_RoleChatConfig
image

ChatIcon : Speaker image
ChatSoundEffect: If chatsound is not configured in BP_DialogConfig, you can configure the dialogue sound effect here
ChatMontage: Speaking Anim
LeftPos : Speaker image show position
Example of can be found @ Youtube: https://youtu.be/ub3o7H-ut7g
