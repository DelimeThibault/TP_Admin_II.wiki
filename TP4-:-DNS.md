# TP4 : DNS

**Nom de domaine : l1-11.ephec-ti.be**

### named.conf

```
options {
  directory "/var/cache/bind";
  // version statement for security to avoid hacking known weaknesses
  // if the real version number is revealed
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l1-11.ephec-ti.be." {
  type master;
  file "/etc/bind/l1-11.ephec-ti.be.zone";
  allow-transfer {
    none;
  };
};
```

### l1-11.ephec-ti.be.zone
```
$TTL    86400
@               IN      SOA     ns.l1-11.ephec-ti.be. admin.l1-11.ephec-ti.be. (
                                2023041701      ; serial number
                                14400              ; refresh
                                3600            ; retry
                                604800          ; expire
                                86400           ; minimum TTL
                                )
l1-11.ephec-ti.be.	IN      NS      ns.l1-11.ephec-ti.be.
ns.l1-11.ephec-ti.be.	IN      A       54.37.14.39
ns			IN      A       54.37.14.39
www			IN	A	54.37.14.39
```

### Dockerfile

```Dockerfile
FROM internetsystemsconsortium/bind9:9.18

EXPOSE 53/tcp
EXPOSE 53/udp

CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```

### docker-compose.yaml

Nous passons directement par un docker-compose afin de tout réunir dans un seul et même fichier.

```docker-compose.yaml
services:
  dns:
    build: ./bind
    container_name: dns
    restart: unless-stopped
    ports:
      - "53:53/tcp"
      - "53:53/udp"
    volumes:
      - "./bind/data/:/etc/bind/:rw"
    networks:
      dmz:
        ipv4_address: 10.0.0.2
networks:
  dmz:
    name: dmz
    ipam:
      driver: default
      config:
        - subnet: 10.0.0.0/24
          gateway: 10.0.0.1
```

### Ressources Record
Comme mentionné dans le fichier de zone, nos RR envoyé à la zone parente sont :

```
l1-11.ephec-ti.be.	IN      NS      ns.l1-11.ephec-ti.be.
ns.l1-11.ephec-ti.be.	IN      A       54.37.14.39 
```

