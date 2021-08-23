Help command: ```.help fun```
<br />
<br />

<img src="https://cdn.discordapp.com/attachments/843519647055609856/868409390359773184/unknown.png" width=280> </br>

By default this plugin is enabled.

#### .typeracer
  Makes you join a typing race queue quickly! The queue in which you are joined is the one with highest number of players out of all other queues to start the match quickly, in case there are not active queues then Axiol will inform you with that.

#### .typeracer new \<player_amount>
  This creates a new type racing match! In case there aren't any publically avaialable queues then you can create your own, the player amount is the total number of players required to start the match; not minimum or maximum.

#### .typeracer join \<code>
  Using this command you can join any typing race queue, every match (or queue) has a unique code using which anyone can join, the code is case sensitive.

#### .typeracer exit
  To leave the queue you are currently in, you can use this command. You don't need to define the match using code or name since one user can join only one queue at a time. There is no confirmation for leaving.

#### .typingtest \<type>
  Test your typing speed! There are two types of test right now: `time` and `word` </br>
  - **Time** based typing test is where you need to type as much as you can under the time you specify, note that your goal is not to complete the entire text given!
  - **Word** based typing test is the opposite of time based one, here you need to complete the entire text under 60 seconds, this test is quicker and starts right after you enter the command and has much smaller text.

  2 seconds are subtracted from total time taken to cover up time taken for image to load and user to start typing.

#### .embed \<channel>
  Use this command to create an embed! These embeds are not useful right now which means you would need to create new embed everytime, if you wish to not set anything which Axiol asks then just type `skip`. As you keep going on, the original embed becomes the preview therefore edits itself to the embed you are creating after each step. This will be the proccess:
  - You would need to set the colour, either you can react to one of the colour circle emojis or react to the paint brush emoji to set a custom hex, when you are done press the continue emoji at the last (not compulsary, can be skipped with the default color)
  - Axiol will ask for title (required)
  - Axiol will ask for description (not required, can be skipped by typing 'skip')
  - Axiol will ask for thumbnail, a file or link can be used; only static images (pngs, jpgs etc) supported (not required, can be skipped)
  - The embed is ready to be sent! However you are free to add fields, footer, image and author by reacting to the respective emojis in the new embed sent, at this point you will see a [tick](https://cdn.discordapp.com/emojis/847850079968559175.png?v=1) emoji in your original embed (which became the preview) just click on the tick emoji to send it to the channel which you defined at the beginning when using the command!

#### .avatar \<user>
  Shows the avatar or profile picture as many say of the user! Notice that it's user not member which means avatar of anyone from discord whether they are in server or not can be viewed.