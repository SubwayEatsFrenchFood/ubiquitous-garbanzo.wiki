# Log01 and Web01 Setup
## Log01
* On Log01 comment out "Mod Load imudp", "UDPServerRun 514", "ModLoad imtcp", "InputTCPServerRun 514" in /etc/rsyslog.conf


* Create a new file at /etc/rstslog.d/03-sec350.conf
> module(load="imudp")
input(type="imudp" port="514" ruleset="RemoteDevice")
template(name="DynFile" type="string"
    string="/var/log/remote-syslog/%HOSTNAME%/%$YEAR%.%$MONTH%.%$DAY%.%PROGRAMNAME%.log"
)
ruleset(name="RemoteDevice"){
    action(type="omfile" dynaFile="DynFile")
}

## Web01
* Restart rsyslog and then run the following command from web01 to test changes

logger -t SEC50: testing web01

## Log01
* Then from log01 run

cat /var/log/remote-syslog/web01-spencer/'YEAR.MONTH.DATE'.SEC350.log

## Web01
* Back on web01 add the following line to /etc/rsyslog.d/sec350.conf

authpriv.* @172.16.50.5

systemctl restart rsyslog

verify by attempting to ssh into web01 and enter an incorrect password and check logs stored on log01

## Fw01
configure

set system syslog host 172.16.50.5 facility authpriv level info

commit

save