Step 1)
Nagios command with shell script for sending data to slack channel  
Add following script to the path /usr/local/bin/slack_nagios.sh
=====================================================================
``
[root@My-POC-NAGIOS ~]# cat /usr/local/bin/slack_nagios.sh
#!/bin/bash

WEBHOST_NAGIOS="10.X.X.X"
#SLACK_TEAM="<YOUR TEAMNAME>"
SLACK_TEAM="my-slack-channel"
SLACK_TOKEN="myslacktoken"
SLACK_CHANNEL="#my-slack-channel"
SLACK_BOTNAME="Nagios"

#Set the message icon based on Nagios service state
if [ "$NAGIOS_SERVICESTATE" = "OK" ]
then
    ICON_EMOJI=":thumbsup:"
elif [ "$NAGIOS_SERVICESTATE" = "WARNING" ]
then
    #ICON_EMOJI=":loundspeaker:"
    ICON=":warning:"
elif [ "$NAGIOS_SERVICESTATE" = "CRITICAL" ]
then
    #ICON_EMOJI=":broken_hard:"
     ICON=":exclamation:"
elif [ "$NAGIOS_SERVICESTATE" = "UNKNOWN" ]
then
    #ICON_EMOJI=":troll:"
     ICON=":question:"
else
    ICON_EMOJI=":octocat:"
fi


WEBHOOK_URL="Slack incoming webhook"

#request for posting to a channel
curl -X POST --data "payload={\"channel\": \"${SLACK_CHANNEL}\", \"username\": \"${SLACK_USERNAME}\", \"icon_emoji\": \":vertical_traffic_light:\", \"text\": \"${ICON_EMOJI} HOST: ${NAGIOS_HOSTNAME}   SERVICE: ${NAGIOS_SERVICEDISPLAYNAME} STATE: ${NAGIOS_SERVICESTATE} MESSAGE: ${NAGIOS_SERVICEOUTPUT} <http://${WEBHOST_NAGIOS}/usr/local/nagios/sbin/extinfo.cgi?host=${NAGIOS_HOSTNAME}|See Nagios>\"}" ${WEBHOOK_URL}

``
===========================================================

#Step 2
Add contact to the /usr/local/nagios/etc/contacts.cfg

[root@My-POC-NAGIOS ~]# cat /usr/local/nagios/etc/objects/contacts.cfg
define contactgroup{
        contactgroup_name       admins
        alias                   Nagios Administrators
        members                 nagiosadmin,slack
        }
define contact {
      contact_name                             slack
      alias                                    Slack
      service_notification_period              24x7
      host_notification_period                 24x7
      #service_notification_options             w,u,c,r
      service_notification_options             u,c,r
      host_notification_options                d,r
      service_notification_commands            notify-service-by-slack
      host_notification_commands               notify-host-by-slack
}

========================================================================================
#Step 3
Add command in /usr/local/nagios/etc/commands.cfg

[root@My-POC-NAGIOS~]# cat /usr/local/nagios/etc/objects/commands.cfg
define command {
      command_name     notify-service-by-slack
      #command_line     /usr/local/bin/slack_nagios.pl -field slack_channel=#infra-alerts
     command_line /usr/local/bin/slack_nagios.sh -field slack_channel=#infra-alerts -field HOSTALIAS="$HOSTNAME$" -field SERVICEDESC="$SERVICEDESC$" -field SERVICESTATE="$SERVICESTATE$" -field SERVICEOUTPUT="$SERVICEOUTPUT$" -field NOTIFICATIONTYPE="$NOTIFICATIONTYPE$"
}
==============================================================================================
#Step 4
Restart nagios service
