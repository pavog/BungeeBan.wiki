# BungeeBan Configuration #

In the following you will learn how to setup the BungeeBan plugin.

Navigate to the `plugins/` folder of your server. Open the `config.yml` file with a text editor such as Notepad++. The `config.yml` file contains all important settings.

If something is wrong with your config.yml, you can always delete it and generate a new one. The default config.yml can be found here: http://vincidev.de/vincidev/BungeeBan/raw/master/src/config.yml.

**Step 1**

First of all, you have to decide whether you want to use `MySQL` or `SQLite`. If you have a large server network (maybe even with multiple proxies), MySQL is the way to go. If you are not very familiar with MySQL and want to have an easy setup, SQLite is just as great.

*What are the differences between SQLite and MySQL?*

With SQLite enabled, all of your bans/mutes will be stored locally in a file within the plugins folder. Usually `bungeeban.db`. Using SQLite has the advantage, that it is fast, and lightweight. 
With MySQL enabled, your bans/mutes will be stored on a MySQL server, which you first have to setup. Using MySQL requires some knowledge about MySQL.

**Step 2**

If you want to use `SQLite`:
- If you want to use SQLite, you basically don't need to change anything in the config. If you want to, you can change the path to the SQLite file, which is not needed though.

If you want to use `MySQL`:
- You have to have a running MySQL Server with access to it
- Create a new user with a new database. Make sure the created user has access to the created database.
- In the config, change the backend to ```backend: 'mysql'```, so BungeeBan knows, it should attempt to connect to MySQL.
- Now, enter your login data under the `mysql` block. If you are familiar with MySQL, you should know what to do. Basically, you only need to touch database, username and password

Now restart your BungeeCord server by typing in `end`. If you see any error messages in the config, it is very likely that you didn't setup the MySQL or SQLite correctly.

**Step 3**

Now you can select which commands are blocked for users, who are muted. You do that under the `mute_deny_commands:` line. Every new line below it represents a new command. Simply add a new line with `- '/command'` to block a new command.

Now restart your BungeeCord server by typing in `end`.

**Step 4**

Now, you can edit the messages. BungeeBan lets you edit any message of the plugin. You can do that under the `lang:` section of the file.

As this should be very self explanatory, I will not go into this issue further. You can use § colourcodes by using the `&` symbol, as you are probably used to from most other plugins.

**Step 5**

Make sure you have setup the Permissions correctly. Learn about the permissions here: http://vincidev.de/vincidev/BungeeBan/wikis/permissions
