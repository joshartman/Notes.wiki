# Install Unifi controller on docker using compose

Unifi controller using docker compose with an external mongodb database.

Create two folders:

```
controller
mongo
```

## MongoDB files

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
