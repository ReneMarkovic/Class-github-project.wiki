# Opis modela

Model je večplasten in zajema socialne interakcije v družbi, širjenje epidemije, oblikovanje javnega mnenja ter analizo in vizualizacijo podatkov.

# Mrežni model

V modelu ustvarimo mreže z različnimi topologijami in jih med seboj primerjamo. Preučujemo navadne mreže, naključne mreže, mreže malega sveta in usmerjene ter neusmerjene skalno neodvisne mreže. Za generiranje mrež uporabimo Python knjižnico Networkx.

# SEIR model

V programu uporabimo knjižnice seirsplus (https://github.com/ryansmcgee/seirsplus). Uporabimo model SEIRSNetworkModel pri katerem upoštevamo samo parametre S,E,I in R in en dodaten parameter, ki velja za cepljene osebke. Ker ima model že določene vrednosti vozlišč za njihova stanja se uporabi za cepljene vrednost 5, ki v modelu označuje umrle. Ker v našem modelu nihče ne umre uporabimo to vrednost da izločimo vozle iz obravnave. Podatke za cepljene pridobimo od public_opinion. Iz teh podatkov določimo začetno število cepljenih. V vsaki iteraciji obstaja tudi majhna možnost (1%) da se dovzetna oseba cepi (S->F).


Vrednosti vozlov so:
- S - 1 (dovzetni)
- E - 2 (izpostavljen)
- I - 3 (okužen)
- R - 4 (ozdravel)
- F - 5 (cepljen)


model:
    S--beta--->E--sigma--->I--gamma--->R
    , S--cepljeni--->F

Kličemo funkcijo:

SEIR(G,ponovitev,tmaxit,beta,sigma,gamma,initE,N,tip,dt)
- G - uvožena mreža,
- ponovitev - število različnih zagonov modela
- tmaxit - število iteracij
- beta - prenosljivost
- sigma - stopnja napredovanja do nalezljivosti
- gamma - stopnja okrevanja
- initE - število začetnih izpostavljenih
- N - število osebkov
- tip - tip mreže
- dt - čas ene iteracije v dnevih (1 = 24 h, 0.5 = 12 h)

# Širjenje javnega mnenja

    Simulacija širjenja dveh konkurenčnih informacij javnega mnenja v kompleksni mreži.

    Model se oblikuje po vzoru na [članek](https://www.scirp.org/html/17-7401032_23016.htm)
    
    Kaj želimo storiti?
    Želja je narediti model kompleksne mreže ki bi lahko simuliral razvoj javnega mnenja glede cepljenja proti bolezni.
    
    Kako narediti?
    Z uporabo kompleksne mreže bi lahko razvili mnenje v primeru interakcije vozlišč.

    Vsakem vozlišču se dodeli vrednost, ki prihaja naključno. Nekateri bi bli za, nekateri pa proti.
    V primeru njihove interakcije bi sledili oblikovanju mnenj posamneznih vozlišč in nato skupine.

    Analiza bi temeljila na več različnih skupina podatkov.
    -Starosne skupine,
    -Stopnja izobrazbe,
    -Količina informacij o temi.

# Analiza:
### funkcija full_analysis vrne:
   - -> dictionary
   - -> dataframe
#### dictionary (d) layout:
   - d[0,1,2...N]
      - -> rezultati analize za posamezno simulacijo(če imamo več simulacij z različnimi parametri), 
   - d[0,1,2...N]["avg_SEIR"]
      - d[0,1,2...N]["avg_SEIR"]["S"]
         - -> array povprečnih vrednosti za S
         - -> array standardnih deviacij za vrednosti S
      - d[0,1,2...N]["avg_SEIR"]["E"]
         - -> array povprečnih vrednosti za E
         - -> array standardnih deviacij za vrednosti E
      - d[0,1,2...N]["avg_SEIR"]["I"]
         - -> array povprečnih vrednosti za I
         - -> array standardnih deviacij za vrednosti I
      - d[0,1,2...N]["avg_SEIR"]["R"]
         - -> array povprečnih vrednosti za R
         - -> array standardnih deviacij za vrednosti R
      - d[0,1,2...N]["avg_SEIR"]["I_cum"]
         - -> array povprečnih kumulativnih vrednosti I
         - -> array standardnih deviacij za kumulativne vrednosti I
      - d[0,1,2...N]["avg_SEIR"]["Time"]
         - -> array dni
   - d[0,1,2...N]["Infected"]
      - d[0,1,2...N]["Infected"]["max_I"]
         - d[0,1,2...N]["Infected"]["max_I"]["values"]
            - -> array maksimalnih vrednosti I
         - d[0,1,2...N]["Infected"]["max_I"]["mean"]
            - -> povprečna vrednost arraya
         - d[0,1,2...N]["Infected"]["max_I"]["std"]
            - -> standardna deviacija arraya
         - d[0,1,2...N]["Infected"]["max_I"]["freq"]
            - -> array x osi frequency count za array
            - -> array y osi frequency count za array
      - d[0,1,2...N]["Infected"]["max_day"]
         - d[0,1,2...N]["Infected"]["max_day"]["values"]
            - -> array dni ko I doseže vrh
         - d[0,1,2...N]["Infected"]["max_day"]["mean"]
            - -> povprečna vrednost arraya
         - d[0,1,2...N]["Infected"]["max_day"]["std"]
            - -> standardna deviacija arraya
         - d[0,1,2...N]["Infected"]["max_day"]["freq"]
            - -> array x osi frequency count za array
            - -> array y osi frequency count za array
      - d[0,1,2...N]["Infected"]["ep_length"]
         - d[0,1,2...N]["Infected"]["ep_length"]["values"]
            - -> array dni ko I pade na 0
         - d[0,1,2...N]["Infected"]["ep_length"]["mean"]
            - -> povprečna vrednost arraya
         - d[0,1,2...N]["Infected"]["ep_length"]["std"]
            - -> standardna deviacija arraya
         - d[0,1,2...N]["Infected"]["ep_length"]["freq"]
            - -> array x osi frequency count za array
            - -> array y osi frequency count za array
   - d[0,1,2...N]["Network"]
      - d[0,1,2...N]["Network"]["type"]
         - -> tip mreže (SW, SF, ...)
      - d[0,1,2...N]["Network"]["clustering"]
         - -> koeficient gručavosti mreže
      - d[0,1,2...N]["Network"]["path"]
         - -> dolžina povprečne najkrajše poti mreže
      - d[0,1,2...N]["Network"]["modularity"]
         - -> modularnost mreže
      - d[0,1,2...N]["Network"]["degree_dist"]
         - -> lista x osi frequency count za degree mreže
         - -> lista y osi frequency count za degree mreže
      - d[0,1,2...N]["Network"]["opinions"]
         - -> delež vozlov za cepljenje
         - -> delež vozlov proti cepljenju
         - -> delež neodločenih vozlov
         - -> lista z mnenji vozlov (0 -> za, 1 -> neodločen, 2 -> proti)
   - d[0,1,2...N]["Parameters"]
      - d[0,1,2...N]["Parameters"]["beta"]
         - -> beta
      - d[0,1,2...N]["Parameters"]["sigma"]
         - -> sigma
      - d[0,1,2...N]["Parameters"]["gamma"]
         - -> gamma
      - d[0,1,2...N]["Parameters"]["initE"]
         - -> začetno število E
      - d[0,1,2...N]["Parameters"]["N"]
         - -> število oseb
#### dataframe (df) layout:
   - df["Folder"]
      - -> stolpec z vrednostmi 0 do N - 1 (odvisno od števila različnih simulacij N, števila folderjev v SEIR_results), podatki za simulacijo 0 so v d[0] ...
   - df["Type"]
      - -> stolpec z tipi mrež
   - df["Beta"]
      - -> stolpec z vrednostmi beta
   - df["Sigma"]
      - -> stolpec z vrednostmi sigma
   - df["Gamma"]
      - -> stolpec z vrednostmi gamma
   - df["InitE"]
      - -> stolpec z vrednostmi začetnega števila E
   - df["N"]
      - -> stolpec z vrednostmi števila vozlov
   - df["For"]
      - -> stolpec z vrednostmi deleža vozlov za cepljenje
   - df["Against"]
      - -> stolpec z vrednostmi deleža vozlov proti cepljenju
   - df["Undecided"]
      - -> stolpec z vrednostmi deleža neodločenih vozlov

# Vizualizacija
## Slika 1
Izris mreže, kjer barva vozla predstavlja opredeljenost do cepljenja (za cepljenje, proti cepljenju, neodločeni), velikost vozla pa predstavlja število povezav, ki jih ima določen vozel. 
- za cepljenje: zelena barva 
- proti cepljenju: rdeča barva
- neodločeni: oranžna barva

## Slika 2
Prikaz deleža vozlov, ki so za cepljenje, proti cepljenju in prikaz deleža vozlov, ki so neopredeljeni. 

## Slika 3
Spreminjanje števila dovzetnih (S), izpostavljenih (E), okuženih (I) in ozdravljenih/odpornih (R) vozlov v odvisnosti od časa. 

## Slika 4
Animacija spreminjanja števila dovzetnih (S), izpostavljenih (E), okuženih (I) in ozdravljenih/odpornih (R) vozlov v odvisnosti od časa. Potrebna je knjižica matplotlib.animation, od koder vključimo funkciji FuncAnimation in PillowWriter.

## Slika 5
Porazdelitev števila povezav. 
- x os: število povezav
- y os: število vozlov, ki jim pripada določeno število povezav

## Slika 6
Agregacija podatkov. Po več ponovitvah izris povprečnega spreminjanja števila dovzetnih (S), izpostavljenih (E), okuženih (I) in ozdravljenih/odpornih (R) vozlov v odvisnosti od števila iteracij ter izris območja, znotraj katerega se nahajajo omenjene vrednosti z 95% zagotovostjo.