# ESP32-C6 Wroom-1U N8 - Matter-koordinator

## Jeg vil bruge en esp32-c6 wroom-1U som matter kordinator

Til et stabilt setup som Matter-koordinator (der kræver pålidelig RF-forbindelse og ren strøm til Wi-Fi/Thread-spidser) ville jeg vælge en 2,4 GHz ekstern antenne med U.FL/IPEX1-stik, et 6-pin USB-C power-only stik og en 3,3V LDO på mindst 500 mA hos Mouser Danmark.

### 1. Det rigtige antennevalg

ESP32-C6-WROOM-1U bruger et 1. generations U.FL (IPEX MHF1) stik. Fordi modulet både bruger 2,4 GHz til Wi-Fi 6 og IEEE 802.15.4 (Thread/Zigbee), skal antennen være afstemt til dette bånd.
* Specifikationer: Frekvens på 2,4 GHz (2400–2500 MHz), impedans på 50 Ω og en forstærkning (gain) på omkring 2 dBi (maks. 2,33 dBi for at overholde modulets certificering).
* Anbefalet type hos Mouser: Hvis koordinatoren skal sidde i et kabinet, er en ekstern "rubber duck" pisk-antenne med RP-SMA forbundet via et U.FL til RP-SMA pigtail-kabel det bedste valg for rækkevidde. Alternativt kan du vælge en klæbbar intern 2,4 GHz PCB/FPC-antenne med U.FL-kabel (f.eks. fra Molex eller Taoglas), hvis kabinettet er af plastik.

### 2. USB-stik til strømforsyning

Hvis du udelukkende bruger USB-porten til strøm (og programmerer via UART/JTAG-pins), bør du vælge et 6-pin USB-C "Power Only" hunstik (f.eks. fra GCT som USB4115-03-C eller Same Sky UJC-HP-3-SMT-TR).

* Hvorfor 6-pin: De mangler de fine datapins i midten, hvilket gør dem langt nemmere at lodde i hånden eller med varmluft uden kortslutninger.
* Vigtig detalje til dit diagram: Husk at forbinde CC1 og CC2 til GND gennem hver sin 5,1 kΩ modstand. Uden disse modstande vil en moderne USB-C strømforsyning ikke tænde for de 5V. (Skal du også flashe/debugge direkte gennem USB-C stikket via ESP32-C6's indbyggede USB-JTAG, skal du i stedet vælge et standard 16-pin USB 2.0 Type-C stik og føre D+ og D- til GPIO13 og GPIO12).

### 3. Den rigtige LDO (Spændingsregulator)

ESP32-C6 arbejder ved 3,3V og trækker korte strømspidser på op til 350–400 mA, når radioen sender. Derfor anbefaler Espressif en strømforsyning, der kan levere mindst 500 mA.

* Specifikationer: Fast 3,3V udgang, min. 500 mA udgangsstrøm, lavt spændingsfald (dropout < 500 mV) og hurtig transient-respons.
* Gode valg hos Mouser:
  * AP2112K-3.3 (Diodes Inc.) eller MCP1725-3302E (Microchip): Meget populære og stabile 500–600 mA LDO'er med lavt spændingsfald og minimal støj.
  * AMS1117-3.3 eller AZ1117CH-3.3: Klassiske, billige og robuste 800 mA–1 A regulatorer i SOT-223 hus, som er nemme at lodde. De har et højere spændingsfald (ca. 1,1V), men fungerer helt fint fra en 5V USB-forsyning.
* Husk afkobling: Placer en 10 µF og en 100 nF keramisk kondensator helt tæt på både indgangen og udgangen af LDO'en (samt tæt på ESP32-C6's 3V3-pin), så radioens strømspidser ikke får modulet til at genstarte (brownout).

Hvis du fortæller mig:

* Om du ønsker data/programmering via USB-C eller kun strøm
* Om enheden skal sidde i et kabinet
* Om du lodder i hånden (SMD-størrelse)

Kan jeg finde de konkrete varenumre (MPN) direkte fra Mouser.

## jeg vil bruge data og programering via usb-c, antenne skal være udvendig på kabinet, jeg vil lodde med varmeplade og loddepaste plaseret med hjælp fra stensil

Med varmeplade, stensil og behov for USB-data + udvendig antenne kan du bruge helt rene SMD-komponenter uden besvær. Her er de konkrete komponenter, jeg vil vælge hos Mouser Danmark, samt vigtige detaljer til dit printlayout.

### 1. Udvendig antenne og kabel (2 dele)

Til en gennemføring i kabinetvæggen bør du bruge en standard RP-SMA bulkhead-gennemføring (med møtrik og spændeskive) kombineret med en 2,4 GHz pisk-antenne.

* Pigtail-kabel (U.FL til RP-SMA Bulkhead): TE Connectivity / Linx 080-0013 (Mouser nr. 741-080-0013) eller Taoglas CAB.718 (Mouser nr. 960-CAB718 – bemærk denne er almindelig SMA, så brug en SMA-antenne til den). Til RP-SMA-antennen nedenfor passer 080-0013 (105 mm, 1,13 mm coax, RP-SMA hun-bulkhead).
* Udvendig antenne (RP-SMA han): Taoglas GW.26.0152 (Mouser nr. 960-GW260152) – en vinklet 2,4 GHz monopol-pisk med RP-SMA hanstik, der kan drejes lodret på siden af kabinettet. Alternativt TE Connectivity ANT-2.4-CW-RH-RPS (Mouser nr. 712-ANT-2.4-CW-RH), hvis du foretrækker en helt kompakt "stubby" antenne på under 2 cm.

### 2. USB-C stik til strøm og data

Når du bruger stencil og varmeplade, er et 16-pin USB 2.0 Type-C stik med "gull-wing" ben (synlige ben på ydersiden) nemmest at inspicere og evt. rette til efter lodning.

* USB-C Stik: GCT USB4105-GF-A (Mouser nr. 640-USB4105-GF-A). Det er et 16-pin USB 2.0 hunstik med through-hole monteringsben til skærmen (giver høj mekanisk styrke, når du sætter kablet i og ud) og SMD-ben til strøm og data.
* Tilslutning på printet:
  * CC1 (A5) og CC2 (B5): Hver sin 5,1 kΩ modstand til GND (f.eks. i 0603-størrelse).
  * D+ (A6 og B6 kortsluttet) og D- (A7 og B7 kortsluttet): Føres direkte til ESP32-C6's indbyggede USB-JTAG/Serial pins (GPIO13 for D+ og GPIO12 for D-).
  * ESD-beskyttelse (anbefalet): Sæt evt. en lille USBLC6-2SC6 (SOT-23-6) på D+/D- og VBUS tæt ved stikket, så statisk elektricitet ikke skader ESP32-C6.

### 3. Spændingsregulator (LDO)

Til stensil og varmeplade er et SOT-23-5 (SOT-25) hus ideelt – benafstanden (0,95 mm) giver sjældent loddebroer, og chippen centrerer sig selv pænt under reflow.

* LDO: Diodes Incorporated AP2112K-3.3TRG1 (Mouser nr. 621-AP2112K-3.3TRG1). Den leverer 600 mA kontinuerligt ved 3,3V, har meget lav støj og et spændingsfald på kun 250 mV.
* Støttekomponenter (0603 eller 0805 SMD):
  * Indgang (VIN til GND): 1 stk. 10 µF (min. 10V rating, X5R/X7R) + 1 stk. 100 nF keramisk kondensator.
  * Udgang (VOUT til GND): 1 stk. 10 µF + 1 stk. 100 nF helt tæt på LDO'en, samt yderligere 10 µF + 100 nF helt tæt på ESP32-C6-modulets 3V3-pin.
  * Enable (EN-pin på AP2112K): Forbindes direkte til VIN (5V), så regulatoren altid er tændt.

### Et hurtigt tip til stensil og varmeplade

ESP32-C6-WROOM-1U har en stor termisk GND-pad under bunden. I dit stensil-design bør du opdele loddepastaen på denne center-pad i et gitter af små firkanter (f.eks. 50–60 % dækning) i stedet for én stor flade. Hvis der kommer for meget loddepasta under midten, vil modulet "flyde" ovenpå tinnet, så de yderste pins ikke får ordentlig kontakt.

Har du brug for hjælp til boot/reset-kredsløbet (knapper og pull-up/down modstande på IO8, IO9 og EN), så du er sikker på, at ESP32-C6 går rigtigt i flash-mode via USB-C?

## skal der nogen beskyttelse på usb tilslutningen

Ja, du bør som minimum tilføje ESD-beskyttelse på datalinjerne og en sikring på strømforsyningen. Da din Matter-koordinator er forbundet med et USB-kabel, er den sårbar over for statisk elektricitet (ESD), når du sætter kablet i og ud, samt spændingsspidser fra strømforsyningen.

Når du alligevel bruger stencil og varmeplade, koster komponenterne kun få kroner og fylder næsten ingenting på printet. Her er den anbefalede beskyttelse opdelt efter vigtighed:

### 1. ESD-beskyttelse (Vigtigst – beskytter ESP32-C6)

D+ og D- går direkte ind i ESP32-C6-chippen (GPIO12 og GPIO13). Uden beskyttelse kan et enkelt lille stød af statisk elektricitet ødelægge USB-interfacet i chippen.

* Komponent: USBLC6-2SC6 (STMicroelectronics, Mouser nr. 511-USBLC6-2SC6).
* Hus: SOT-23-6 (nem at lodde med stencil).
* Funktion: Den er skræddersyet til USB 2.0 og indeholder både TVS-dioder til D+ og D- samt en beskyttelsesdiode til VBUS (5V). Placer den så tæt på USB-C stikket som muligt, før banerne løber videre til ESP32-C6.

### 2. Overstrøms- og spændingsbeskyttelse på VBUS (5V)

En Matter-koordinator står tændt 24/7. Hvis der opstår en kortslutning på dit print, beskytter en sikring din computer eller USB-strømforsyning.

* Polyfuse (selv-nulstillende sikring): En 500 mA eller 750 mA PTC-sikring i 0805- eller 1206-størrelse (f.eks. Littelfuse 0805L050WR, Mouser nr. 576-0805L050WR) placeret lige efter USB-stikkets VBUS-pin.
* TVS-diode (overspænding): Hvis du ikke bruger USBLC6-2SC6 (som allerede har VBUS-beskyttelse indbygget), bør du sætte en 5V TVS-diode (f.eks. SMF5.0A, Mouser nr. 821-SMF5.0A) mellem VBUS og GND efter sikringen til at fange spændingsspidser fra billige USB-opladere.

## 3. Beskyttelse af skærmen (Shield)

På USB-C stikket sidder de store monteringsben til metalkappen (Shield).
* Forbind Shield direkte til GND på printet (eller via en 1 MΩ modstand parallelt med en 4,7 nF kondensator til GND, hvis du vil undgå jordsløjfer mellem PC og strømforsyning, men direkte til GND er standard og helt fint til et lille modul).

## Anbefalet rækkefølge på printet (fra USB-stikket og ind)

1. USB-C stik (med 5,1 kΩ på CC1 og CC2 til GND)
2. USBLC6-2SC6 (tættest muligt på stikket på D+, D- og VBUS)
3. 500 mA Polyfuse (i serie på 5V-linjen)
4. AP2112K-3.3 LDO (med indgangs- og udgangskondensatorer)
5. ESP32-C6-WROOM-1U

Skal vi tage et kig på strapping-pins (IO8, IO9, IO15) og EN-kredsløbet næste gang, så du er sikker på, at din koordinator altid booter stabilt efter strømsvigt og nemt kan flashes?

* Parts
  * 2479774-1
    * Mouser No: 571-2479774-1
    * Description: USB Connectors USB-C Charge Only Receptacle,6 Pin, Top Mount, 1u GF
    * Datasheet: [2479774-1 Datasheet (PDF)](https://www.mouser.dk/datasheet/3/80/46/ENG_DS_dnd_fly_usb_type_c_charge_only_en_0324_2404.pdf)
  * TLV77533PDRVR
    * Mouser No: 595-TLV77533PDRVR
    * Description: LDO Voltage Regulators 500mA, small-size, high-PSRR low-dropout (LDO) regulator with enable
    * Datasheet: [TLV77533PDRVR Datasheet](https://www.ti.com/lit/gpn/tlv775)
    * Package/Case:	WSON-6
  * USBLC6-2SC6
    * Mouser No: 511-USBLC6-2SC6
    * Description: ESD Protection Diodes / TVS Diodes ESD Protection Low Cap
    * Datasheet: [USBLC6-2SC6 Datasheet (PDF)](Datasheet:
 USBLC6-2SC6 Datasheet (PDF))
  * 576-0805L050WR
    * Mouser No: 576-0805L050
    * Description: Resettable Fuses - PPTC 0.50A 6V 0805
    * Datasheet: [0805L050WR Datasheet](https://www.littelfuse.com/assetdocs/resettable-ptcs-0805l-datasheet?assetguid=3B1FA5DC-24AA-4363-B543-EDB057C2FFFA)
  * 821-SMF5.0A
    * Mouser No: 821-SMF5.0ARQG
    * Description: ESD Protection Diodes / TVS Diodes 200W, 6.7V, 5%, Unidirectional, TVS
    * Datasheet: [SMF5.0A Datasheet](https://www.taiwansemi.com/assets/datasheet/pdf.php?pn=SMF5.0A)
    * Package/Case:	SOD-123-2
  * ESP32-C6-WROOM-1U-N8
    * Mouser No: 356-ESP32C6WROOM1UN8
    * Description: Multiprotocol Modules 8 MB (Quad SPI), 32-bit RISC-V Embedded Module
    * Datasheet: [ESP32-C6-WROOM-1U-N8 Datasheet (PDF)](https://www.mouser.com/catalog/specsheets/Espressif%20Systems_7-11-2023_esp32-c6-wroom-1_wroom-1u_datasheet_en.pdf?_gl=1*pqsrj9*_gcl_aw*R0NMLjE3OTc4NjAwOTMuQ2p3S0NBaUF1YVBaQmhCWEVpd0FZTnV2dW9USjY2RFlrQ2NPV2xNSWVyZkhCRlY5dVVYWTZSNDJEWVlva0RMUHRMYUY3dHVNbXc5SGVob0NLZ2NRQXZEX0J3RQ..*_gcl_au*NjE0ODEyMDI2LjE3OTUyODI0NzguMTY4OTA5MTg0OC4xNzk3OTU0ODkzLjE3OTc5NTU1MTU.*_ga*MjEwMTgzNzIzNC4xNzQ0NDQ0MzU5*_ga_15W4STQT4T*czE3OTc5NTQ1ODQkbzgyJGcxJHQxNzk3OTU1Njk4JGo1NyRsMCRoMA..)
  * GSNANOT000103
    * Mouser No: 611-GSNANOT000103
    * Description: Tactile Switches NANOT 240 AS
    * Datasheet: [GSNANOT000103 Datasheet](https://www.littelfuse.com/assetdocs/littelfuse-c-k-tactile-nanot-series-datasheet?assetguid=8c2a677c-4c5f-4782-9cd8-53ea1bba085b)