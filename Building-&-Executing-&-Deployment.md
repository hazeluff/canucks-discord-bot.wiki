# Build
> `mvn clean install -DskipITs -DskipUTs`

The output will be in the `/target` folder named  `canucksbot-<version>-jar-with-dependencies.jar`.  
This output contains all the jar dependencies required to run by itself (dependencies don't need to be installed separately when deployed)

## Flags
The flags need to be prefixed with `-D`
| Flag | Description |
| --- | --- |
| skipITs (default=false) | Skip running Integration Tests |
| skipUTs (default=false) | Skip running Unit Tests |


# Execute
> `java -cp </path/to/jar> com.hazeluff.discord.bot.BotRunner <botkey>`  

`</path/to/jar>` is the path to the compiled jar  
`<botkey>` is the secret bot key (provided by your Discord App)

# Configurable Properties
Configurations are provided to the bot via [Config.java](https://github.com/hazeluff/canucks-discord-bot/blob/master/src/main/java/com/hazeluff/discord/Config.java).  
The property should be provided as VM arguments (`-D<property>`).  
| Purpose | Property(s) |
| --- | --- |
| Configure MongoDB | `mongo.host`, `mongo.port`, `mongo.username`, `mongo.password` |
| Updating Slash Commands with Discord | `deploy.scripts` (default=false) |
| Skip fetching NHL Games (debug/dev) | `load.games` (default=true) |

# Deployment
## Discord Bot Key
You will need to create your own Application in Discord Developer's Portal and get the token for its bot.  
![image](https://github.com/hazeluff/canucks-discord-bot/assets/6835005/33635de0-1a08-4da7-9984-116e00adb2bf)

## MongoDB
MongoDB needs to be running for the bot to function. The database can be running anywhere and the bot can be configured to point to other servers (See: .

## Scheduling
### Windows (current)
Run the bot using a batch (**.bat**) file and use **Task Scheduler** to schedule it to run on the system starting.  
The command is the same as above.  
`canucksbot.bat`  
> `java -cp </path/to/jar> com.hazeluff.discord.bot.BotRunner <botkey>`

### Ubuntu (old)
Install the following as a systemd service:  
`canucksbot.service`
> [Unit]  
> Description = CanucksBot Service  
> After=network.target auditd.service mongod.service  
>   
> [Service]  
> Environment=PATH_TO_JAR=<PATH_TO_JAR>  
> Environment=BOT_KEY=<BOT_SECRET_KEY>  
> WorkingDirectory=<WORKING_DIR>  
> ExecStart = /usr/bin/java -cp $PATH_TO_JAR com.hazeluff.discord.bot.BotRunner $BOT_KEY  
> TimeoutStopSec=10  
> Restart=on-failure  
> RestartSec=5  
>   
> [Install]  
> WantedBy = multi-user.target  

Replace `<PATH_TO_JAR>`, `<WORKING_DIR>`, `<BOT_SECRET_KEY>` with actual values.

When it is installed correctly, it can be controlled using:  
`sudo systemctl restart canucksbot`  
`sudo systemctl start canucksbot`  
`sudo systemctl stop canucksbot`  

## Updating Slash Commands
When the bot is run with `-Ddeploy.scripts=true` the bot only loads up to connect to Discord and run methods to update the slash commands.
See: [Discord - Application Commands](https://discord.com/developers/docs/interactions/application-commands)