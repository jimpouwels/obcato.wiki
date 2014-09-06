## Stap 1: Kopiëren van de PHP source code
Kopiëer de map "admin" in zijn geheel naar de publieke root directory van je webruimte. Zorg er voor dat de PHP source van het CMS altijd binnen de /admin directory staat. Alle links binnen het CMS zullen linken naar 
/admin/[url]. Indien je hier toch vanaf wil wijken, dien je zelf iets in te richten (bijv. met de .htaccess file wanneer je Apache gebruikt).

Kopiëer de volgende mappen naar je webruimte, maar plaats ze **buiten** de publieke map. Sommige hosting-partijen hebben een speciale "private" map waarin bestanden kunnen worden geplaatst die niet middels een URL beschikbaar zijn.
* conf
* static
* templates

## Stap 2: Inrichten van de database
Wanneer het CMS in je webruimte is geplaatst kun je naar de volgende url gaan http://[YOUR_HOST]/admin. Het systeem zal je nu doorsturen naar de installatieprocedure. Vul je databasegegevens hier in.

Gedurende de installatie zal worden gevraagd om een aantal paden in te stellen. Zorg er i.v.m. veiligheid voor dat de paden die worden ingesteld **buiten** de publieke webruimte worden geplaatst. Statische bestanden bevatten standaard geen login-check en zijn daardoor direct benaderbaar met een URL. Het systeem zal er voor zorgen dat statische bestanden buiten de publieke webruimte beschikbaar worden voor het systeem, en bovendien beveiligd zijn met een login.

### Backend static directory
Vul hier het absolute pad in naar de gekopieerde "static" map uit stap 1.

### Backend templates directory
Vul hier het absolute pad in naar de gekopieerde "templates/backend" map uit stap 1.

### Frontend templates directory
Vul hier het absolute pad in naar de gekopieerde "templates/frontend" map uit stap 1.

### Configuration directory
Vul hier het absolute pad in naar de gekopieerde "config" map uit stap 1.

### Upload directory
Vul hier het absolute pad in naar een map waarin de uploads (zoals afbeeldingen en downloads) terecht moeten komen. Maak deze map aan **buiten** de publieke webruimte.