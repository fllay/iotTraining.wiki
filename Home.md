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