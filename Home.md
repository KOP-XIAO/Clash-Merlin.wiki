Welcome to the Clash-Merlin wiki!

**教程分两部分：**
1. Clash的安装；
2. 透明代理的设置。
> 完成第1步之后，已经可以通过在设备上设置 http/socks 代理来实现扶墙；
> 完成第2步后，实现透明代理，无需在设备上做任何操作。
# I. Clash的安装
ps. 觉得写的不清楚不精彩的部分，可以参见另外教程（https://shrtm.nu/nGqM）
1. Clash固件 --- https://shrtm.nu/GFRV
下载适合你机器的armv版本clash固件，
2. 配置文件 config.yml
机场提供，或参考 
懒人规则： https://shrtm.nu/mR1W
神机规则：https://shrtm.nu/qcyo
> 做透明代理的话，dns部分 & redir-port & enhance-mode:redir-host 一定要不要注释掉了。
3.Country.mmdb
ip数据库，clash启动时会自动下载安装，但建议提前自备并上传。
链接：http://geolite.maxmind.com/download/geoip/database/GeoLite2-Country.tar.gz 
解压并改名 Country.mmdb 


# II. 透明代理设置
