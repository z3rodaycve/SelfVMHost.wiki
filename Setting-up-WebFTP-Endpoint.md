To setup WebFTP endpoint you can use any WebFTP client of your choice.<br>
In this guide, we'll be using **Monsta FTP Lite** (free version of Monsta FTP).<br><br>
Follow these steps:
1. Install **LAMP Stack** (or simply install apache + mariadb/mysql + php)
2. Download and install Monsta FTP Lite version (https://www.monstaftp.com/download) and extract downloaded archive into your Apache web root `/var/www/html`

3. _(OPTIONAL)_ If you experience connection issues connecting to SelfVMHost services, open `/var/www/html/settings/config.php` and change these settings above:
```
$configCurlFTPSBackendEnabled = false;
$configFtpsVerifyCertificate = false;
```
> Disabling FTPS certificate verification reduces connection security. Use this only as a temporary solution - normally you might want to use global server certificate configuration instead.

4. Once installation is complete, open SelfVMHost admin panel and change the WebFTP endpoint to **http://YOUR_SERVER_IP/** (or you can use Cloudflare Tunnel to forward it to a domain; like webftp.domain.com)