# Changing timezone on rsyslog

Access the rsyslog.conf file, probably under /etc/rsyslog.conf  
in rsyslog.conf look for the lines that say  
> To enable high precision timestamps, comment out the following  
$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat  

Both of these lines should be commented out  
After these lines have been altered run the following commands to confirm your timezone  
> sudo systemctl restart rsyslog  
logger -t test wahttimeisit2  
sudo cat /var/log/messages | grep whattimeistit2