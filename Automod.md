Help command: ```.help automod```
<br />

<img src="https://cdn.discordapp.com/attachments/843519647055609856/865970528871383080/unknown.png" width=280>
<br />
<br />

By default the plugin is disabled.

#### .filters
  Shows all auto moderation filters, the enabled/disabled emoji before their names shows their status whether they are enabled or disabled </br>
  To configure each filter, use the command ```.filter <filter_name>```. There are four filters: ```badwords```, ```links```, ```invites```, ```mentions``` </br></br>

  To change the response of each filter react to the [gear emoji](https://cdn.discordapp.com/emojis/860554043284914218.png?v=10?size=10). To toggle between enable/disable, react to the other emoji which would be either the [disable](https://cdn.discordapp.com/emojis/847850081700020254.png?v=1) emoji if currently that filter is enabled and would be [enable](https://cdn.discordapp.com/emojis/847850083819323442.png?v=1) emoji if currently that filter is disabled. </br>
  All filter configuration commands are only visible in that filter's embed only if the filter is enabled. </br> </br>
  BadWords and Mentions filters have some extra configurations available, let's have a look into that:
  ```
  * BadWords: 
  .addbadword <your_word> - To add any badword in the list which bot would delete
  .removebadword <you_word> - To remove any badword, make sure that the word is already in the bad word list or else it won't work
  .allbadwords - To view all bad words, this will show all words
  
  * Mentions
  .mentionamount - To add a custom amount of mentions which the bot would delete for mass mentions, remember that only unique mentions are deleted!
  ```
#### .automodblacklist \<channel>
  This command blacklists a channel from auto moderation, members are immune to all filters in that channel.
      
#### .automodwhitelist \<channel>
  By default, all channels are whitelisted hence protected with auto moderation but if any channel has been blacklisted using the previous command then they can be whitelisted again using this command.
  
#### .addmodrole \<role>
  This commands adds a role in the *moderator role list* therefore members having any of the roles which are in the list are immune to all auto moderation actions by the bot.

#### .removemodrole \<role>
  Any role which has been added as a moderator role earlier can be removed from the list using this command, members having this role would no longer be immune to auto moderation.
  
#### .allmodroles
  Use this command to see all moderator roles which you have added to the list, moderator is the just a common usage and example but you can add any roles :D

#### .ignorebots
  Use the command to toggle betwen *ignorebots mode*, this mode decides whether other bots will be affected by auto moderation by Axiol or not, using the command returns an embed which tells the current status of ignorebots mode, to switch just react to the emoji which Axiol will add itself, it would be either the [enable](https://cdn.discordapp.com/emojis/847850083819323442.png?v=1) emoji or [disable](https://cdn.discordapp.com/emojis/847850081700020254.png?v=1) depending on the current status.