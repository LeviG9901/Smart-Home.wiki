# Webszerver (Apache, PHP) és a MYSQL telepítése

1. Webszervnek az Apache webserver-t telepítettük az alábi link segítségével:
https://tinyurl.com/wofzesb
2. Elsőként beírtuk a terminalba a következő parancsokat:
* `sudo apt update`
* `sudo apt install apache2 -y`
3. Majd leteszteltük, hogy működik-e:
* `http://localhost/`
4. Utána feltelepítettük a PHP-t:
* `sudo apt install php libapache2-mod-php -y`
5. Kitöröltük az index.html file-t:
* `sudo rm index.html`
6. Elkészítettük a php file-t:
* `sudo leafpad index.php`
7. Leteszteltük, hogy beleírtunk:
* `<?php echo "hello world"; ?>`
8. Ezután elindítottuk a böngészőt és rámentünk megint:
* `http://localhost/`
9. Majd következett a MYSQL telepítése az alábbi link segítségével:
<br>https://tinyurl.com/ybxefgq9</br>
10. Feltelepítettük a MYSQL mariadb server-t:
* `sudo apt install mariadb-server php-mysql`
11. Kipróbáltuk, hogy működik-e rendesen:
* `sudo mysql --user=root`
12. Módosítottuk a root felhasználó jelszavát MYSQL-ben:
* `DROP USER 'root'@'localhost';`
* `CREATE USER 'root'@'localhost' IDENTIFIED BY 'password';`
* `GRANT ALL PRIVILEGES ON *.* TO 'root'@'localhost' WITH GRANT OPTION;`
13. Feltelepítettük a PHPMYADMIN-t is:
* `sudo apt install phpmyadmin`
14. Engedélyeztük a mysqli bővítményt is:
* `sudo phpenmod mysqli`
15. Újraindítottuk az apache server-t:
* `sudo /etc/init.d/apache2 restart`
16. Leteszteltük, hogy működik-e a PHPMYADMIN:
* `http://127.0.0.1/phpmyadmin`
17. Majd létrehoztunk egy adatbázist.
18. Az adatbázison belül létrehoztunk két táblát ezen a néven:
* test2
* move
