
Update Server O/S
```
sudo apt-get update
sudo apt-get upgrade
sudo reboot 
```


# Building the Node

## Shutdown node
```
sudo systemctl stop cnode
```

## Build Node

```
cd ~/git
sudo rm -R cardano-node
git clone https://github.com/input-output-hk/cardano-node 
cd cardano-node

git fetch --tags --all
git checkout 1.30.1


echo -e "package cardano-crypto-praos\n  flags: -external-libsodium-vrf" > cabal.project.local
$CNODE_HOME/scripts/cabal-build-all.sh
```

It will takes around 40 minutes

# Restart Node

```
sudo systemctl start cnode
```

# Rotating KES after upgrade

CNTOOLS

Pool->Rotate
Don't press any key until it finish.
Restart your node.
go to gLiveView to check if your BP is back as


