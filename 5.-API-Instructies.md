Documentatie
============

Dit is de technische documentatie van de Transport Kompas tool.

API endpoints
-------------

### GET /

Deze endpoint haalt de index pagina van de tool op.

#### URL parameters:

Geen parameters

### GET /documentation

Deze endpoint haalt documentatie pagina van de tool op.

#### URL parameters:

Geen parameters

### GET /local\_excel

Deze endpoint voert de berekeningen van het PANTEIA model uit met lokale Excel bestanden.

#### URL parameters:

*   fleet\_data (string) \[optioneel\]: Dit is het pad naar het Excel bestand met de wagenpark data. Deze kan absoluut of relatief zijn. Gebruik wel alleen "/" en geen "\\". Als het pad dit normaal wel bevat, dan vervang deze simpelweg met "/". Is standaard: "./input/wagenpark.xlsx".
*   scenario\_data (string) \[optioneel\]: Dit is het pad naar het Excel bestand met de wagenpark data. Deze kan absoluut of relatief zijn. Gebruik wel alleen "/" en geen "\\". Als het pad dit normaal wel bevat, dan vervang deze simpelweg met "/". Is standaard: "./input/scenarios.xlsx".
*   company (string) \[verplicht\]: Dit is de naam van het Excel werkblad waarvan de wagenpark data zal ingelezen worden.
*   comparing (string) \[optioneel\]: Dit is een optie van het model om aan te geven wat met elkaar vergeleken moet worden. Hiervoor zijn de volgende opties:
    *   strategies: Het model zal meerdere strategieën met 1 scenario vergelijken.
    *   scenarios: Het model zal meerdere scenarios met 1 strategie vergelijken.Is standaard: "strategies".
*   strategies (string) \[optioneel\]: Dit is een komma gesplitste lijst van strategieën. Als comparing gelijk is aan "strategies", dan wordt deze lijst gebruikt. Anders worden standaard alle strategieën gebruikt. Als comparing gelijk is aan "scenarios", dan wordt de eerste strategie in de lijst geselecteerd.
*   scenarios (string) \[optioneel\]: Dit is een komma gesplitste lijst van scenarios. Als comparing gelijk is aan "scenarios", dan wordt deze lijst gebruikt. Anders worden standaard alle beschikbare scenarios gebruikt. Als comparing gelijk is aan "strategies", dan wordt de eerste scenario in de lijst geselecteerd.
*   output (string) \[optioneel\]: Dit is een komma geplitste lijst van resultaten. Hiervoor zijn de volgende opties:
    *   graphs: Het resultaat zal verschillende grafieken met TCO waardes bevatten.
    *   results: Het resultaat zal de TCO waardes bevatten.
    *   input: Het resultaat zal de input data van het model versturen.Is standaard: "graphs,results".
*   output\_format (string) \[optioneel\]: Dit is de optie die selecteert in welk bestandsformaat het resultaat zal verstuurd worden. Hiervoor zijn de volgende opties:
    *   html: Het resultaat zal als een HTML pagina getoond worden.
    *   json: Het resultaat zal als een JSON object verstuurd worden.Is standaard: "html".

### POST /external\_excel

Deze endpoint voert de berekeningen van het PANTEIA model uit met externe Excel bestanden.

#### URL parameters:

*   company (string) \[verplicht\]: Dit is de naam van het Excel werkblad waarvan de wagenpark data zal ingelezen worden.
*   comparing (string) \[optioneel\]: Dit is een optie van het model om aan te geven wat met elkaar vergeleken moet worden. Hiervoor zijn de volgende opties:
    *   strategies: Het model zal meerdere strategieën met 1 scenario vergelijken.
    *   scenarios: Het model zal meerdere scenarios met 1 strategie vergelijken.Is standaard: "strategies".
*   strategies (string) \[optioneel\]: Dit is een komma gesplitste lijst van strategieën. Als comparing gelijk is aan "strategies", dan wordt deze lijst gebruikt. Anders worden standaard alle strategieën gebruikt. Als comparing gelijk is aan "scenarios", dan wordt de eerste strategie in de lijst geselecteerd.
*   scenarios (string) \[optioneel\]: Dit is een komma gesplitste lijst van scenarios. Als comparing gelijk is aan "scenarios", dan wordt deze lijst gebruikt. Anders worden standaard alle beschikbare scenarios gebruikt. Als comparing gelijk is aan "strategies", dan wordt de eerste scenario in de lijst geselecteerd.
*   output (string) \[optioneel\]: Dit is een komma geplitste lijst van resultaten. Hiervoor zijn de volgende opties:
    *   graphs: Het resultaat zal verschillende grafieken met TCO waardes bevatten.
    *   results: Het resultaat zal de TCO waardes bevatten.
    *   input: Het resultaat zal de input data van het model versturen.Is standaard: "graphs,results".
*   output\_format (string) \[optioneel\]: Dit is de optie die selecteert in welk bestandsformaat het resultaat zal verstuurd worden. Hiervoor zijn de volgende opties:
    *   html: Het resultaat zal als een HTML pagina getoond worden.
    *   json: Het resultaat zal als een JSON object verstuurd worden.Is standaard: "html".

#### Body

De body bestaat uit JSON data:

*   fleet\_data (string) \[verplicht\]: Dit is het base 64 geencodeerde Excel bestand van de wagenpark data.
*   scenario\_data (string) \[verplicht\]: Dit is het base 64 geencodeerde Excel bestand van de scenario data.

### POST /json\_data

Deze endpoint voert de berekeningen van het PANTEIA model uit met JSON input data.

#### URL parameters:

*   comparing (string) \[optioneel\]: Dit is een optie van het model om aan te geven wat met elkaar vergeleken moet worden. Hiervoor zijn de volgende opties:
    *   strategies: Het model zal meerdere strategieën met 1 scenario vergelijken.
    *   scenarios: Het model zal meerdere scenarios met 1 strategie vergelijken.Is standaard: "strategies".
*   strategies (string) \[optioneel\]: Dit is een komma gesplitste lijst van strategieën. Als comparing gelijk is aan "strategies", dan wordt deze lijst gebruikt. Anders worden standaard alle strategieën gebruikt. Als comparing gelijk is aan "scenarios", dan wordt de eerste strategie in de lijst geselecteerd.
*   scenarios (string) \[optioneel\]: Dit is een komma gesplitste lijst van scenarios. Als comparing gelijk is aan "scenarios", dan wordt deze lijst gebruikt. Anders worden standaard alle beschikbare scenarios gebruikt. Als comparing gelijk is aan "strategies", dan wordt de eerste scenario in de lijst geselecteerd.
*   output (string) \[optioneel\]: Dit is een komma geplitste lijst van resultaten. Hiervoor zijn de volgende opties:
    *   graphs: Het resultaat zal verschillende grafieken met TCO waardes bevatten.
    *   results: Het resultaat zal de TCO waardes bevatten.
    *   input: Het resultaat zal de input data van het model versturen.Is standaard: "graphs,results".
*   output\_format (string) \[optioneel\]: Dit is de optie die selecteert in welk bestandsformaat het resultaat zal verstuurd worden. Hiervoor zijn de volgende opties:
    *   html: Het resultaat zal als een HTML pagina getoond worden.
    *   json: Het resultaat zal als een JSON object verstuurd worden.Is standaard: "html".

#### Body

De body bestaat uit JSON data:

*   fleet (object) \[verplicht\]:
    *   De nummerplaat/naam van een voertuig (object):
        *   number\_plate (string) \[verplicht\]: De nummerplaat van het voertuig.
        *   type (string) \[verplicht\]: Het type voertuig.
        *   category (string) \[verplicht\]: De voertuigcategorie.
        *   fuel\_type (string) \[verplicht\]: Het brandstoftype.
        *   euronorm (integer) \[verplicht\]: De Europese emissieklasse.
        *   year\_of\_purchase (integer) \[verplicht\]: Het jaar van aankoop.
        *   is\_cooled (float) \[boolean\]: Of het voertuig een koelmachine bezit.
        *   PTO\_fuel\_consumption (integer) \[verplicht\]: Het PTO brandstofverbruik.
        *   expected\_total\_distance\_traveled\_in\_km (integer) \[verplicht\]: De huidige kilometerstand (in km).
        *   maximum\_daily\_distance\_in\_km (integer) \[verplicht\]: De maximum dagelijkse afstand (in km).
        *   amount\_of\_operational\_days (integer) \[verplicht\]: De hoeveelheid dagen per jaar dat het voertuig operationeel is.
        *   drives\_in\_future\_ZE\_zone (boolean) \[verplicht\]: Of het voertuig in een toekomstige Zero Emissie zone rijdt.
        *   flexible\_planning (boolean) \[verplicht\]: Of het voertuig flexibel ingepland kan worden.
        *   technological\_lifespan (integer) \[verplicht\]: De technologische levensduur (in jaren)
        *   expected\_residual\_value\_after\_repayment (integer) \[verplicht\]: De verwachte restwaarde na afschrijving.
        *   electricity\_type (string) \[verplicht\]: Het type elektriciteit waarmee het voertuig zich zou kunnen opladen.
*   scenarios (object) \[verplicht\]:
    *   Het scenario type (object):
        *   Het voertuig type (object):
            *   name (string) \[verplicht\]: De gehele naam van de scenario.
            *   scenario\_type (string) \[verplicht\]: Het scenario type.
            *   vehicle\_type (string) \[verplicht\]: Het voertuig type.
            *   years (object) \[verplicht\]:
                *   Het jaar van de data (object):
                    *   year (integer) \[verplicht\]: Het huidige jaar.
                    *   diesel\_price\_in\_euro (float) \[verplicht\]: De inkoopprijs van diesel per liter in euro.
                    *   electric\_price\_in\_euro (float) \[verplicht\]: De inkoopprijs van elektriciteit per kWh in euro.
                    *   capacity\_in\_kWh (int) \[verplicht\]: De huidige elektrische capaciteit.
                    *   repair\_costs\_EV\_euro\_per\_year (float) \[verplicht\]: De jaarlijkse reparatiekosten van een elektrisch voertuig.
                    *   maintenance\_costs\_EV\_euro\_per\_year (float) \[verplicht\]: De jaarlijkse onderhoudskosten van een elektrisch voertuig.
                    *   maintenance\_costs\_diesel\_euro\_per\_year (float) \[verplicht\]: De jaarlijkse onderhoudskosten van een diesel voertuig.
                    *   standstil\_EV\_in\_days (float) \[verplicht\]: De jaarlijkse hoeveelheid aan tijd voor onderhoud en reparatie in dagen voor een elektrsich voertuig.
                    *   subsidies\_EV\_in\_euro (float) \[verplicht\]: De jaarlijkse hoeveelheid subsidies voor elektrische voertuigen.
                    *   CO2\_price\_in\_euro\_per\_ton (float) \[verplicht\]: De boete voor CO2 uitstoot in euro per ton.
                    *   efficiency\_diesel\_in\_liter\_per\_km (float) \[verplicht\]: De brandstofefficiëntie van diesel in liter per km.
                    *   efficiency\_electricity\_in\_kWh\_per\_km (float) \[verplicht\]: De brandstofefficiëntie van elektriciteit in kWh per km.
                    *   electricity\_price\_excluding\_tax\_in\_euro\_per\_kWh (float) \[verplicht\]: De inkoopprijs van elektriciteit zonder BTW in euro per kWh.
                    *   gross\_purchase\_cost\_charging\_system\_in\_euro (float) \[verplicht\]: De kosten van een elektrisch oplaadsysteem in euro (met BTW).
                    *   gross\_installation\_cost\_charging\_system\_in\_euro (float) \[verplicht\]: De installatiekosten van een elektrisch oplaadsysteem in euro (met BTW).
                    *   fuel\_price\_diesel\_excluding\_tax\_in\_euro\_per\_liter (float) \[verplicht\]: De inkoopprijs van diesel zonder BTW in euro per liter.
                    *   change\_in\_excise\_duty\_diesel\_in\_percentage (float) \[verplicht\]: De relatieve verandering van diesel accijns in percentages.
                    *   vehicle\_tax\_diesel\_in\_euro\_per\_year (float) \[verplicht\]: De wegenbelasting van een diesel voertuig in euro per jaar.
                    *   vehicle\_tax\_electric\_in\_euro\_per\_year (float) \[verplicht\]: De wegenbelasting van een elektrisch voertuig in euro per jaar.
                    *   economical\_lifespan\_diesel (integer) \[verplicht\]: De economische levensduur van een diesel voertuig in jaren.
                    *   economical\_lifespan\_electric (integer) \[verplicht\]: De economische levensduur van een elektrisch voertuig in jaren.
                    *   energy\_subsidy\_in\_euro\_per\_kWh (float) \[verplicht\]: De energiesubsidie voor elektrsiche voertuigen in euro per kWh.
                    *   fixed\_ZE\_vehicle\_tax\_in\_euro\_per\_year (float) \[verplicht\]: De jaarlijkse boete/belasting voor dieselvoertuigen die in Zero Emissie zones rijden.
                    *   difference\_truck\_toll\_tax\_in\_euro\_per\_km (float) \[verplicht\]: De relatieve verandering van vrachtwagen tolbelasting in euro per km.
                    *   subsidy\_charging\_system\_installation\_in\_euro\_per\_installation (float) \[verplicht\]: De subsidie voor het installeren van een elektrisch oplaadsysteem in euro.
                    *   residual\_value\_EV\_year\_1\_in\_percentage (float) \[verplicht\]: De restwaarde van een 1 jaar oude elektrische voertuig in percentages.
                    *   residual\_value\_EV\_year\_2\_in\_percentage (float) \[verplicht\]: De restwaarde van een 2 jaar oude elektrische voertuig in percentages.
                    *   residual\_value\_EV\_year\_3\_in\_percentage (float) \[verplicht\]: De restwaarde van een 3 jaar oude elektrische voertuig in percentages.
                    *   residual\_value\_EV\_year\_4\_in\_percentage (float) \[verplicht\]: De restwaarde van een 4 jaar oude elektrische voertuig in percentages.
                    *   residual\_value\_EV\_year\_5\_in\_percentage (float) \[verplicht\]: De restwaarde van een 5 jaar oude elektrische voertuig in percentages.
                    *   residual\_value\_EV\_year\_6\_in\_percentage (float) \[verplicht\]: De restwaarde van een 6 jaar oude elektrische voertuig in percentages.
                    *   residual\_value\_EV\_year\_7\_in\_percentage (float) \[verplicht\]: De restwaarde van een 7 jaar oude elektrische voertuig in percentages.
                    *   residual\_value\_EV\_year\_8\_in\_percentage (float) \[verplicht\]: De restwaarde van een 8 jaar oude elektrische voertuig in percentages.
                    *   residual\_value\_EV\_year\_9\_in\_percentage (float) \[verplicht\]: De restwaarde van een 9 jaar oude elektrische voertuig in percentages.
                    *   residual\_value\_EV\_year\_10\_in\_percentage (float) \[verplicht\]: De restwaarde van een 10 jaar oude elektrische voertuig in percentages.
                    *   residual\_value\_EV\_year\_11\_in\_percentage (float) \[verplicht\]: De restwaarde van een 11 jaar oude elektrische voertuig in percentages.
                    *   residual\_value\_EV\_year\_12\_in\_percentage (float) \[verplicht\]: De restwaarde van een 12 jaar oude elektrische voertuig in percentages.
                    *   residual\_value\_EV\_year\_13\_in\_percentage (float) \[verplicht\]: De restwaarde van een 13 jaar oude elektrische voertuig in percentages.
                    *   residual\_value\_EV\_year\_14\_in\_percentage (float) \[verplicht\]: De restwaarde van een 14 jaar oude elektrische voertuig in percentages.
                    *   residual\_value\_EV\_year\_15\_in\_percentage (float) \[verplicht\]: De restwaarde van een 15 jaar oude elektrische voertuig in percentages.
                    *   residual\_value\_diesel\_year\_1\_in\_percentage (float) \[verplicht\]: De restwaarde van een 1 jaar oude diesel voertuig in percentages.
                    *   residual\_value\_diesel\_year\_2\_in\_percentage (float) \[verplicht\]: De restwaarde van een 2 jaar oude diesel voertuig in percentages.
                    *   residual\_value\_diesel\_year\_3\_in\_percentage (float) \[verplicht\]: De restwaarde van een 3 jaar oude diesel voertuig in percentages.
                    *   residual\_value\_diesel\_year\_4\_in\_percentage (float) \[verplicht\]: De restwaarde van een 4 jaar oude diesel voertuig in percentages.
                    *   residual\_value\_diesel\_year\_5\_in\_percentage (float) \[verplicht\]: De restwaarde van een 5 jaar oude diesel voertuig in percentages.
                    *   residual\_value\_diesel\_year\_6\_in\_percentage (float) \[verplicht\]: De restwaarde van een 6 jaar oude diesel voertuig in percentages.
                    *   residual\_value\_diesel\_year\_7\_in\_percentage (float) \[verplicht\]: De restwaarde van een 7 jaar oude diesel voertuig in percentages.
                    *   residual\_value\_diesel\_year\_8\_in\_percentage (float) \[verplicht\]: De restwaarde van een 8 jaar oude diesel voertuig in percentages.
                    *   residual\_value\_diesel\_year\_9\_in\_percentage (float) \[verplicht\]: De restwaarde van een 9 jaar oude diesel voertuig in percentages.
                    *   residual\_value\_diesel\_year\_10\_in\_percentage (float) \[verplicht\]: De restwaarde van een 10 jaar oude diesel voertuig in percentages.
                    *   residual\_value\_diesel\_year\_11\_in\_percentage (float) \[verplicht\]: De restwaarde van een 11 jaar oude diesel voertuig in percentages.
                    *   residual\_value\_diesel\_year\_12\_in\_percentage (float) \[verplicht\]: De restwaarde van een 12 jaar oude diesel voertuig in percentages.
                    *   residual\_value\_diesel\_year\_13\_in\_percentage (float) \[verplicht\]: De restwaarde van een 13 jaar oude diesel voertuig in percentages.
                    *   residual\_value\_diesel\_year\_14\_in\_percentage (float) \[verplicht\]: De restwaarde van een 14 jaar oude diesel voertuig in percentages.
                    *   residual\_value\_diesel\_year\_15\_in\_percentage (float) \[verplicht\]: De restwaarde van een 15 jaar oude diesel voertuig in percentages.
                    *   charging\_capacity\_external\_charging\_pole (float) \[verplicht\]: De oplaadcapaciteit van een externe oplaadpaal.
                    *   charging\_capacity\_charging\_pole\_on\_depot (float) \[verplicht\]: De oplaadcapaciteit van een oplaadpaal op depot.
                    *   needed\_charging\_capacity\_depot (float) \[verplicht\]: De nodige oplaadcapaciteit om op depot op te laden.
                    *   needed\_charging\_capacity\_in\_transit (float) \[verplicht\]: De nodige oplaadcapaciteit om onderweg op te laden.
                    *   AC37\_at\_home (float) \[verplicht\]: De oplaadkosten van een AC37 oplaadpaal (op depot) per kWh in euro.
                    *   AC10\_in\_transit (float) \[verplicht\]: De oplaadkosten van een AC10 oplaadpaal (onderweg) per kWh in euro.
                    *   AC20\_in\_transit (float) \[verplicht\]: De oplaadkosten van een AC20 oplaadpaal (onderweg) per kWh in euro.
                    *   AC20\_at\_home (float) \[verplicht\]: De oplaadkosten van een AC20 oplaadpaal (op depot) per kWh in euro.
                    *   FC50\_in\_transit (float) \[verplicht\]: De oplaadkosten van een FC50 oplaadpaal (onderweg) per kWh in euro.
                    *   FC50\_at\_home (float) \[verplicht\]: De oplaadkosten van een FC50 oplaadpaal (op depot) per kWh in euro.
                    *   HPC150\_in\_transit (float) \[verplicht\]: De oplaadkosten van een HPC150 oplaadpaal (onderweg) per kWh in euro.
                    *   HPC150\_at\_home (float) \[verplicht\]: De oplaadkosten van een HPC150 oplaadpaal (op depot) per kWh in euro.
                    *   HPC350\_in\_transit (float) \[verplicht\]: De oplaadkosten van een HPC350 oplaadpaal (onderweg) per kWh in euro.
                    *   HPC350\_at\_home (float) \[verplicht\]: De oplaadkosten van een HPC350 oplaadpaal (op depot) per kWh in euro.