Welcome to the kafkaClientJava wiki!

**Setup the service on Ubuntu**

Create a file in '/etc/systemd/system'
<pre>
#!/bin/bash
#
[Unit]
Description=Java Service

[Service]
User=nobody
# The configuration file application.properties should be here:
WorkingDirectory=/home/ubuntu/kafkaClientJava
ExecStart=/usr/bin/java -jar target/kafkaClientJava-0.1.jar
SuccessExitStatus=143
TimeoutStopSec=10
Restart=on-failure
RestartSec=5
StandardOutput=syslog               # Output to syslog
StandardError=syslog                # Output to syslog
SyslogIdentifier=kafkaClientJava

[Install]
WantedBy=multi-user.target
</pre>