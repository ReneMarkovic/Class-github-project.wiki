# Opis modela

Model je večplasten in zajema socialne interakcije v družbi, širjenje epidemije, oblikovanje javnega mnenja ter analizo in vizualizacijo podatkov.

# Mrežni model

V modelu ustvarimo mreže z različnimi topologijami in jih med seboj primerjamo. Preučujemo navadne mreže, naključne mreže, mreže malega sveta in usmerjene ter neusmerjene skalno neodvisne mreže. Za generiranje mrež uporabimo Python knjižnico Networkx.

# SEIR model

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

## Analiza 1

## Analiza 2

## Analiza 3

# Vizualizacija
## Slika 1

## Slika 2

## Slika 3