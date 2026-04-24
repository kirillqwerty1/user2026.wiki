
роутер

cat /etc/net/ifaces/enp7s1/options

Вывод должен содержать:

BOOTPROTO=dhcp

TYPE=eth

apt-get update

apt-get install nftables

mkdir /etc/net/ifaces/enp7s2/

mkdir /etc/net/ifaces/enp7s3/

echo 'TYPE=eth' | tee /etc/net/ifaces/enp7s{2,3}/options

vim /etc/net/ifaces/enp7s2/ipv4address  > 172.16.1.1/28

vim /etc/net/ifaces/enp7s3/ipv4address  > 172.16.2.1/28

cat <<EOF> /etc/nftables/nftables.nft

#!/usr/sbin/nft -f

flush ruleset

table ip nat {

chain postrouting {

type nat hook postrouting priority arcnat;

oifname "enp7s1" masquerade

 }

}

systemctl enable --now nftables

vim /etc/net/sysctl.conf  >  net.ipv4.ip_forward = 1

systemctl restart network

проверка

iptables –t nat –n –v –L