# Installatie

ZET-Compass maakt gebruikt van Anaconda om de Python omgeving te beheren. Op dit moment is het project enkel beschikbaar voor Microsoft Windows. Er wordt gebruikt gemaakt van verschillende bibliotheken die enkel beschikbaar zijn op Windows. Na het volgen van de installatie dient [de database te worden aangemaakt volgens de instructie](https://github.com/Jakolien/ZET-compass/wiki/De-Database-Aanmaken-en-Bijwerken).

# Anaconda

Om te beginnen dient Anaconda te worden geïnstalleerd. Download de meest recente versie van [de website van Anaconda](https://www.anaconda.com/download). Zodra het bestand is gedownload kan de installatie worden gestart. Voor hulp bij de installatie van Anaconda kan er gebruik worden gemaakt van [de installatiehandleiding voor Anaconda](https://docs.anaconda.com/free/navigator/install/). Er wordt in deze instructie uitgegaan dat Anaconda Navigator wordt geïnstalleerd. Na de installatie en het opstarten van de applicatie zal het volgende scherm te zien zijn:

![De Homepagina van Anaconda](https://github.com/Jakolien/ZET-compass/assets/104203258/b670af59-1534-43e5-9cbc-9d4aede135d6)

Vervolgens dient de omgeving te worden geïmporteerd. Dit gebeurd onder het tabblad "Environments". Een bestand wordt meegeleverd met het project waarin de omgevingsinstallatie staat. Dit bestand is ```kompas.yml```. Dit bestand dient geïmporteerd te worden in Anaconda. Onder in het "Environments"-scherm staat een knop "Import". Navigeer naar het ```kompas.yml``` bestand en importeer te omgeving. Anaconda zal er nu voor zorgen dat alles klaar komt te staan.

![Zet-Kompass Omgeving in Anaconda](https://github.com/Jakolien/ZET-compass/assets/104203258/f2d5f807-e7bc-4186-8035-34967572ce71)

# [Optioneel] Postman

Postman kan gebruikt worden als interface om te verbinden met de applicatie. Dit kan handig zijn voor testen, maar ook voor het snel krijgen van antwoorden door enkel de applicatie uit te voeren. Begin met [het installeren van Postman vanaf de website](https://www.postman.com/downloads/). Voor hulp bij de installatie kan er gebruik gemaakt worden van [de instructies](https://learning.postman.com/docs/getting-started/installation-and-updates/). De desktop versie is vereist voor het verbinden met een lokale server/applicatie. 

Het is mogelijk om een omgeving in te stellen om het process makkelijker te maken. De volgende variabelen worden gebruikt om de omgeving te laten werken:
```host```, ```path_to_fleet_data```, ```path_to_scenario_data```, ```company```, ```comparing```, ```scenarios```, ```strategies```, ```output``` en ```output_format```. In Postman ziet dat er als volgt uit:

<img width="856" alt="Postman Variabelen" src="https://github.com/Jakolien/ZET-compass/assets/104203258/baa66eb1-e980-4b32-bbae-3b43f583e0f8">

Vervolgens zijn er drie aanvragen die gedaan kunnen worden: local, external en json. De local-route wordt gebruikt om bestanden te gebruiken die op de computer van de applicatie aanwezig zijn. De external-route wordt gebruikt om Excel bestanden in base64 te uploaden naar de applicatie. De json-route doet hetzelfde maar maakt gebruikt van json i.p.v. base64. De URLs zijn:

- {{host}}/local_excel?fleet_data={{path_to_fleet_data}}&scenario_data={{path_to_scenario_data}}&company={{company}}&comparing={{comparing}}&scenarios={{scenarios}}&output={{output}}&output_format={{output_format}}
- {{host}}/external_excel?company={{company}}&comparing={{comparing}}&scenarios={{scenarios}}&output={{output}}&output_format={{output_format}}
- {{host}}/json_data?comparing={{comparing}}&scenarios={{scenarios}}&output={{output}}&output_format={{output_format}}

Voor meer informatie over het gebruik van de routes kun er gekeken worden naar [de instructies van de api](https://github.com/Jakolien/ZET-compass/wiki/API-Instructies) of de documentatie die bereikbaar is via de applicatie.