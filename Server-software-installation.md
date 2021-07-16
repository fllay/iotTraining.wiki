## Install nodejs on the server 

Type this commands at prompt
```
sudo apt-get update
```
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.2/install.sh | bash
```
exit from shell
```
exit
```
Reconnect to server
```
ssh root@203.150.243.118
```
Verify nvm installation and install nodejs
```
nvm --version 
```
```
root@voip:~#  nvm --version 
0.35.2
```
Install node js
```
nvm install 10.5
```

```
root@voip:~# nvm install 10.5
Downloading and installing node v10.5.0...
Downloading https://nodejs.org/dist/v10.5.0/node-v10.5.0-linux-x64.tar.xz...
######################################################################### 100.0%
Computing checksum with sha256sum
Checksums matched!
Now using node v10.5.0 (npm v6.1.0)
Creating default alias: default -> 10.5 (-> v10.5.0)
```

Verify ```nodejs``` and ```npm``` version

```
root@voip:~# node -v
v10.5.0
root@voip:~# npm -v
6.1.0
```



##  Install node-red 
```
npm install -g --unsafe-perm node-red
```


## Start node red at boot

```
sudo npm install -g pm2
```

```
root@voip:~# sudo npm install -g pm2

[ .................] | fetchMetadata: sill resolveWithNewModule moment@2.29.1 checking installable status
:
:
/usr/bin/pm2-runtime -> /usr/lib/node_modules/pm2/bin/pm2-runtime


+ pm2@5.1.0
added 180 packages from 203 contributors in 190.922s
```

Find ```node-red``` location

```
which node-red
```
```
root@voip:~# which node-red
/root/.nvm/versions/node/v10.5.0/bin/node-red
```

Start ```node-red```as a service

```
pm2 start /root/.nvm/versions/node/v10.5.0/bin/node-red -- -v
```

```
root@voip:~# pm2 start /root/.nvm/versions/node/v10.5.0/bin/node-red -- -v



[PM2] Spawning PM2 daemon with pm2_home=/root/.pm2
[PM2] PM2 Successfully daemonized
[PM2] Starting /root/.nvm/versions/node/v10.5.0/bin/node-red in fork_mode (1 instance)
[PM2] Done.
┌────┬────────────────────┬──────────┬──────┬───────────┬──────────┬──────────┐
│ id │ name               │ mode     │ ↺    │ status    │ cpu      │ memory   │
├────┼────────────────────┼──────────┼──────┼───────────┼──────────┼──────────┤
│ 0  │ node-red           │ fork     │ 0    │ online    │ 0%       │ 22.3mb   │
└────┴────────────────────┴──────────┴──────┴───────────┴──────────┴──────────┘

```


Save ```node-red``` service and start at boot
```
pm2 save
```
```
root@voip:~# pm2 save
[PM2] Saving current process list...
[PM2] Successfully saved in /root/.pm2/dump.pm2
```

Start node-red at boot

```
pm2 startup 
```

```
root@voip:~# pm2 startup 
[PM2] Init System found: systemd
Platform systemd
Template

:
:
+---------------------------------------+
[PM2] Freeze a process list on reboot via:
$ pm2 save

[PM2] Remove init script via:
$ pm2 unstartup systemd

```
Verify that node-red process is running

```
pm2 list
```

```
root@voip:~# pm2 list
┌────┬────────────────────┬──────────┬──────┬───────────┬──────────┬──────────┐
│ id │ name               │ mode     │ ↺    │ status    │ cpu      │ memory   │
├────┼────────────────────┼──────────┼──────┼───────────┼──────────┼──────────┤
│ 0  │ node-red           │ fork     │ 0    │ online    │ 0%       │ 77.0mb   │
└────┴────────────────────┴──────────┴──────┴───────────┴──────────┴──────────┘
```


##Install MQTT Broker
Install ```mosquitto``` using apt
```
sudo apt update -y && sudo apt install mosquitto mosquitto-clients -y
```

```
root@voip:~# sudo apt update -y && sudo apt install mosquitto mosquitto-clients -y
```

Verify that ```mosquitto``` is running

```
sudo systemctl status mosquitto
```
```
root@voip:~# sudo systemctl status mosquitto
● mosquitto.service - LSB: mosquitto MQTT v3.1 message broker
   Loaded: loaded (/etc/init.d/mosquitto; generated)
   Active: active (running) since Wed 2021-07-14 22:52:48 +07; 2min 32s ago
     Docs: man:systemd-sysv-generator(8)
    Tasks: 1 (limit: 1151)
   CGroup: /system.slice/mosquitto.service
           └─5133 /usr/sbin/mosquitto -c /etc/mosquitto/mosquitto.conf

Jul 14 22:52:48 voip systemd[1]: Starting LSB: mosquitto MQTT v3.1 message broker...
Jul 14 22:52:48 voip mosquitto[5127]:  * Starting network daemon: mosquitto
Jul 14 22:52:48 voip mosquitto[5127]:    ...done.
Jul 14 22:52:48 voip systemd[1]: Started LSB: mosquitto MQTT v3.1 message broker.

```