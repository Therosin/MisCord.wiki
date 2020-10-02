
# Setup and Configuration
***
_note: {prefix} is the current configured bot prefix used by MisCord by default this will be `m>`_


1. invite the bot to your discord server <todo: add invite link>

2. create a private channel for MisCord Admin Commands and Notifications.
   * this Channel MUST be called `ServerConsole` (future updates may allow you to change this)
   * this channel should only be accessible by trusted server admins/owners and MisCord should have full permissions on this channel

3. within the `ServerConsole` channel Issue a `{prefix} server-list` command to check everything setup correctly.
   * this should respond with a message stating no servers have been configured

4. again within the `ServerConsole` channel Issue a `{prefix} server-add` command to add your first server
   * take note of the parameters it requests, you can pass these all in order to the server-add command to avoid going through the prompts
     but when doing so remember: _use DOUBLE Quotes around your server name IF it contains spaces_

5. Take note of the Returned ServerId this will be used when issueing other command to specify the server to act on.
   * you can check all added servers and their serverIds at any time using `{prefix} server-list`

Now the Basic configuration is done. you can now use any other listed commands by specifying the serverId of the server to act on.