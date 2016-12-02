WFS - JSON als output format
GML is voor veel webontwikkelaars niet de eerste keus. JSON en GeoJSON voor geodata lijken de standaard te worden. Maar een WFS geeft standaard (keurig conform de specs) GML terug op een GetFeature reques. Wederom niet getreurd. Ook het GeoJSON formaat is beschikbaar bij de WFSen die PDOK aanbiedt. Gebruik daarvoor de parameter outputformat=json bij een GetFeature request en je krijgt GeoJSON terug. Voorbeeld:

http://geodata.nationaalgeoregister.nl/bagviewer/wfs?
service=WFS&
version=2.0.0&
request=GetFeature&
typename=bagviewer:ligplaats&
count=100&
startindex=100&
outputformat=json
Tot slot: een PDOK WFS steunt nog meer formaten. Zie daarvoor het stukje XML over het outputFormat van het GetFeature-deel in uit de Capabilities van een WFS. Dit Capabilities document is op te vragen via bijvoorbeeld:

http://geodata.nationaalgeoregister.nl/bagviewer/wfs
service=WFS&
request=GetCapabilities