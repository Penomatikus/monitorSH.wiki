# First start

After downloading this script via git or simply by copy and paste, open a terminal and open the dictionary, where the file is stored. Now run the following commands to make this script runnable and run it.

Make it runnable:
* `sudo chmod +x ./monitor.sh`

Starting monitorSH:
* `sudo ./monitor.sh <device name>`

***

## How can I figure out the name of my wifi card?

You can simply enter the following command to get your current wifi-card names:
* `ifconfig | egrep -o '^w([a-zA-Z]|[0-9])*`

Your second choice would be the following command, printing all information about your network devices:
* `ifconfig`
