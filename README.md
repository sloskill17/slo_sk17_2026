# SloveniaSkills 2027 - Web development

## Ubuntu environment

### Environment setup

```bash
git clone --recurse-submodules https://github.com/sloskill17/slo_sk17_2026.git
cd slo_sk17_2026
./linux-setup.sh
# Follow the instructions
# Use interactive prompt to setup the database
# Use interactive prompt to setup phpMyAdmin
```

### Database

Run the database by using following commands:

```bash
sudo systemctl enable mariadb
sudo systemctl start mariadb
```

Database can be accessed [http://localhost/phpmyadmin](http://localhost/phpmyadmin) if apache2 is also running.

### NodeJS

NodeJS app is also inside the repostiory:

```bash
cd slo_sk17_2026/node

npm start
```

### PHP

Run Apache2 web server:

```bash
sudo systemctl enable apache2
sudo systemctl start apache2
```
Webpage is accessible at [http://localhost](http://localhost). Webroot folder is `/var/www/html`.

## Docker envoironment

### Database

Spin-up the database with `sudo docker compose -f mariadb.yaml up` (if you are in the root folder of the repo, else use *cd* or fix compose file path accordingly). You can connect to database using MySQLWorkbench or DbBeaver via port 3306 ali or via web browser using phpMyAdmin, which is accessible at [http://localhost:3307](http://localhost:3307).

### NodeJS

Edit source code inside `node/src`.

Run web server:

```bash
cd node
sudo docker-compose up
```

### PHP

Edit source code inside `php/webroot`.

Run web server:

```bash
cd node
sudo docker-compose up
```
