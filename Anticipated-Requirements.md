This for tracking requirements.  

At this early stage it is more of a brainstorming aggregation of what we need and/or should have.

There are potentially three levels of access that users may have:
1. viewers-public 
2. users-unavco employees So reports can be run and statistics can be calculated etc. 
3. admins - Database changes, upgrades etc.

Some item to consider while determining user access and group permissions:
    IP address and other network information are off limits to most public. We don’t want to advertise how to get to our receivers and other network equipment. 


Suggested criteria for determining a station's status:
Uptime, downtime, last check, next check, what kind of check is being performed. Voltage,temp, etc.  Storage used/availible, firmware, Satellites tracked (L1, L2 signal). These are must haves. It would be nice to have an output from the met stream. I know a lot of end uses would love to be able to look at met data.

A need for having FTP sever monitoring has been expressed.  In addition to regular server statistics (pingable etc.) it would nice to be able to get the date the most recent file was received on the server, the size of the file and potentially other characteristics that would help identify issues with the full path of data flowing from a station to the FTP server.
