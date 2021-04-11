# Running Cardano Node

Create Service file to run cardano as a service.
```
sudo /etc/systemd/system/cardano_node.service
```
content of the cardano_node.service
```
[Unit]
Description=Lion Pool
After=multi-user.target

[Service]
Type=simple
ExecStart=/usr/local/bin/cardano-node run \
 --topology $NODE_TOPOLOGY \
 --database-path $NODE_DBPATH \
 --socket-path $NODE_SOCKETPATH \
 --host-addr $NODE_HOSTADDR \
 --port $NODE_PORT \
 --config $NODE_CONFIG
KillSignal = SIGINT
RestartKillSignal = SIGINT
StandardOutput=journal
StandardError=journal
SyslogIdentifier=cardano-node

LimitNOFILE=32768

Restart=on-failure
RestartSec=15s
WorkingDirectory=~
User=ec2-user
Group=ec2-user

[Install]
WantedBy=multi-user.target
```
reload systemd to run cardano_node.service
```
sudo systemctl daemon-reload
```
run cardano node using following command
```
sudo systemctl start cardano_node
```
check cardano_node status
```
sudo systemctl status node_exporter
```




