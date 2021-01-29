# Drodling om mulige cases

Her kan vi legge inn nye ideer til cases for mobilapper til 
[IN2000](https://www.uio.no/studier/emner/matnat/ifi/IN2000/),
i tillegg til de som har vært brukt før.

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

## 2. Farevarsler

Hente CAP-varsler fra MET og vise farenivå. Historiske varsler kan fremskaffes.

* Kontakt: Helen?
* Primære datakilder: MetAlerts
* Sekundære datakilder: Oceanforecast

## 3. "Søk til havs"

Bruk av drivbanesimuleringer for fx å lokalisere folk i sjøen ved redningsulykker, eller
å simulere drivbaner til oljeutslipp eller store skip i havsnød.

* Kontakt: Vegard Bønes
* Primære datakilder: Drifty
* Sekundære datakilder: Oceanforecast

Outputformat er enten bilder eller NetCDF-filer. For sistnevnte må man i Kotlin bruke
et [Java-bibliotek](https://www.unidata.ucar.edu/software/netcdf-java/) fra Unidata.

Kilder:

- <https://beta.drifty.met.no/>
- <https://opendrift.github.io/>


## 4. Vektorkart

Lage kart basert på Børges nye prototype, som etterhvert er tenkt å brukes på Yr.

* Kontakt: Børge Moe
* Primære datakilder: <https://gitlab.met.no/yr-maps/maps-frontend-2020/> (intern)
* Sekundære datakilder: Farevarsler? Frost?

## 5. Klima

Tips?

* Kontakt: Louise, Klimaavd
* Primære datakilder: Frost
* Sekundære datakilder: ???

## 6. Åpen case

Fritt valg, men må bruke minst én datakilde fra MET.

Eksempler:

- Droneflyving
- Luftkvalitet
- Vindvarsel for seiling og windsurfing
- Bookingberedskap for høyfjellshoteller og badesteder (se på langtidsvarsel og årlig tendens)



