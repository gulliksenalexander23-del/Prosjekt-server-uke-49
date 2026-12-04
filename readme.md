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

### Steg 3 Globale Grupper
her kan vi se alle gruppene i sin egen enhet.

![alt text](<sjekkpunkt 2 steg 3 Globale Grupper.PNG>) 

# skjekkpunkt 3 Gruppebasert Filtilgang og AGDLP

### Steg 1 Domenelokale Ressursgrupper
Legg riktige globale grupper (GG) inn i den tilhørende domenelokale gruppen (DL).

Gi DL-gruppen tilgang til riktig mappe eller ressurs.

Hvorfor? Dette gjør administrasjonen enklere og mer oversiktlig. Du styrer hvem som får tilgang ved å legge brukere i GG-grupper, mens rettighetene styres gjennom DL-gruppene. Da slipper du å tildele rettigheter til hver enkelt bruker.

### Steg 2 – Opprett og del en ressurs
 \\\SERVER01\Users\admin\Desktop\felles mappe

jeg lagde felles mappe for gruppene her er pathen for mappeplasseringen. ved dette gikk jeg inn på share advanced shareing gokjente for everyone sånn at filmappen git tilgang for gruppen. videre logget jeg på cliten pc-en for å legge til nettverkspasseringen i filutforsker sånn at vi får tilgang mellom server pc-en og client pc-en når det gjelder delte filmapper.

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
alle i en gruppe har blitt satt til et felles passord for kunne gjøre det enklere å logge seg på. gjennom sikkerhet i dette tilfelle er det lettere ha det sånn. 

om man skulle øke sikkerheten vil man nok lagt til et passord for hver enkel person i hver gruppe. dette passordet kunne ha gjort at man måtte skrive inn passordet men om man skriver det feil x antall gang så må man vente x anntall minutter.

# Sjekkpunkt 5 – logging, sikkerhet og systematisk feilsøking

### Steg 1 Event viewer
Brukte SERVER01 pc-en til å søke etter event viewer. i event vieser valgte jeg security for skjekke logg inn på noha berg som jeg logget på med CLIENT01 PC-en.

![alt text](<noha.berg event viewer.PNG>)
 her kan vi se når han logget på, når hendelsen har skjedd og om han lykkes for å logge på.

 ### Steg 2 Enkel sikkerhetskontroll
 
### Windows Firewall-profil
Jeg kontrollerte Windows Firewall på CLIENT01. Brannmuren er aktivert på alle tre profilene. Ingen endringer er nødvendig.

 ![alt text](<firewall profile.PNG>)

### Passord-/kontolåsepolicy
Jeg kontrollerte domenets passordpolicy. Policyen krever minimum 7 tegn og har en kontolåsepolicy.

![alt text](<domain password.PNG>) 

### at vanlige brukere ikke er lokale administratorer på CLIENT01
![alt text](<whoami groups.png>)
![alt text](<admin access.PNG>)
### **Valgt funn: Den ekstra brukerkontoen** **admin**

#### **Begrunnelse for å endre:**

1. **Sikkerhetsrisiko (Økt angrepsflate):** Å ha en ekstra lokal administratorkonto som heter admin ved siden av den innebygde Administrator \-kontoen er en vanlig sårbarhet. Hvis admin\-kontoen har et svakt eller gjenbrukt passord, kan angripere bruke den til å skaffe seg full tilgang til maskinen eller bevege seg videre i nettverket.

2. **Prinsippet om minste tilgang (Least Privilege):** I et Active Directory-domene skal daglig administrasjon utføres via domenegrupper (som `Domain Admins`) eller personlige admin-kontoer[1]. En generell lokal `admin`\-konto er normalt overflødig.

#### **Anbefalt handling:**

* **Fjern tilgangen:** Fjern `admin`\-brukeren fra den lokale administratorgruppen i `cmd` med kommandoen:

```
net localgroup Administrators admin /delete

```

### **Unntak (Når det kun bør DOKUMENTERES):**

Dersom admin er en **spesifikk testbruker** eller en dedikert konto du bevisst opprettet for en spesiell oppgave i lab-miljøet ditt, skal du **bare dokumentere det**:

### Loggfør *hvorfor*
 admin\-kontoen har administratortilgang, hvem som eier den, og at dette er en midlertidig avvik fra standardkonfigurasjonen i lab-miljøet.

 # Steg 3 – kontrollert feil
 Kontrollert feil
Feiltype: Feil DNS-konfigurasjon på CLIENT01.

1. Symptom
CLIENT01 hadde problemer med å finne domenekontrolleren og kommunisere med Active Directory.

2. Hypotese
Jeg mistenkte at klientmaskinen brukte feil DNS-server. Active Directory er avhengig av riktig DNS-konfigurasjon for å finne domenekontrolleren.

3. Test
Jeg åpnet CMD på CLIENT01 og kjørte ipconfig /all for å undersøke DNS-innstillingene.

Deretter testet jeg domenenavnet med nslookup.

4. Funn
Jeg fant ut at CLIENT01 brukte feil DNS-server. Klienten pekte ikke på DNS-serveren til domenekontrolleren.

5. Løsning
Jeg endret DNS-innstillingen på CLIENT01 slik at den brukte IP-adressen til domenekontrolleren som DNS-server.

6. Ny test
Etter endringen kjørte jeg ipconfig /all på nytt for å kontrollere DNS-innstillingen.

Jeg testet også med nslookup og nltest /dsgetdc for å kontrollere at klienten kunne finne domenekontrolleren.

Resultat: 
### før feilen retters
![alt text](image.png)

### test av feilen 
![alt text](<A-NETT nslookup feil på dns.png>)

### løsnig av dns 
![alt text](<dns endring for test av domene.png>)

### ipconfig / all etter endring av dns 

![alt text](<ipconfig all etter ering av dns.png>)

### nslookup etter endring av dns

![alt text](<nslookup etter dns endring .png>)

### funn av domenekontroller 

![alt text](<nltest dsgetdc funnet domenekontroller.png>)

Konklusjon
Feilen skyldtes feil DNS-konfigurasjon på CLIENT01. Etter at DNS-innstillingen ble rettet, gjennomførte jeg nye tester for å kontrollere at klienten kunne finne domenekontrolleren. Dette bekreftet at tiltaket fungerte.