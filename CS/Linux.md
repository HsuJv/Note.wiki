
<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=true} -->

# Content

<!-- code_chunk_output -->

1. [Content](#content)
2. [Network](#network)
    1. [Static IP](#static-ip)
        1. [Modify the interface file](#modify-the-interface-file)
        2. [Restart the internet modular](#restart-the-internet-modular)
    2. [PPPoE server](#pppoe-server)
        1. [Install PPPoE](#install-pppoe)
        2. [Configure PPPoE](#configure-pppoe)
        3. [Configure ip tables](#configure-ip-tables)
        4. [Run PPPoE server](#run-pppoe-server)
        5. [Shutdown the server](#shutdown-the-server)
        6. [View the logs](#view-the-logs)
        7. [PPP State Transition Table](#ppp-state-transition-table)
    3. [SS-Server](#ss-server)
    4. [BBR](#bbr)
    5. [Chaos network testing](#chaos-network-testing)
        1. [Tools](#tools)
        2. [Preparing](#preparing)
        3. [Obstructing](#obstructing)
        4. [External accessing](#external-accessing)
    6. [L2TP Server](#l2tp-server)
    7. [Dump Hex Packet](#dump-hex-packet)
3. [GUI explorer](#gui-explorer)
4. [Samba](#samba)
5. [Auth](#auth)
    1. [Sudo without a password](#sudo-without-a-password)
    2. [Mutliple ssh keys](#mutliple-ssh-keys)
    3. [SSH Login](#ssh-login)
6. [Open A Swap](#open-a-swap)
    1. [Try to use swap more](#try-to-use-swap-more)
7. [Videos](#videos)
8. [Archives](#archives)
9. [Shell](#shell)
    1. [String](#string)

<!-- /code_chunk_output -->

# Network

## Static IP

### Modify the interface file

+ `vim /etc/network/interface`

    ```plain text
    auto interface_name
    iface interface_name inet static
    address xxx.xxx.xxx.xxx
    netmask xxx.xxx.xxx.xxx
    gateway xxx.xxxx.xxx.xxx
    dns-nameservers xxx.xxx.xxx.xxx
    ```

+ For ubuntu 18
    + `vim /etc/systemd/resolved.conf`
    + Uncomment the line `#DNS=`
    + And configure your own dns
    + Reboot it

+ For those auto turn to 127.0.0.53
    + `sudo apt install resolvconf`
    + `vim /etc/resolvconf/resolv.conf.d/tail`
    + add `nameserver xxx.xxx.xxx.xxx`

### Restart the internet modular

+ `sudo /etc/init.d/networking restart`

## PPPoE server

### Install PPPoE

+ `sudo apt-cache search pppoe`
+ `sudo apt install pppoe`
+ `pppoe-server -h` to make sure it is installed successfully.

### Configure PPPoE

+ `cd /etc/ppp`
+ `sudo vim options`
    + set **ms-dns** to distribute a valid DNS server to a Microsoft host
    + comment **+pap**, uncomment **-pap** to not use pap for authentication, uncomment **+chap** to use chap for authentication
+ `sudo vim chap-secrets`
    + type in `testing * password *` at the end of the file. Which means create an account with credentials testing/password, for any server name(first star) and any ip(second star).
+ `sudo vim pppoe-server-options` (create one if does not exist)
    + type in

    ```text
    auth
    require-chap
    logfile /var/log/pppd.log
    ```

+ All configuration is done

### Configure ip tables

+ `sudo vim /etc/sysctl.conf`
    + uncomment `net.ipv4.ip_forward=1` to turn on ip forward on this host
    + run `sysctl -p` to take effect

+ `sudo iptables -A POSTROUTING -t nat -s 10.10.10.0/24 -j MASQUERADE`
    + `-s` arguement specifies the network which should be SNAT
    + `-j MASQUERADE` means the sourse ip after SNAT should be this host itself
    + All SNAT should be added to POSTROUTING list while DNAT to PREROUTING list.

### Run PPPoE server

+ `sudo pppoe-server -I wlan0 -L 10.10.10.1 -R 10.10.10.100 -N 100 -S service_name -s -k`
    + `-I` argument specifies the interface bounds to PPPoE server
    + `-L` argument specifies the PPPoE server's IP
    + `-R` argument specifies the distributed IPs
    + `-N` argument specifies the scale of IP pool
    + `-S` argument specifies the service_name for client to connect

### Shutdown the server

+ `killall pppoe-server`

### View the logs

+ `journalctl --boot /usr/bin/pppd --follow`

### PPP State Transition Table

| State  | 0       | 1         | 2         | 3             | 4       | 5        | 6         | 7         | 8         | 9             |
|--------|---------|-----------|-----------|---------------|---------|----------|-----------|-----------|-----------|---------------|
| Events | Initial | Starting  | Closed    | Stopped       | Closing | Stopping | Req-Sent  | Ack-Rcvd  | Ack-Sent  | Opened        |
| Up     | 2       | irc,scr/6 | -         | -             | -       | -        | -         | -         | -         | -             |
| Down   | -       | -         | 0         | tls/1         | 0       | 1        | 1         | 1         | 1         | tld/1         |
| Open   | tls/1   | 1         | irc,scr/6 | 3r            | 5r      | 5r       | 6         | 7         | 8         | 9r            |
| Close  | 0       | tlf/0     | 2         | 2             | 4       | 4        | irc,str/4 | irc,str/4 | irc,str/4 | tld,irc,str/4 |
| TO+    | -       | -         | -         | -             | str/4   | str/5    | scr/6     | scr/6     | scr/8     | -             |
| TO-    | -       | -         | -         | -             | tlf/2   | tlf/3    | tlf/3p    | tlf/3p    | tlf/3p    | -             |
| RCR+   | -       | -         | sta/2     | irc,scr,sca/8 | 4       | 5        | sca/8     | sca,tlu/9 | sca/8     | tld,scr,sca/8 |
| RCR-   | -       | -         | sta/2     | irc,scr,scn/6 | 4       | 5        | scn/6     | scn/7     | scn/6     | tld,scr,scn/6 |
| RCA    | -       | -         | sta/2     | sta/3         | 4       | 5        | irc/7     | scr/6x    | irc,tlu/9 | tld,scr/6x    |
| RCN    | -       | -         | sta/2     | sta/3         | 4       | 5        | irc,scr/6 | scr/6x    | irc,scr/8 | tld,scr/6x    |
| RTR    | -       | -         | sta/2     | sta/3         | sta/4   | sta/5    | sta/6     | sta/6     | sta/6     | tld,zrc,sta/5 |
| RTA    | -       | -         | 2         | 3             | tlf/2   | tlf/3    | 6         | 6         | 8         | tld,scr/6     |
| RUC    | -       | -         | scj/2     | scj/3         | scj/4   | scj/5    | scj/6     | scj/7     | scj/8     | scj/9         |
| RXJ+   | -       | -         | 2         | 3             | 4       | 5        | 6         | 6         | 8         | 9             |
| RXJ-   | -       | -         | tlf/2     | tlf/3         | tlf/2   | tlf/3    | tlf/3     | tlf/3     | tlf/3     | tld,irc,str/5 |
| RXR    | -       | -         | 2         | 3             | 4       | 5        | 6         | 7         | 8         | ser/9         |

## SS-Server

+ [Refer](https://github.com/shadowsocks/shadowsocks-rust)

## BBR

+ Modify the env:

    ```bash
    echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
    echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
    ```

+ Make it effective: `sysctl -p`

+ To see if it works:

    ```bash
    # sysctl net.ipv4.tcp_available_congestion_control
    net.ipv4.tcp_available_congestion_control = bbr cubic reno

    # lsmod | grep bbr
    tcp_bbr                20480  1
    ```

## Chaos network testing

### Tools

+ [pumba](https://github.com/alexei-led/pumba)(only works on docker traffic)

### Preparing

1. run a Linux docker:
    + `docker run --rm --privileged -it ubuntu bash`
    + the docker0 ip: 172.17.0.1
    + the docker's ip: 172.17.0.3
1. turn on ip forward:
    + Temporarily: `echo 1 > /proc/sys/net/ipv4/ip_forward`
    + Permanently: see [PPPOE Server - Configure ip tables](#configure-ip-tables)
1. Add a fake ip for routing (e.g. 10.103.1.178):
    + `route add 10.103.1.178/32 gw 172.17.0.3`
1. Add DNAT and SNAT in docker:(we are going to connect to 10.103.229.178)
    + d-nat: `iptables -t nat -A PREROUTING -d 10.103.1.178 -j DNAT --to-destination 10.103.229.178`
    + s-nat: `iptables -A POSTROUTING -t nat -s 172.17.0.1/32 -j MASQUERADE`

### Obstructing

+ On host, run this command:
    `sudo pumba --interval 20s netem  --duration 15s --tc-image gaiadocker/iproute2 delay --distribution normal --time 1000 --jitter 300 loss --percent 80 --correlation 0 duplicate --percent 80 --correlation 0  corrupt --percent 50 --correlation 0 (docker_name)`

### External accessing

+ if we are using another host, and we wants to use this docker as a route:
    + this host ip: 10.103.14.253
    + the ohter host ip: 10.103.14.149
    1. add route rules on the other host: `route add 10.103.1.178/32 gw 10.103.14.253`
    1. Add forwarding rule on this host: `sudo iptables -A FORWARD -t filter -s 10.103.14.149 -i eno1 -o docker0 -j ACCEPT`
    1. Add s-nat on this host: `sudo iptables -A POSTROUTING -t nat -s 10.103.14.149 -j MASQUERADE`

## L2TP Server

+ install the required app: `apt install xl2tpd`
+ backup the default config: `mv /etc/xl2tpd/xl2tpd.conf /etc/xl2tpd/xl2tpd.conf.bak`
+ edit our config: `vim /etc/xl2tpd/xl2tpd.conf`

```Text
[global]
ipsec saref = no

[lns default]
ip range = 100.0.0.128-100.0.0.255
local ip = 100.0.0.10
require chap = yes
require authentication = yes
ppp debug = yes
pppoptfile =/etc/ppp/options.xl2tpd
length bit = yes
```

+ config auth info and DNS: `vim /etc/ppp/options.xl2tpd`

```Text
require-chap #or pap
ms-dns 10.102.1.60
lcp-echo-interval 10
lcp-echo-failure 3
auth
```

+ add user: see [How PPPoE does](#configure-pppoe)

+ reboot, start the server: `/etc/init.d/xl2tpd start`

+ add snat: `iptables -t nat -A POSTROUTING -s 100.0.0.128/25 -j MASQUERADE`

## Dump Hex Packet

+ `sed s/[[:space:]]//g [hexfile] |  xxd -r -p - | od -Ax -tx1 | text2pcap -l 101 -o hex - - | tshark -r -`

+ `sed s/[[:space:]]//g - |  xxd -r -p - | od -Ax -tx1 | text2pcap -l 101 -o hex - - | tshark -r -`

# GUI explorer

+ `nautilus .`

# Samba

+ `sudo smbpasswd -a my_user_name`
    + Add a samba user with the same name of my ubuntu user

+ Map the HOME directory
    + `sudo vim /etc/samba/smb.conf`
    + Navigate to line 190
    + uncomment corresponding lines.

+ `sudo services smbd restart`

# Auth

## Sudo without a password

+ try `visudo` and add line `username ALL=(ALL) NOPASSWD:ALL` at the end

## Mutliple ssh keys

+ Method one
    + generate ssh keys: `ssh-keygen -t rsa -C "xxx@xxx.com"`
        + First input the file name, for default, it is id_rsa
        + Then input the password to use this private key, the pwd can be left blank.
    + `ssh-agent bash`
    + `ssh-add private_key_file_name`
    + There will be hint:
    > Identity add: id_rsa

+ Method two

    + `vim ~/.ssh/config`

    ```plain text
    Host xxx.com
    HostName xxx.com
    User username
    IdentityFile ~/.ssh/private_key_file_name
    ```

    + For those do not have a domain name

    ```plain text
    Host alias
    HostName ip
    Port 22(for most)
    User username
    IdentityFile ~/.ssh/private_key_file_name
    PreferredAuthentications publickey(can be "publickey", "password", or "publickey, password")
    ```

+ Test
    + `ssh -T xxx@xxx.com`

## SSH Login

+ on client:
    1. ssh-keygen, see [Mutliple ssh keys](#mutliple-ssh-keys)
    1. `ssh-copy-id user@server` or `cat ~/.ssh/id_rsa.pub | ssh user@server "cat >> ~/.ssh/authorized_keys"`

+ on server:
    1. `ps -e | grep ssh`
    1. `apt-get install openssh-client`
    1. `apt-get install openssh-server`
    1. `service ssh start` or `/etc/init.d/ssh start`
    1. `service ssh stop` or `/etc/init.d/ssh stop`
    1. use the command before if needed.

+ add autorized_keys
    + `ssh-copy-id user@ip`
    + `sudo vim /etc/ssh/sshd_config` and uncomment line 40(AuthorizedKeysFile     .ssh/authorized_keys)
    + For SELinux only:
        + Plugin sshd_root (91.4 confidence) suggests:

        > If you want to allow sshd to have read access on the
        > authorized_keys file Then you must fix the labels. Do:
        > sbin/restorecon -Rv /root/.ssh

        + Plugin catchall (9.59 confidence) suggests:

        > If you believe that sshd should be allowed read
        > access on the authorized_keys file by default.
        > Then you should report this as a bug. You can
        > generate a local policy module to allow this
        > access. Do allow this access for now by executing:
        > \$ grep sshd /var/log/audit/audit.log | audit2allow -M mypol
        > \$ semodule -i mypol.pp
    + For those `Authentication refused: bad ownership or modes for directory /home/user`
        + The directory `/home/user` needs to be 755 or 700
        + The directory `/home/user/.ssh` needs to be 755 or 700
        + The file `/home/user/.ssh/authorized_keys` needs to be 644 or 600

# Open A Swap

```bash
ip-172-25-1-10 sonicos # df -h /
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p9   63G   16G   44G  27% /

ip-172-25-1-10 sonicos # sudo fallocate -l 10G /swapfile

ip-172-25-1-10 sonicos # sudo chmod 600 /swapfile

ip-172-25-1-10 sonicos # sudo mkswap /swapfile
Setting up swapspace version 1, size = 10 GiB (10737414144 bytes)
no label, UUID=abeba46f-9bf2-4861-80eb-e07bf88ad6fc

ip-172-25-1-10 sonicos # sudo swapon /swapfile

ip-172-25-1-10 sonicos # free -h
             total       used       free     shared    buffers     cached
Mem:          7.5G       7.3G       118M        16M       1.6M        76M
-/+ buffers/cache:       7.3G       196M
Swap:           9G        14M         9G
```

+ Make the Swap File Permanent
    1. Our recent changes have enabled the swap file for the current session. However, if we reboot, the server will not retain the swap settings automatically. We can change this by adding the swap file to our /etc/fstab file.
    1. Back up the /etc/fstab file in case anything goes wrong: see command 2
    1. You can add the swap file information to the end of your /etc/fstab file by typing: see command 3

    ```bash
    comm 2: sudo cp /etc/fstab /etc/fstab.bak

    comm 3: echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
    ```

## Try to use swap more

+ `sudo sh -c " echo 100 > /proc/sys/vm/swappiness "`

# Videos

+ extract frames using ffmpeg:
    1. `for i in {start..end} ; do ffmpeg -accurate_seek -ss $i -i input.mp4 -frames:v 1 period_down_$i.bmp ; done`
        + the `start` and `end` should be the seconds or the unix time format (`HOURS:MM:SS.MILLISECONDS`) of the whole video

# Archives

+ Extracting special file:
    + Confirm the path to the file: `tar tzvf ~/../backup/my_backup@2020-07+05.tgz | grep commented`
    + Extracting: `tar xzvf ~/../backup/my_backup@2020-07+05.tgz /home/jiaxu/fstack/commented`

# Shell

## String

```plain
#*_：     从左边开始，去第一个符号“_”左边的所有字符                                        *代表要删除的字符
% _*：   从右边开始，去掉第一个符号“_”右边的所有字符
##*_：   从右边开始，去掉第一个符号“_”左边的所有字符
%%_*： 从左边开始，去掉第一个符号“_”右边的所有字符
```
