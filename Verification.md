Help command: ```.help verification```
<br />

<img src="https://cdn.discordapp.com/attachments/843519647055609856/866550881569734656/unknown.png" width=280> </br>

By default this plugin is disabled. There are two types of verification named "Command verification" and "Bot verification". On first time enabling it, Axiol will ask for the channel to create it the verification channel, after sending the channel name it will create a 'Not Verified' and set up proper permissions, in case some role named "Not Verified" is found then Axiol will ask whether you want it to use the existing role, create new one while leaving the previous one or create a completely new fresh one and removing the previous one.

#### .verifyinfo
  This shows the verification information of the server which includes the verification channel, the verified role, the role which is given after a member is verified and a description of the type of verification the guild has.

#### .verifyswitch
  Since there are only two types of verification avaiable, using this command will switch the verification type quickly without any confirmation.

#### .verifyrole \<role>
  This adds a role which will be given to the members after they verify successfully, this is not required for members to be able to get verfied and view all channels again. At one time only one verified role can be added which means using this command again after setting up a verifyrole will replace the previous role with the new one.

#### .verifyroleremove
  This removes the verifed role, the role is not needed to define since only one verified role can be setted up.
  **Note: Verification is prone to most issues due to permissions, usage of this command is heavily recommended if that happens, in case you still face any issues then feel free to join the support server or DM me (Bolt#8905)**
