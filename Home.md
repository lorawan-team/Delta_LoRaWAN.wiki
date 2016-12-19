
Welkom bij het Delta LoRaWAN project!

Vóór dat je kan beginnen, moeten de volgende stappen uitgevoerd worden

## API voorbereiden (eenmalig)

**1:** Als je die nog niet heb, github account aanmaken

**2:** geef je github account naam door aan Leander Molegraaf, Jesse Labruyere, Mark Dingemanse, Jesse Splunder of Thomas van der Wege zodat je toegevoegd kan worden aan de github groep.

**3:** Terwijl je op het bovenstaande wacht kan je alvast verder gaan. Uitchecken kan ook zonder lid te zijn van de github groep. Check de volgende repositories uit naar een aparte folder:

* Delta_LoRaWAN (de API)
* Delta_Secure
* Delta_verification
* Conduit-C-Server & Conduit-NodeJS-Server (alleen als je aan de LoRaWAN gateway gaat werken)
* Delta_Client

**4:** Installeer Homestead. https://laravel.com/docs/5.3/homestead

**5:** Configureer homestead zodat er 1 entry is voor elk project waar je mee gaat werken. Hier is een voorbeeld homestead.YAML
```
---
ip: "192.168.10.10"
memory: 1024
cpus: 1
hostname: delta-lorawan
name: delta-lorawan
provider: virtualbox

authorize: ~/.ssh/id_rsa.pub

keys:
            - ~/.ssh/id_rsa

folders:
    - map: /data/Projects/Delta_LoRaWAN #<Zet dit naar de directory waar je de repos uitgecheckt hebt
      to: /home/vagrant/Delta
- map: /data/Projects/phpMyAdmin #<optioneel, moet je wel zelf installeren
      to: /home/vagrant/phpMyAdmin
    - map: /data/Projects/Delta_Client
      to: /home/vagrant/DeltaClient
    - map: /data/Projects/Delta_Secure
      to: /home/vagrant/DeltaSecure

sites:
    - map: delta.dev
      to: /home/vagrant/Delta/public
    - map: phpmyadmin.dev
      to: /home/vagrant/phpMyAdmin
    - map: deltaclient.dev
      to: /home/vagrant/DeltaClient/public
    - map: deltasecure.dev
      to: /home/vagrant/DeltaSecure/public

databases:
    - homestead
---
```
**6:** pas je hosts file aan zodat de .dev urls (delta.dev, deltaclient.dev, etc) verwijzen naar het ip adres dat je bovenaan gekozen heb (in mijn voorbeeld dus 192.168.10.10). http://www.howtogeek.com/howto/27350/beginner-geek-how-to-edit-your-hosts-file/

Voorbeeld hosts file (van een linux machine, is praktisch hetzelfde in windows):
```
#
# /etc/hosts: static lookup table for host names
#

#<ip-address>	<hostname.domain.org>	<hostname>
127.0.0.1	localhost.localdomain	archbang bfb
::1		localhost.localdomain	localhost bfb
192.168.10.10	delta.dev
192.168.10.10   phpmyadmin.dev
192.168.10.10   deltaclient.dev
192.168.10.10   deltasecure.dev

# End of file
```
**7:** start de homestead machine op (“homestead up” in de terminal). Als die klaar is, browse naar delta.dev of delta.dev:8000 in je browser. Als je een laravel pagina krijgt (waarschijnlijk een error) is alles goed, als je een 404 krijgt moet je wellicht je computer opnieuw opstarten.

**8:** SSH in de virtuele machine van homestead (“homestead ssh”) en cd naar de directory van de main API (in dit voorbeeld “Delta”). Kopieer de file .env.example naar .env in dezelfde directory (“cp .env.example .env”)

**9:** Pas je .env file aan door middel van vim (“vim .env”): APP_ENV moet verwijzen naar je eerder ingestelde URL voor de API zelf, met http:// ervoor. Typen van text kan door eerst op a te drukken, en stopt wanneer je op esc drukt. Type :wq in om op te slaan en vim af te sluiten.

**10:** genereer een API key voor laravel (“php artisan key:generate”)

**11:** voer de meegeleverde refresh.sh uit met als command API (“./refresh.sh API”). Dit voert composer update uit (dependency management, dit duurt ff), voert laravel’s optimizer uit, en creëert databases voor je op basis van de migrations in Delta_Service (een dependency)

**12:** (optioneel) als je testdata wilt hebben, voer dan de seeds uit (‘php artisan db:seed’)

**Note:** Delta_service is een aparte repository waar de database models en repositories staan. Deze wordt als dependency gedownload. Het is handiger om direct in de dependency map te werken dan een aparte repository, omdat je de wijzigingen dan kan testen zonder elke keer te moeten committen, pushen en pullen. De dependency staat in **vendor/lorawan-team/**. Wijzigingen in deze map worden niet meegenomen als je de api zelf commit: daarvoor moet je naar de eerder genoemde directory browsen in een terminal, en de volgende commands uitvoeren:

* git add . 
* git commit -m “Je commit bericht”
* git push

## Registreren, token aanvragen en requests maken (moet zo nu en dan herhaald worden)

**1:** browse naar deltaClient.dev en registreer jezelf.

**2:** creëer een nieuwe OAuth client. Callback url is “http://deltaclient.dev/callback”. Naam mag je zelf kiezen

**3:** open het delta_client project en open routes/web.php. Er staan 2 verwijzingen naar client_id en 1 naar client_secret. Vul die allebei met de informatie die nu in je browser staat. 
**sommige mensen krijgen hier een fout bij, de oorzaak zijn we ivm tijd helaas nog niet achter gekomen. **. Live werkt wel

**4:** vraag nu een token aan.

Voor het testen van deze API hebben wij gebruik gemaakt van  Postman voor chrome. Maar je kan in feite elke API client gebruiken die je wilt, zolang je de volgende headers mee kan sturen:
‘Authorization’ : ‘Bearer ’ (gevolgd door je token. Spatie niet vergeten!)
‘Content-Type’ : ‘application/x-www-form-urlencoded’

**5:** Om een overzicht te krijgen van alle beschikbare routes, voer “php artisan api:routes” uit. Maar in het kort:

Er zijn 5 tabellen (users, role, device, sensor, measurement)

Er is voor elke tabel een index command (GET, http://delta.dev/tabelnaam)

Er is voor elke tabel de mogelijkheid om informatie over 1 specifieke entry te krijgen (GET, http://delta.dev/tabelnaam/id)

Opslaan kan dmv POST

Updaten kan dmv een PUT request, gevolgd door de id van de entry die je wilt updaten, met uitzondering van measurements, die worden nooit geupdate.

Verwijderen met een DELETE command

Alle commands voor measurement beginnen met de UUID van de device waar ze bij horen. Dit is NIET hetzelfde als de id, maar een identifier van de mpoints zelf. (bijvoorbeeld http://delta.dev/00:00:1B:AC/measurement/ )


**Let op:** wat niet te vinden is in het overzicht van artisan, is dat alle URLS gevolgd worden door “?account_id=XXX”. XX is een id van een user die je in de database kan vinden. Als je de seeds eerder gedraaid hebt dan bestaan nummer 1 tot 10 al. De uitzondering hierop is de POST call voor measurements: Die zal zodanig veel uitgevoerd worden dat authenticatie hierop lichter is.


## URLS
Live servers: https://delta-api.fourfusion.nl/  https://delta-secure.fourfusion.nl/  https://delta-client.fourfusion.nl/
Live DB: https://tools.fourfusion.nl/pma/ (username en wachtwoord staan in slack; anders Jesse Splunder ff mailen)

