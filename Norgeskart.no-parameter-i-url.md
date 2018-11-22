Norgeskart.no kan tar imot følgende parameter

**project**=_text_
angir projectnavn med tilhørende datasett, tidligere kall 'ansikter', følgende muligheter 
_seeiendom_ (standard for norgeskart, med matrikkler lag på)
_norgeskart_ (friluftsruter)
_ssr_ (stedsnavn
_nrl_ (luftfartshindre)
_tilgjengelighet_ (tilgjengelighet)
_fastmerker_ (fastmerker)
_dekning_ (kartbladoversikt)

**zoom**=_integer number _
1 - 17

**lat**=_float number_
**lon**=_float number_
latitude og longitude som angir posisjon i EPSG:25833

**layers**=comma separate numbers
internt brukt for håndtere lagene, skal ikke blir satt fra eksterne linke i den aktuelle versjon

**sok**=_text_
søke text some blir søkt i søkefeltet med

**drawing**=_hash_
en hash til tegninger laget med norgeskart på kartverkets servere


**panel**=_text_
beskriver hvilken 'panel' skal være utslått/på , tillate verdier er:
* searchOptionsPanel
* Seeiendom
* Koordinater
* Turkart
* Fargelegg
* Nodplakat

**showSelection**=_boolean_

Brukes for å markerer en eiendom

Når man bruker panel og showSelection parameter bør det også brukes markerLat=float number og markerLon=float number some setter et markør some input for panel parameter, mens marker_lon og marker_lat blir brukt for å sette en markør utenfor et panel valg ( Obs! sist nevnte paramer blir eventuellt endret i neste versjon av norgeskart)

Eksempel link: 

https://norgeskart.no/#!?project=seeiendom&zoom=16&lat=6676915.549319997&lon=236345.36231382855&markerLat=6676915.549319997&markerLon=236345.36231382855&panel=Seeiendom&showSelection=true

