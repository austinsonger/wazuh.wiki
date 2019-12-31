### Is a way to gather logs for wazuh_db on the wazuh manager host to see why it crashed. Along with that, is there a way to configure wazuh_db to handle more or fewer concurrent connections?

>  As far as I know wazuh-db also logs to /var/ossec/logs/ossec.log (e

```
2019/12/30 18:34:55 ossec-analysisd: ERROR: FIM decoder: Connection with wazuh-db lost. Reconnecting.
2019/12/30 18:34:55 ossec-analysisd: ERROR: FIM decoder: Cannot connect to '/queue/db/wdb': Connection refused (111)
```
> wazuh-db is local, but the process is dead at that point.
> Run manually - Sends it to stdout
> /var/ossec/bin/wazuh-db -d -f
> Write to log
> /var/ossec/bin/wazuh-db -d



### Slack Stopped Sending Logs

We may be able to find some useful information in the integrations log, `/var/ossec/logs/integrations.log`

Some action that could also help is to enable he integrator debug mode by changing integrator.debug=0  to integrator.debug=2  in `/var/ossec/etc/internal_options.conf`  (restarting the manager to apply changes)

We can try running a manual curl to check if the webhook is still working:
curl -X POST -H 'Content-type: application/json' --data '{"text":"Test message"}' YOUR_WEBHOOK_URL









