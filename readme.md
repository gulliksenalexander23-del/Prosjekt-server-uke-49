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
