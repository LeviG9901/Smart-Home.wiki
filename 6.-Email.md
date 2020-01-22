# E-mail telepítése
Az E-mail-t a riasztásnál a Raspberry MSMTP segítségével küldi.
Következő link segítségével telepítettük és konfiguráltuk:
<br>https://tinyurl.com/qwdcdkq</br>
**<br>Telepítése:</br>**
<br>1. `sudo apt-get update`</br>
<br>2. `sudo apt-get install msmtp ca-certificates`</br>
**<br>Konfigurálása:</br>**
<br>1. `cd /etc`</br>
<br>2. `sudo touch msmtprc`</br>
<br>3. `sudo nano msmtprc`</br>
**<br>Bemásoltam az msmtprc fájlba a következőket:</br>**
<br>`account default`</br>
<br>`host smtp.gmail.com`</br>
<br>`port 587`</br>
<br>`logfile /tmp/msmtp.log`</br>
<br>`tls on`</br>
<br>`tls_starttls on`</br>
<br>`tls_trust_file /etc/ssl/certs/ca-certificates.crt`</br>
<br>`auth login`</br>
<br>`user username@gmail.com`</br>
<br>`password thepassword`</br>
<br>`from First Last Name`</br>
<br>`account account2`</br>
**<br>Majd leteszteltem a következő képpen a terminalba beírva ezt a kódot:</br>**
<br>`echo -e "Subject: Test Mail\r\n\r\nThis is a test mail" |msmtp --debug --from=default -t gvardian.levente@gmail.com`</br>
**<br>A riasztáskor az e-mail küldés a következő kód alapján történik:</br>**
<br>https://github.com/LeviG9901/Smart-Home/blob/master/test%20code/email.py</br>