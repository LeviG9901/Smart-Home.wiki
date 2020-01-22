# Webszerver (Apache, PHP) és a MYSQL telepítése

<p>1. Webszervnek az Apache webserver-t telepítettük az alábi link segítségével:
https://tinyurl.com/wofzesb
2. Elsőként beírtuk a terminalba a következő parancsokat:
* `sudo apt update`
* `sudo apt install apache2 -y`
3. Majd leteszteltük, hogy működik-e:
* `http://localhost/`</p>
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
https://tinyurl.com/ybxefgq9
