# Running Cardano Node

## Location file Cardano Files

/etc/cardano-node/
  This folder contain cardano-node binary and all necessary file to run cardano node.

## Create user
```
sudo useradd --no-create-home --shell /bin/false cardano-node
```
## Set environment Variable
```
export CARDANO_NODE_SOCKET_PATH=~/relay/socket
```

## Run Cardano-node manually
```

```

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
WorkingDirectory= $HOME/relay
ExecStart = /usr/local/bin/cardano-node run \
 --topology testnet-topology.json \
 --database-path db \
 --socket-path socket \
 --host-addr 172.31.41.88 \
 --port 3005 \
 --config testnet-config.json 
User=$USER

[Install]
WantedBy=multi-user.target
```

reload systemd to run cardano_node.service
```
sudo systemctl daemon-reload
sudo systemctl start cardano-node
sudo systemctl status cardano-node
```
run cardano node using following command
```
sudo systemctl start cardano-node
```
check cardano_node status
```
sudo systemctl status cardano-node
```




