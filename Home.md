_**Recruitment Macro**_
This Macro requires an addon to allow for longer input strings 
To setup a recruitment (Smart) macro first download https://www.curseforge.com/wow/addons/macro-toolkit

This allows us to get over the 255 character limit.

This macro checks to see if you are in the chat channel and if so then it sends the message IF the specified ability is on cool down. This is to prevent spam.

1. After installed and launched wow type /macro
2. Click New 
3 a. Name it Eightysixed Recruitment.
3 b. Select an icon if you want.
3 c. click OK
4. Select the macro you made AND click the EXTEND Button.
5. Paste in this code:
```/script c="trade";i,n=GetChannelName(c);if i==0 then JoinChannelByName(c);ChatFrame_AddChannel(ChatFrame1,c);else if select(2, GetSpellCooldown('Unleash Life')) == 0 then SendChatMessage("<Eightysixed> is looking to supplement our roster for regular M+ activities as well as DPS for Raids Fridays @ 1800 Pacific","CHANNEL","ORCISH",i);end; end
/cast Unleash Life```
6. There are three variables you can update. 
6a: Trade = the channel name
6b: Unleash Life = your ability to bind the macro to
6c: The message can be changed

Reference:
```/script c="_Channel_Name_";i,n=GetChannelName(c);if i==0 then JoinChannelByName(c);ChatFrame_AddChannel(ChatFrame1,c);else if select(2, GetSpellCooldown('_Ability_Name_)) == 0 then SendChatMessage("_Your_Recruitment_Msg__c","CHANNEL","ORCISH",i);end; end
/cast Unleash Life```

If you need help please @Megalithe#9863