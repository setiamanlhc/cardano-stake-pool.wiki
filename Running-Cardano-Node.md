# Running Cardano Node

Your cardano-node file is located at ~/.local/bin folder.

Create Service file to run cardano as a service.
```
sudo rm -rf /etc/systemd/system/cardano-node.service 
sudo nano /etc/systemd/system/cardano-node.service
sudo chmod 644 /etc/systemd/system/cardano-node.service
```
content of the cardano_node.service
```
[Unit]
Description=Lion Pool
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
WorkingEnvironment = /home/ec2-user/relay
ExecStart = /bin/bash -c 'start_relay_node.sh'
User=ec2-user

[Install]
WantedBy=multi-user.target
```

reload systemd to run cardano_node.service
```
sudo systemctl daemon-reload
```
run cardano node using following command
```
sudo systemctl start cardano-node
```
check cardano_node status
```
sudo systemctl status cardano-node
```




