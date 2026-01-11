# Objectif
Nous allons monitorer nos 2 machines Windows server grâce à LibreNMS. Pour faire cela on va commencer par mettre en place un serveur LibreNMS puis on va activer SNMP sur les 2 machines qu'on veut monitorer pour ensuite les ajouter sur la page web de LibreNMS qui permet des les monitorer.

# Installation et configuration de LibreNMS
- Tout d'abord nous installons une nouvelle VM debian (voir TP1 pour cette étape).

- Docker va nous permettre de lancer tout ce dont on a besoin d'un coup. Pour ce faire en commence par installer Docker : 

```
apt-get update  
apt-get install ca-certificates curl  
install -m 0755 -d /etc/apt/keyrings  
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc  
chmod a+r /etc/apt/keyrings/docker.asc  
echo \  
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \  
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \  
  tee /etc/apt/sources.list.d/docker.list > /dev/null  
apt-get update  
```

- Pour vérifier que Docker fonctionne on peut faire docker run hello-world

<details>
<summary>Images</summary>
<img width="1094" height="679" alt="image" src="https://github.com/user-attachments/assets/af13015a-d37d-434f-bafb-29f2f6e1383d" />
</details>

- Puis dans `/opt/librenms/docker-master/examples/compose/compose.yml` on y colle cette config (attentions aux mots de passes)

<details>
<summary>Config</summary>

```
version: "3.8"
 
services:
  db:
    image: mariadb:10
    container_name: librenms_db
    command:
      - "mysqld"
      - "--innodb-file-per-table=1"
      - "--lower-case-table-names=0"
      - "--character-set-server=utf8mb4"
      - "--collation-server=utf8mb4_unicode_ci"
    volumes:
      - "./db:/var/lib/mysql"
    environment:
      - TZ=Europe/Paris
      - MYSQL_ROOT_PASSWORD=!admin1234
      - MYSQL_DATABASE=librenms
      - MYSQL_USER=librenms
      - MYSQL_PASSWORD=!admin1234
    restart: always
 
  redis:
    image: redis:7.2-alpine
    container_name: librenms_redis
    environment:
      - TZ=Europe/Paris
    restart: always
 
  msmtpd:
    image: crazymax/msmtpd:latest
    container_name: librenms_msmtpd
    environment:
      - MSMTP_HOST=smtp.example.com
      - MSMTP_PORT=587
      - MSMTP_USER=user@example.com
      - MSMTP_PASSWORD=!admin1234
      - MSMTP_TLS=on
    restart: always
 
  librenms:
    image: librenms/librenms:latest
    container_name: librenms
    hostname: librenms
    cap_add:
      - NET_ADMIN
      - NET_RAW
    ports:
      - "8000:8000"
    depends_on:
      - db
      - redis
      - msmtpd
    volumes:
      - "./librenms:/data"
    environment:
      - TZ=Europe/Paris
      - PUID=1000
      - PGID=1000
      - DB_HOST=db
      - DB_NAME=librenms
      - DB_USER=librenms
      - DB_PASSWORD=!admin1234
      - DB_TIMEOUT=60
    restart: always
 
  dispatcher:
    image: librenms/librenms:latest
    container_name: librenms_dispatcher
    hostname: librenms-dispatcher
    cap_add:
      - NET_ADMIN
      - NET_RAW
    depends_on:
      - librenms
      - redis
    volumes:
      - "./librenms:/data"
    environment:
      - TZ=Europe/Paris
      - PUID=1000
      - PGID=1000
      - DB_HOST=db
      - DB_NAME=librenms
      - DB_USER=librenms
      - DB_PASSWORD=!admin1234
      - DB_TIMEOUT=60
      - REDIS_HOST=redis
      - DISPATCHER_NODE_ID=dispatcher1
      - SIDECAR_DISPATCHER=1
    restart: always
 
  syslogng:
    image: librenms/librenms:latest
    container_name: librenms_syslogng
    hostname: librenms-syslogng
    cap_add:
      - NET_ADMIN
      - NET_RAW
    depends_on:
      - librenms
      - redis
    ports:
      - "514:514/tcp"
      - "514:514/udp"
    volumes:
      - "./librenms:/data"
    environment:
      - TZ=Europe/Paris
      - PUID=1000
      - PGID=1000
      - DB_HOST=db
      - DB_NAME=librenms
      - DB_USER=librenms
      - DB_PASSWORD=!admin1234
      - DB_TIMEOUT=60
      - SIDECAR_SYSLOGNG=1
    restart: always
 
  snmptrapd:
    image: librenms/librenms:latest
    container_name: librenms_snmptrapd
    hostname: librenms-snmptrapd
    cap_add:
      - NET_ADMIN
      - NET_RAW
    depends_on:
      - librenms
      - redis
    ports:
      - "162:162/tcp"
      - "162:162/udp"
    volumes:
      - "./librenms:/data"
    environment:
      - TZ=Europe/Paris
      - PUID=1000
      - PGID=1000
      - DB_HOST=db
      - DB_NAME=librenms
      - DB_USER=librenms
      - DB_PASSWORD=!admin1234
      - DB_TIMEOUT=60
      - SIDECAR_SNMPTRAPD=1
    restart: always
```

</details>

- Puis on lance le tout grâce à `docker compose up`

<details>
<summary>Images</summary>
<img width="970" height="537" alt="image" src="https://github.com/user-attachments/assets/6d344018-74c1-457d-b479-18d0712e2b49" />
<img width="965" height="541" alt="image" src="https://github.com/user-attachments/assets/d627a084-6c17-41e3-a272-23c2afcc7570" />
</details>

- Ensuite on se connecte à LibreNMS via `http://10.42.1.11:8000` et on finis l'installation 

<details>
<summary>Images</summary>
<img width="1099" height="689" alt="image" src="https://github.com/user-attachments/assets/792cdd3b-56f1-41aa-b768-a45aebb44cf8" />
</details>

- On créer un compte admin

<details>
<summary>Images</summary>
<img width="1097" height="692" alt="image" src="https://github.com/user-attachments/assets/ab29e1ec-c4a2-4ded-afce-380365dce443" />
</details>


# Ajout des machines au monitoring LibreNMS
Nous allons utiliser SNMP sur les machines Windows pour les lier à notre server LibreNMS pour faire du monitoring dessus. C'est moins intuitif à faire que sur linux donc voici les étapes.

- Sur la machine qu'on veut monitorer (ici Clinet1), on ajoute SNMP

<details>
<summary>Images</summary>
<img width="914" height="688" alt="image" src="https://github.com/user-attachments/assets/3ce700ee-0cef-4f9e-bdb6-6d719a1ee47e" />
</details>

- Puis sur powershell on fait ces 2 commandes :

<details>
<summary>Commandes</summary>

```
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\ValidCommunities" -Name "public" -PropertyType DWORD -Value 4 -Force 1
```

```
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\PermittedManagers" -Name "1" -PropertyType String -Value "10.42.1.11" -Force
```

</details>

- Puis on fait `win + r` et on tape `services.msc` puis on cherche `SNMP Service` et `SNMP Trap` et on va dans properties puis on mets `automatic` puis on fait click droit restart sur les 2.

<details>
<summary>Images</summary>
<img width="909" height="687" alt="image" src="https://github.com/user-attachments/assets/031bd172-6c7e-4a9f-92a6-de1986e3d69a" />
</details>

- On retourne sur la machine LibreNMS et on fait `add device`

<details>
<summary>Images</summary>
<img width="1089" height="676" alt="image" src="https://github.com/user-attachments/assets/bcbd7f01-f503-40d7-ae6a-d7a1030d722c" />
</details>

- On renseigne simplement l'IP de la machine que l'on veut monitorer et on ajoute.

<details>
<summary>Images</summary>
<img width="1100" height="695" alt="image" src="https://github.com/user-attachments/assets/0c51f94e-668b-44c8-987b-aa21237bd1d9" />
</details>

- Et voilà notre machine est ajoutée.

<details>
<summary>Images</summary>
<img width="1101" height="691" alt="image" src="https://github.com/user-attachments/assets/a6b11eb7-6dad-4b44-9fb6-c802c487b712" />
</details>

- On répète l'opération pour notre 2eme machine (DC1) et voilà nous avons accès à tout le monitoring de nos machines !

<details>
<summary>Images</summary>
<img width="1099" height="693" alt="image" src="https://github.com/user-attachments/assets/83937b43-2891-4e90-aa0b-bbe3b8b60d0e" />
<img width="1099" height="681" alt="image" src="https://github.com/user-attachments/assets/3db20f8e-f4ab-4b18-a549-8f2d9e36cd67" />
</details>

