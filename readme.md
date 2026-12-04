# inntroduksjon
jeg startet med å slå av SERVER01 PC-en og satt inn Usb brikken for å starte serven på nytt. Når SERVER01 PC-en ble slått på igjen presset jeg F12 for å komme inn på Bios.Her følger man steg for steg for komme seg vidre.

## Servernavn
Velg Local Server.
Klikk på navnet ved siden av Computer name.
Klikk Change.
Skriv inn ønsket servernavn, for eksempel SERVER01.
Trykk OK.
Start serveren på nytt.

## klientnavn
Åpne klientmaskinen.
 Gå til Settings System About. Velg Rename this PC. 
 Skriv inn ønsket navn, for eksempel CLIENT01.
Start PC-en på nytt.

## Planlegging
IP adresse: 192.168.1.10

subnett Mask: 255.255.255.0

Gateway: 192.168.1.1

Preferred DNS: 192.168.1.10

Alternate DNS: 192.168.1.1

![alt text](<STEG 0 PLANLEGGING.PNG>)

Domene navn: A-NETT.LOCAL

![alt text](<STEG 0 SERVERNAVN OG KLIENTNAVN.PNG>)

# Sjekkepunkt 1

## Steg 1 Navn og IPV4
![alt text](<STEG 1 NAVN OG FAST IPV4.PNG>)

## Steg 2 Installere AD DS og DNS 
![alt text](<STEG 2 INNSTALLASJON AV AD DS OG DNS.PNG>)

## Steg 3 Get-Service DNS,  Get-Service NTDS og NSlookup
start med å kjør som admin for å gjøre disse komandoene i powershell.

![alt text](<STEG 3 Get-SERVICE DNS OG NTDS ny.PNG>)

![alt text](<STEG 3 NSLOOKUP.PNG>)

jeg kjørte kommandoen dcdig i powershell og fikk passed test på alle primary tests

## Steg 4 Undersøk Domenet i Powershell

### Get-ADDomain
![alt text](<STEG 4 GET-ADDOMAIN.PNG>)
### Get-ADForest
![alt text](<STEG 4 GET-ADForest.PNG>)
### (Get-ADDomain).DNSRoot
![alt text](<STEG 4 (GET-ADDOMAIN).DNSRoot.PNG>)
### (Get-ADDomain).DistinguishedName
![alt text](<STEG 4 (GET-ADDOMAIN).DistinguishedName.PNG>)

## Steg 5 Forbedred CLIENT01
 ![alt text](<STEG 5 FORBERED CLIENT01.PNG>)

 ## Steg 6 
 ### Get-ADComputer CLIENT01
![alt text](<STEG 6 GET-ADComputer tiger.PNG>)
### Get-ADComputer CLIENT01 -Properties DistinguishedName
![alt text](<STEG 6 GET-ADComputer tiger -Properties DistinguishedName.PNG>)

# sjekkepunkt 2
### OU struktur 
jeg startet med å klikke på domene navn i Active directory Users and Computers. Deretter "NEW" også oraganizaion unit for å opprette brukerne. 

For å flytte CLIENT01 må jeg inn på computers og opprette en ny OU som heter datamaskiner og legger til CLIENT01.


![alt text](<sjekkpunkt 2 steg 1 OU-struktur.PNG>) 

### Steg 2 Brukere
![alt text](<sjekkpunkt 2 steg 2 brukere admin.PNG>) 
![alt text](<sjekkpunkt 2 steg 2 brukere support.PNG>) 

har gjort test i skjekkpunkt 3 knyttet til felles mappen og grupper med tilgang og ikke tilgang.

# Steg 3 Globale Grupper
her kan vi se alle gruppene i sin egen enhet.

![alt text](<sjekkpunkt 2 steg 3 Globale Grupper.PNG>) 

# skjekkpunkt 3 Gruppebasert Filtilgang og AGDLP

### Steg 1 Domenelokale Ressursgrupper
Legg riktige globale grupper (GG) inn i den tilhørende domenelokale gruppen (DL).

Gi DL-gruppen tilgang til riktig mappe eller ressurs.

Hvorfor? Dette gjør administrasjonen enklere og mer oversiktlig. Du styrer hvem som får tilgang ved å legge brukere i GG-grupper, mens rettighetene styres gjennom DL-gruppene. Da slipper du å tildele rettigheter til hver enkelt bruker.

### Steg 2 – Opprett og del en ressurs
 \\\SERVER01\Users\admin\Desktop\felles mappe

jeg lagde felles mappe for gruppene her er pathen for mappeplasseringen.

![alt text](<FELLES MAPPE TILGANG.PNG>)

### Steg 3 Test både tillatelse og avslag
Først tok jeg en test på en bruker som lagt til i OU-gruppen admin for skjekk om emma.hansen har tilgang på felles mappen. 

![alt text](<test for bruker som er admin og har tilgang.png>)


Jeg valgte å lage testbruker som ola.nordmann for utføre en test som ikke er et medlem av de privilegte gruppene.

 Ved dette logget jeg på ola.nordmann på CLIENT01 skriv inn plassering for felles mappen som ola nordmann ikke har tilgang på.

![alt text](<Test for bruker som ikke skal ha tilgang.png>) 

# Steg 4 Les Rettighetskjeden
### Domenebruker
 en bruker er opprettet i domenet
### Globale grupper
brukeren blir lagt til i en global gruppe som beskriver hvliken avdeling de hører til.
Eksmepler på dette er:
GG-administrasjon
GG-Support
### Domenelokal gruppe
den globale gruppen legges inn i riktig domenelokal gruppe som GG-administrasjon til DL-Felles-Administrasjon-RW og GG-Support til DL-Felles-Support-RW

### Rettigheter 
Den domenelokale gruppen får les og  skrive tilgang (RW) til rikitg delt mappe. 

### Delt mappe 
 \\\SERVER01\Users\admin\Desktop\felles mappe

Kjeden viser hvordan en bruker får tilgang på en delt mappe gjennom grupper i Active directory

# Skjekkpunkt 4 Group Policy og sentral administrasjon

### Steg 1 Lag en tydelig GPO
Startet med å åpene grope policy managerment editor. åpent mappen til administrasjon. Det sammen gjør vi for support.
create a GPO in this domain and link it her. skrev navn på ny GPO. 
 
 edit - policies - admninistrative templates - desktop - desktop - desktop wallpaper også enabled

Deretter legger vi inn path for hvor bildet ligger på mappen til den gruppen som har blit tildelt GPO for. 

### Admin: //server01\Users\admin\Desktop\felles mappe\landscape.jpg
### Support: //server01\Users\support\nature.jpg

### Steg 2  Verifiser fra klienten
![alt text](<gpupdate emma.hansen.png>)

Skrive in gpresult /r i cmd 
![alt text](<gpresult emma.hansen.png>)

### Steg 3 Se på kontosikkerhet
