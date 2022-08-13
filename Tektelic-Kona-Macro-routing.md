We recently check configuration with routing from eth to wwan.
So, you need to do this in cli (connected to GW via SSH):

> $echo 1 > /proc/sys/net/ipv4/ip_forward  
> $vi /home/root/iptables-restore.sh

Put this text in file and save it:
 
> !# /bin/bash  
> EXTIF=wwan0  
> INTIF=eth0  
> echo 1 > /proc/sys/net/ipv4/ip_forward  
> iptables -A FORWARD -i $EXTIF -o $INTIF -m state --state ESTABLISHED,RELATED -j ACCEPT  
> iptables -A FORWARD -i $INTIF -o $EXTIF -j ACCEPT  
> iptables -t nat -A POSTROUTING -o $EXTIF -j MASQUERADE  

Then execute these commands:  
> $chmod +x /home/root/iptables-restore.sh  
> $crontab -e  

Add this line and save file:  
> @reboot sleep 30 && bash /home/root/iptables-restore.sh  

Now you can try reboot and check, routing start work after 30 seconds delay on reboot.
The most important in this case:
-	We setup static IP on eth0 interface
-	We setup the same subnet as eth0 IP and set eth0 IP as default IPv4 GW on connected device
In this case traffic from connected device going to internet with routing on Kona Gateway, like in scheme below:
 
All other configuration also possible, just depend of requirements.
After enabling forwarding you just need to correctly setup iptables and for now the easiest way is make changes in script file.


![image](https://user-images.githubusercontent.com/111151951/184450748-a03bc2cb-880c-46ad-b19b-f20708b96841.png)
