# Drodling om mulige cases

Her kan vi legge inn nye ideer til cases for mobilapper til 
[IN2000](https://www.uio.no/studier/emner/matnat/ifi/IN2000/),
i tillegg til de som har vært brukt før.

**Beskrivelser må være ferdige innen fredag 12/2.**

## 1. Badetemperaturer

Vise badetemperaturer basert på observasjoner og prognoser

* Kontakt: Havvarselprosjektet v/ Martin Sætra
* Primære datakilder: havvarsel-frost.met.no, Oceanforecast
* Sekundære datakilder: Locationforecast, Nowcast

Hensikten med samarbeidet mellom Havvarsel-prosjektet og IN2000 er å gi studentgruppene
tilgang på nye typer observasjoner og varsler, samt tilgang til relevante
personer og grupper blant prosjektet sine interessenter. Prosjektet nyter godt
av samarbeidet ved at det lages en rekke prototyper på mobilapplikasjoner som
kan demonstrere arbeidet som gjøres i prosjektet, inspirere videre arbeid, samt
bidra til rekruttering av masterstudenter. Emnet undervises på Institutt for
informatikk ved Universitetet i Oslo, og Yngve Lindsjørn er foreleser. For våren
2021 skal vi lage en case med badetemperaturer. Badetemperaturer kan hentes både
fra ​<https://api.met.no> (varsler på Oceanforecast) og​ https://frost.met.no (observasjoner).

Prosjektet Havvarsel skal innhente observasjoner fra bøyer plassert ved populære
badesteder i Oslo og omegn, og i Bergen. Disse observasjonene kan vi så tilby
via en egen Frost-server. Dette gjør studentene i stand til å lage
mobilapplikasjoner som bruker varsler, observasjoner, eller en kombinasjon av
begge. Vi ønsker også å tilgjengeliggjøre inn observasjoner som publikum sender
inn til yr.no i samarbeid med [Reiseradioen](https://www.yr.no/nb/badetemperaturer​), 
men da er vi avhengig av at NRK har anledning til å fasilitere dette.

Førstkommende semester vil det altså være fokus på “Demonstrator III” –
badetemperaturer (for allmennheten) i IN2000. Etterfølgende semestre ønsker vi
derfor ha fokus på “Demonstrator I” – søk og redning (for det offentlige) og
“Demonstrator II” – fiskefarmer (for industrien).

Mulig demo av Oauth2 mot kommersielle badetemperaturer?

## 2. Farevarsler

Hente CAP-varsler fra MET og vise farenivå. Historiske varsler kan fremskaffes.

* Kontakt: Helen?
* Primære datakilder: MetAlerts
* Sekundære datakilder: Oceanforecast, Forestfireindex (levetid?)

Mulige bruksområder:

- skogbrann
- varsel om dårlig vær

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
* Primære datakilder: 
* Sekundære datakilder: Farevarsler? Frost?

Systemet leverer vektordata på mapbox format (protobuf). Krever noe kjennskap til forskjellige kartprojeksjoner og forskjell på inner/outer polygon (hvilken vei de roterer).

Foreløpig kun temperatur for Norden, mulig med senere utvidelser, fx hele verden. Kanskje også historiske lyndata fra Frost?

Kilder:

- <https://test.openmaps.met.no/maps/> (testserver)
- <https://gitlab.met.no/yr-maps/maps-frontend-2020/> (intern kodebase)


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
