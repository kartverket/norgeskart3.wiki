Norgeskart.no kan tar imot følgende parameter

**project**=text
angir projectnavn med tilhørende datasett, tidligere kall 'ansikter', følgende muligheter 
_seeiendom_ (standard for norgeskart, med matrikkler lag på)
_norgeskart_ (friluftsruter)
_ssr_ (stedsnavn
_nrl_ (luftfartshindre)
_tilgjengelighet_ (tilgjengelighet)
_fastmerker_ (fastmerker)
_dekning_ (kartbladoversikt)

**zoom**=integer number 
1 - 17

**lat**=float number
**lon**=float number
latitude og longitude som angir posisjon i EPSG:25833

**layers**=comma separate numbers
internt brukt for håndtere lagene, skal ikke blir satt fra eksterne linke i den aktuelle versjon

**sok**=text
søke text some blir søkt i søkefeltet med

**drawing**=hash
en hash til tegninger laget med norgeskart på kartverkets servere


### Kommer i desember 2018:

Eksempel link :
https://norgeskart.no/test/#!?project=seeiendom&zoom=16&lat=6676916.83&lon=236356.36&panel=searchSeEiendomPanel&sok=0605-38/98

**panel**=text
beskriver hvilken 'panel' skal være utslått/på , tillate verdier er (OBS! funksjon er under utvikling og navnendring kan skjer inntil release)

_searchSeEiendomPanel_, 
_searchKoordTransPanel_, 
_searchLagTurkartPanel_, 
_searchLagFargeleggingskartPanel_, 
_searchLagNodplakatPanel_