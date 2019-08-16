# Resistance ElectrumX Server

## Clone Resistance ElectrumX

```
sudo apt-get install python3-setuptools python3-multidict python3.6 python3.6-dev libleveldb-dev

git clone https://github.com/ResistancePlatform/electrumx
cd electrumx
vi setup.py
    install_requires=['plyvel', 'pylru', 'aiohttp >= 1', 'x11_hash', 'uvloop', 'scrypt'],
sudo python3.6 setup.py install
```

## Setup ElectrumX

Run 

```
sudo vim /etc/systemd/system/electrumx_RES.service
```

Then paste in the following:

```
[Unit]
Description=Electrumx_RES
After=network.target

[Service]
EnvironmentFile=/etc/electrumx_RES.conf
ExecStart=/usr/local/bin/electrumx_server
User=ubuntu
LimitNOFILE=8192
TimeoutStopSec=30min

[Install]
WantedBy=multi-user.target
```
Save the file. Then run:

```
sudo vim /etc/electrumx_RES.conf
```

and paste in (modify the rpc_username,rpc_password, and your server ip to match what you have in `~/.resistance/resistance.conf`):

```
COIN = Resistance
DB_DIRECTORY = /home/ubuntu/electrumdb_RES
DAEMON_URL = http://RESISTANCE_RPC_USERNAME:RESISTANCE_RPC_PASSWORD@127.0.0.1:8132/
HOST =
EVENT_LOOP_POLICY = uvloop
PEER_DISCOVERY = self
SERVICES = rpc://,tcp://YOUR_SERVER_IP:50001
```

Now start everything up:

```
sudo systemctl start electrumx_RES
```

Check the Status with:

```
sudo systemctl start electrumx_RES
```

