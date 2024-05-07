# NoSql y DockerCompose
En esta práctica se llevo a cabo la descarga de herramientas como docker compose, docker y couchdb, haciendo las respectivas configuraciones para cada una de las herramientas. Todo el proceso se llevó a cabo mediante comandos de consola. Adjunto enlaces que sirvan de referencia para la instalación de las herramientas.
###Docker
[Enlace de instalación de docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04)

### CouchDb
[Enlace de instalación de couchDb](https://vegastack.com/tutorials/how-to-install-couchdb-on-ubuntu-22-04/)

Después de haber instalado las herramientas, clonamos el repositorio para luego cargar la data en local y en el docker compose. Adjunto los comandos más importantes para la realización de la práctica junto a lo que realizan.

## CouchDb comandos

**Ver status de couch db en local: ** ``` sudo service couchdb status ```

**Levantar couch db en local: ** ``` sudo service couchdb start ```

**Detener couch db en local: ** ``` sudo service couchdb stop ```


##Docker-Compose comandos

**Ver status de couch db en docker-compose: ** ``` docker-compose status ```

**Desplegar couch db en docker-compose: ** ``` docker-compose up -d ```

**Iniciar couch db en docker-compose: ** ``` docker-compose start ```

**Parar couch db en docker-compose: ** ``` docker-compose stop ```

##Docker-Compose
