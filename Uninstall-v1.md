<img height=auto width=100% src="https://github.com/wirefalls/geo-nft/blob/main/media/geo-earth.jpg" alt="Geolocation for nftables">

### Uninstalling v1.0.x
---
Due to the project being renamed recently, it's necessary to uninstall v1.0.x of the source code before installing the latest version. This is a one-time event for those that downloaded the original project files (there were approximately 30 downloads). The latest code can be updated in the future with Git using instructions in the [[Installation Guide|Installation-Guide]]. To remove the old v1.0.x files:

&nbsp;
Remove the soft link to the geoip-nft.sh script in /usr/sbin
```
sudo rm /usr/sbin/geoip-nft
```

Stop the geoip-update.timer
```
sudo systemctl stop geoip-update.timer
```

Disable the geoip-update.timer
```
sudo systemctl disable geoip-update.timer
```

List all systemd timers to verify the geoip-update.timer has been removed.
```
sudo systemctl list-timers --all
```

Stop the geoip-update.service
```
sudo systemctl stop geoip-update.service
```

Disable the geoip-update.service
```
sudo systemctl disable geoip-update.service
```

**Back up any customized files that you created in the `/etc/nftables/geoip` directory (such as refill-sets.nft) to a safe place.**

Remove the old `/etc/nftables/geoip` directory and it's contents.
```
sudo rm -R /etc/nftables/geoip
```

Remove the old `/etc/geoip-nft.conf` file.
```
sudo rm /etc/geoip-nft.conf
```

Remove the old `/etc/geoip-nft-error.log` file if it exists.
```
sudo rm /etc/geoip-nft-error.log
```
&nbsp;
After installing the latest version, change any include lines in your ruleset or `refill-sets.nft` to reflect the new project file locations and base directory. Copy any customized files that you created to the new base directory `/etc/nftables/geo-nft`

---
***Geolocation for nftables*** documentation is licensed under the [GNU GPLv2](https://github.com/wirefalls/geo-nft/blob/main/LICENSE) (or at your option, any later version).
