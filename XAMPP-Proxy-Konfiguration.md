## Proxy Konfiguration für Frontend und Backend
Damit die Anfragen vom Frontend an das Backend funktionieren, müssen beide unter der gleichen Domain/Adresse erreichbar sein.
Da aber beide auf unterschiedlichen Ports laufen, muss ein Proxy für das Backend genutzt werden.

Folgende Konfiguration ist für XAMPP notwendig:
### Datei "C:\xampp\apache\conf\extra\httpd-vhosts.conf"
```
NameVirtualHost einkommentieren und Port anpassen: NameVirtualHost *:8080
```

Folgende VirtualHost-Config verwenden:

```
<VirtualHost *:8080>
    ServerAdmin webmaster@dummy-host.example.com
    DocumentRoot "C:/xampp/htdocs/kickvinwl"
	ProxyPass /backend http://localhost:9813
	ProxyPassReverse /backend http://localhost:9813
</VirtualHost>
```

### Datei "C:\xampp\apache\conf\httpd.conf"
LoadModule slotmem_shm_module modules/mod_slotmem_shm.so
und
LoadModule watchdog_module modules/mod_watchdog.so
einkommentieren

Alle LoadModules mit mod_proxy einkommentieren