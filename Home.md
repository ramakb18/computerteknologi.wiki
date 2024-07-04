Welcome to the computerteknologi wiki!
i faget computerteknologi fik vi et opgave hvor der skulle vi dimensionere en arbejdsstation eller server. Hvor efter skulle vi installere og administrere en virtualiseringsplatform og sammensat konfigurer en arbejdsstation eller server med en hardware RAID controller. 
I undersøgelsen af de to forskellige virtualiseringsplatform, havde også skrevet forskellen på Hyper v VM og Docker, og stort set de betjener begge forskellige segmenter af IT-verdenen baseret på applikationer. Det er op til et virksomhed eller en organisation for at vælge, hvilken man skal vælge ud fra, hvad der passer dem bedst. Hvor Docker hjælper med at køre flere forekomster af den samme applikation, hvorimod Hyper v VM hjælper med at køre flere forekomster af flere applikationer.  
 
Docker giver også mange avancerede sikkerhedskontroller. Omvendt, da en VM kører et helt operativsystem, er der et ekstra niveau af isolation, når du kører applikationer. VM ‘er tilbyder højere sikkerhed, så længe operativsystemet har strenge sikkerhedsforanstaltninger på plads.
Selvom Docker yder support og isolering på tværes platforme, giver Hyper-V ægte virtualisering over værts-OS og skaber grænse over gæste-OS, der beskytter sikkerhedstruslerne, ressource-hogging på værts-OS.

I opgaven jeg undersøgt og afprøve Microsoft Hyper-V som virtualiseringsplatform samt Docker/container begrebet. Og dokumentere helle processet som var både installation og konfiguration af Hyper-V, oprette virtuelle maskiner i et isoleret netværk, samt installere og teste Docker containere.
Jeg har oprettet et isoleret netværk med to virtuelle maskiner og testet netværkskommunikationen mellem dem.
Derudover har jeg installeret og konfigureret Docker containere, herunder en WordPress installation. Opgaven har givet mig en praktisk forståelse af virtualisering og containerisering, som er essentielle færdigheder i moderne IT infrastruktur.  


Clientside-programmering,
Client server modellen, datatransport og http:
 
Webprogrammering handler om såkaldte client-server model, en model der er i princippet er meget enkel. Modellen benytter sig af en eller flere server der kan tilgås via netværksforbindelser fra en eller flere clienter, hvor der findes forskellige netværksprotokoller som vi kan benytte os af. En netværksprotokol eller standard kan server og client ikke forstå hinanden. 
I webprogrammering er den anvendte transport protokol er næsten altid http som stå for Hyper Text Transfor Protokol. Al kommunikation mellem server og client indledes altid af clienten. Det er aldrig serveren der indleder kommunikationen. 

Illustrationen nedenfor er et eksempel på en client der sender en række requests til flere forskellige server.  
 
 
Struktur, layout, flow og semantik:
Blok elementer:
Placerer vi flere blok elementer efter hinanden, vil de typisk blive stakket i en nedadgående stak, det første element øverst, de efterfølgende nedenunder, også selv om der sagtens kunne være plads til at placere elementerne side om side.
 Blok-elementer tillader ikke at der placeres andre elementer ved siden af, hverken til venstre eller til højre. Blokelementer starter altid på en ny linie.

Inline elementer:
Inline-elementer starter ikke nødvendigvis på en ny linie og optager kun den plads der er nødvendig for at vise indholdet.
Det betyder, at hvis vi placerer flere inline elementer efter hinanden vil de placere sig side om side så længe der er plads til det. Når der ikke er mere plads vil næste element rykke ned på en ledig plads nedenunder.



