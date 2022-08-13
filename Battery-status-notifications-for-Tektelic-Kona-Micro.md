For getting notifications you can use any type of syslog server, setup it on your side and open one collector port, preferable – TCP (but not strict)
As syslog server I prefer GrayLog – its pretty easy in installation and provide GUI for administrators with powerful correlation functional.

On GW we create bash script, for example put in /home/root folder and name it battnotif.sh  
> vi /home/root/battnotif.sh  

And put this text inside:

> #!/bin/bash  
> #getting current power source  
> batstatus=$(cat /tmp/battery.txt | head -2 | tail -1)  
> batstatusprev=$(cat /tmp/batteryprev.txt 2> /dev/null | head -2 | tail -1)  
> gwmac=$(cat /etc/default/tektelic-bridge.toml | head -48 | tail -1)  
> batnotif=$"$gwmac  $batstatus"  
> if [[ "$batstatus" != "$batstatusprev" ]]  
> then  
> #IP and port should be changed to your syslog server IP and port, if you want to sent UDP just change “tcp” to “udp” in next line  
>   echo $batnotif >> /dev/tcp/10.7.7.137/1514  
>   cp /tmp/battery.txt /tmp/batteryprev.txt  
> fi  

On Cron create task each one minute for running this script.  
> vi /etc/crontab  

and put this on last line:  

> "* * * * * root bash /home/root/battnotif.sh"

It will send battery status on first execute, then it will check each minute (frequency discussable with customers) GW powersource and if it changes – send syslog message to pre-setup host (10.7.7.137 and 1514 port should be replaced with customer syslog-server IP and port).

Result will look like this (This is part of GrayLog interface):
![image](https://user-images.githubusercontent.com/111151951/184459086-efce4f4a-8c9c-43bf-90f1-a0c045695ec7.png)

 
So, customer can easily copy GWid and found this GW in NS or OAM.
