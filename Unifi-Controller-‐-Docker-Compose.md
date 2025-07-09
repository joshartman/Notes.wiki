# Install Unifi controller on docker using compose

Unifi controller using docker compose with an external mongodb database.

Create two folders:

```
controller
mongo
```

It also need a virtual network within the docker system:
```
docker network create unifi-net
```

## MongoDB files
These files are all under the "mongo" directory.

docker-compose.yml:
```
services:

  unifi-db:
    image: docker.io/mongo:8.0.10
    container_name: unifi-db
    env_file:
      - mongo.env
    volumes:
      - db:/data/db
      - configdb:/data/configdb
      - /home/jos/Dockers/unifi/mongo/init-mongo.sh:/docker-entrypoint-initdb.d/init-mongo.sh:ro
    networks:
      unifi:
    restart: unless-stopped

volumes:
  configdb:
  db:
  
networks:
  unifi:
    name: unifi-net
    external: true
```

init-mongo.sh:
```
#!/bin/bash

if which mongosh > /dev/null 2>&1; then
  mongo_init_bin='mongosh'
else
  mongo_init_bin='mongo'
fi
"${mongo_init_bin}" <<EOF
use ${MONGO_AUTHSOURCE}
db.auth("${MONGO_INITDB_ROOT_USERNAME}", "${MONGO_INITDB_ROOT_PASSWORD}")
db.createUser({
  user: "${MONGO_USER}",
  pwd: "${MONGO_PASS}",
  roles: [
    { db: "${MONGO_DBNAME}", role: "dbOwner" },
    { db: "${MONGO_DBNAME}_stat", role: "dbOwner" },
    { db: "${MONGO_DBNAME}_audit", role: "dbOwner" }
  ]
})
EOF
```

mongo.env:
```
MONGO_INITDB_ROOT_USERNAME=root
MONGO_INITDB_ROOT_PASSWORD=<strong password for root>
MONGO_USER=unifi
MONGO_PASS=<strong password for unifi>
MONGO_DBNAME=unifi
MONGO_AUTHSOURCE=admin
```


## Unifi Controller files
These files are all under the "controller" directory:

docker-compose.yml:
```
services:

  unifi-network-application:
    image: lscr.io/linuxserver/unifi-network-application:latest
    container_name: unifi-network-application
    env_file:
      - controller.env
    volumes:
      - config:/config
    ports:
#      - 8443:8443
      - 3478:3478/udp
#      - 10001:10001/udp
      - 8080:8080
#      - 1900:1900/udp #optional
#      - 8843:8843 #optional
#      - 8880:8880 #optional
#      - 6789:6789 #optional
#      - 5514:5514/udp #optional
    networks:
      unifi:
    restart: unless-stopped

volumes:
  config:

networks:
  unifi:
    name: unifi-net
    external: true
```

controller.env:
```
PUID=1000
PGID=1000
TZ=Etc/UTC
MONGO_USER=unifi
MONGO_PASS=<strong password for mongo unifi user>
MONGO_HOST=unifi-db
MONGO_PORT=27017
MONGO_DBNAME=unifi
MONGO_AUTHSOURCE=admin
MEM_LIMIT=1024 #optional
MEM_STARTUP=1024 #optional
MONGO_TLS= #optional
VIRTUAL_HOST=unifi.example.com
VIRTUAL_PORT=8443
VIRTUAL_PROTO=https
LETSENCRYPT_HOST=unifi.example.com
LETSENCRYPT_EMAIL=unifi@example.com
```
