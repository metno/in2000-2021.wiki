# Drodling om mulige cases

Her kan vi legge inn nye ideer til cases for mobilapper til 
[IN2000](https://www.uio.no/studier/emner/matnat/ifi/IN2000/),
i tillegg til de som har vært brukt før.

**Beskrivelser må være ferdige innen fredag 12/2.**

## 1. Badetemperaturer

Bygg en app rundt badetemperaturer med både observasjoner og varsler/prognoser som hentes via Meteorologisk institutt.

* Kontakt: Havvarselprosjektet v/ Martin Lilleeng Sætra
* Primære datakilder: http://havvarsel-frost.met.no (under oppsetting), https://api.met.no (Oceanforecast)
* Sekundære datakilder: https://api.met.no (Locationforecast og Nowcast)

Til våren vil det bli samlet inn "live" observasjoner fra bøyer plassert ved populære
badesteder i Oslo og omegn, og i Bergen. Observasjonene kan så hentes
fra en egen Frost-server hos Meteorologisk institutt. Inntil bøyene legges ut så kan det gjøres testing med historiske observasjone, for eksempel fra i fjor sommer. Ved å kombinere observasjoner med varsler/prognoser fra api.met.no så kan det lages en rekke forskjellige funksjonalitet rundt temaet badetemperaturer. Noen ideer til inspirasjon:
 - Kart med "live" badetemperaturer plottet inn på kjente badesteder.
 - Rangering av strender etter vanntemperatur, lufttemperatur, minste forskjell i vanntemperatur og lufttemperatur osv.
 - Hvilken tid på døgnet er det mest behagelig å bade?
 - "Push notification" (eller lignende) hvis det måles temperaturer over en viss grense.
 - Hvor gode er varslene/prognosene fra api.met.no til å predikere badetemperaturer? Sammenligning av varsler og observasjoner. (Det nærmeste punktet som det gis varsel for ligger ofte et godt stykke ut i fjorden/havet.)

Vi ønsker også å tilgjengeliggjøre observasjoner som publikum sender
inn til yr.no i samarbeid med [Reiseradioen](https://www.yr.no/nb/badetemperaturer​). Dette er noe som kanskje blir lagt til som en ekstra datakilde på havvarsel-frost.met.no i løpet av våren, i tillegg til flere bøyer.

## 2. Farevarsler

Hente CAP-varsler fra MET og vise farenivå. Historiske varsler er tilgjengelige per måned fom januar 2019.

* Kontakt: Helen?
* Primære datakilder: MetAlerts
* Mulige sekundære datakilder:
  * Oceanforecast (ny versjon under arbeid)
  * Forestfireindex (skal ikke slås av før tidligst juli)
  * Locationforecast og Nowcast
  * Skredvarsel fra NVE (CAP-format)

Mulige bruksområder:

- skogbrannfare
- varsel om dårlig vær og snøskredfare for turgåere
- varsel om flo og storm langs kysten (fx for båteiere og forsikringsselskaper)

## 3. "Søk til havs"

Bruk av drivbanesimuleringer for ting i havet

* Kontakt: Vegard Bønes
* Primære datakilder: Drifty
* Sekundære datakilder: Oceanforecast

Drifty ble bl.a. brukt hefting under Helge Ingstad-forliset. Kan brukers til å lokalisere 
folk i sjøen ved redningsulykker, eller å simulere drivbaner til oljeutslipp eller store skip i havsnød.

Ideer:

- mann som faller ut fra oljeplattform, må hentes opp med helikopter som må flys fra land
- sende ut skip for å begrense oljeutslipp


Outputformat er enten bilder eller NetCDF-filer. For sistnevnte må man i Kotlin bruke
et [Java-bibliotek](https://www.unidata.ucar.edu/software/netcdf-java/) fra Unidata.
Det må testes av IFI at funker under Kotlin. 
Mulig vi kan få til GeoJSON (har dog ikke spesielt god støtte for tid).

Kilder:

- <https://in2000.drifty.met.no/> Basic Auth
- <https://opendrift.github.io/>
- Locationforecast, Nowcast, Oceanforecast, MetAlerts, Routeforecast

Eksempel:

- <https://rest.drifty.met.no/api/simulation/3a33c845-ad4d-4fef-9097-058dc941ddcb/result>

Programvare:

- ncdump


## 4. Vektorkart

Lage kart basert på Børges nye prototype, som etterhvert er tenkt å brukes på Yr.

* Kontakt: Børge Moe
* Primære datakilder: <https://test.openmaps.met.no/in2000/map/services> 
* Sekundære datakilder: Farevarsler?

Systemet leverer vektordata på mapbox format (protobuf). Krever noe kjennskap til forskjellige kartprojeksjoner og forskjell på inner/outer polygon (hvilken vei de roterer).

Foreløpig kun temperatur for Norden, mulig med senere utvidelser, fx hele verden. 

Kilder:

- <https://test.openmaps.met.no/in2000/map/> (testserver)
- <https://test.openmaps.met.no/in2000/map/services> (testserver)
- <https://gitlab.met.no/yr-maps/maps-frontend-2020/> (intern kodebase)

Mapbox:

 - Vector tile specification: <https://github.com/mapbox/vector-tile-spec/>
 - Native bibliotek for Android og andre OS (iOS/MacOS): <https://github.com/mapbox/mapbox-gl-native>
 - Javascript:
   - Mapbox GL <https://github.com/mapbox/mapbox-gl-js>
   - Openlayers <https://openlayers.org/>
   - Leaflet <https://leafletjs.com/>

Uklare punkter:

  - Ser for meg ut som bakgrunnskart rendres sammen med datalog på server, er det korrekt? I så fall må alle bruke samme bakgrunnskart?
  - Usikker på hvor grensen går mellom dokumentasjon av API og bruk at Mapbox sine servere. Hva er prismodellen til MapBox? Dersom de ikke bruker deres bakgrunnskart trenger de ikke konto der? Vet det er noen begrensninger i trafikk for free tier, men var noen som brukte det i fjor.
  - Hvordan er det å integrere kartene med andre data, som fx plotting av POI? Tror ikke det er noen som har brukt OpenLayers eller Leaflet tidligere, men var noen som brukte OSM (Open Sea Maps).
  - Får vi til nowcast nedbørskart?

## X. ~~Klima~~

Utgår som eget case siden Frost må skifte versjon i mai, med mulige kompatibilitetsproblemer som følge.

## 5. Flynerd-app

Lage en app som viser fly i lufta over Norge samt værforhold på flyplasser. Live flight data kan hentes gratis fra fx OpenSky. Aktuelle MET-apier inkluderer:

- Aviationforecast 1.6 - Textual aviation weather forecasts
- NLAroutes 1.0 - Vertical cross sections for flight routes
- Sigcharts 1.0 - Significant Weather Charts for aviation
- Spotwind 1.1 - Spotwind forecasts for airport landing systems
- Tafmetar 1.0 - Receive Taf/Metar from airports
- Turbulence 1.1 - Turbulence prognosis
- VerticalProfile 1.1 - Vertical weather profiles for aviation

Andre kilder:

- <https://opensky-network.org/apidoc/>
  - Eksempel: <https://opensky-network.org/api/states/all?lamin=60&lomin=8&lamax=75&lomax=15>
- <https://rapidapi.com/collection/flight-data-apis>
- <https://geekflare.com/flight-data-api/>


## 6. Åpen case

Fritt valg, men må bruke minst én datakilde fra MET.

Eksempler:

- Droneflyving
- Luftkvalitet
- Klima (Frost, KSS)
- Vindvarsel for seiling og windsurfing
- Bookingberedskap for høyfjellshoteller og badesteder (se på langtidsvarsel og årlig tendens)
