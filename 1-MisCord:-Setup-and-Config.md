
# Setup and Configuration
***
 - _note: {prefix} is the current configured bot prefix used by MisCord by default this will be `m>`_
 - _note: MisCord will Currently only respond to Discord Admins_

1. invite the bot to your discord server <todo: add invite link>

2. move to a private admin channel (make sure you allow MisCord Access)
   * if you don't have one already create one (somewhere you can enter information that should not be public eg: rconPassword and apiKey when adding a server)

3. Issue a `{prefix} server-list` command to check everything setup correctly.
   * this should respond with a message stating no servers have been configured

4. Issue a `{prefix} server-add` command to add your first server
   * take note of the parameters it requests, you can pass these all in order to the server-add command to avoid going through the prompts
     but when doing so remember: _use Double Quotes around your server name if it contains spaces_

5. Take note of the Returned serverId this will be used when issuing other command to specify the server to act on.
   * you can check all added servers and their serverId at any time using `{prefix} server-list`

Now the Basic configuration is done. you can now use any other listed commands by specifying the serverId of the server to act on.
 > NOTE: use `{prefix} help` to get a list of all commands