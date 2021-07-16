MongoDB installation
```
sudo apt install -y mongodb
```
MongoDB installation verification
```
sudo systemctl status mongodb
```

```
root@voip:~# sudo systemctl status mongodb
● mongodb.service - An object/document-oriented database
   Loaded: loaded (/lib/systemd/system/mongodb.service; enabled; vendor preset: enabled)
   Active: active (running) since Fri 2021-07-16 11:30:37 +07; 31s ago
     Docs: man:mongod(1)
 Main PID: 22049 (mongod)
    Tasks: 23 (limit: 1151)
   CGroup: /system.slice/mongodb.service
           └─22049 /usr/bin/mongod --unixSocketPrefix=/run/mongodb --config /etc/mongodb.conf

Jul 16 11:30:37 voip systemd[1]: Started An object/document-oriented database.
```


Edit ```mongodb.conf``` so that it can be access from outside
```
sed "s;^[# ]*\(bind_ip * = *\)\(.*\);# \1\2\n\10.0.0.0;" "/etc/mongodb.conf"  > /etc/mongodb.conf.new 
```
```
mv /etc/mongodb.conf.new  /etc/mongodb.conf 
```
```
systemctl restart  mongodb
```


