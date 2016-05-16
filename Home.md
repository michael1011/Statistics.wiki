**To use this plugin you need a MySQL database!**

Statistics is a Bukkit/Spigot plugin to collect Statistics about your users. It tracks 

- the IP address,
- the times the player connected,
- the time the player was online,
- when the player was online the last time,
- when the player connected the first time,
- how often the player died,
- how often the player was killed,
- how many players the player killed,
- how many entities the player killed.

The stats of the player are live. The plugin will send it direct to the database when the player kills a mob, connects to the server, etc...

But this plugin does not only collect stats of your players but also of your server in an intervall you can edit in the "config.yml" file. The server stats contain:

* the time when the stat were collected
* the current tps
* if the server was connected to the internet
* how many players were online
* how many ram the server had
* how much of that ram were free

To get this data you can you the command ([command wiki](https://github.com/michael1011/Statistics/wiki/Command)) or my [StatisticsGUI](https://github.com/michael1011/StatisticsGUI) plugin.