
# Inleiding tot mijn gekozen CMS: Drupal

## Welk CMS heb ik gekozen en waarom?

Voor mijn project heb ik gekozen voor Drupal, een krachtig en flexibel open‑source Content Management Systeem (CMS).  
Drupal is ideaal voor projecten waarbij gestructureerde content, custom content types, modules en uitbreidbaarheid belangrijk zijn.

Ik koos Drupal omdat het:

- zeer geschikt is voor complexe websites met veel structuur  
- werkt met content types, wat perfect past bij het bouwen van een CV‑pagina  
- een grote community heeft met duizenden modules  
- professioneel gebruikt wordt door grote organisaties wereldwijd  

## Wat is Drupal?

Drupal is een open‑source CMS waarmee je websites en webapplicaties kunt bouwen en beheren.  
Het is extreem flexibel en schaalbaar, en wordt gebruikt voor alles van kleine websites tot grote enterprise‑platformen.

### Belangrijke kenmerken

- volledig gratis en open‑source  
- uitbreidbaar met duizenden modules  
- zeer sterk in rollen en rechten  
- geschikt voor meertalige websites  
- gebouwd voor gestructureerde content via content types, taxonomieën en views  



## Belangrijkste concepten van Drupal

### 1. Content Types

Content types zijn de bouwstenen van Drupal.  
Je bepaalt zelf welke velden een bepaald type content bevat.  
Voor mijn project heb ik een eigen content type **“CV”** aangemaakt.

### 2. Modules

Drupal heeft duizenden community‑modules die extra functionaliteit toevoegen, zoals:

- formulieren  
- theming  
- views  
- media‑beheer  

### 3. Editors

Drupal gebruikt de ingebouwde WYSIWYG‑editor CKEditor, die ondersteunt:

- opmaak  
- afbeeldingen  
- links  
- HTML‑ondersteuning  

### 4. Achterliggende programmeertaal

Drupal is gebouwd in PHP en werkt met databases zoals:

- MySQL  
- MariaDB  
- PostgreSQL  

Het volgt moderne PHP‑standaarden en gebruikt Symfony‑componenten.

### 5. Thema’s

Drupal ondersteunt thema’s om de look & feel van je website aan te passen. Je kunt:

- standaardthema’s gebruiken (zoals Olivero)  
- community‑thema’s installeren (zoals Bootstrap Barrio)  
- volledig eigen thema’s bouwen  

## Populaire websites die Drupal gebruiken

Drupal wordt wereldwijd gebruikt door grote organisaties, waaronder:

- Overheden (zoals de Autoriteit Persoonsgegevens)  
- Onderwijsinstellingen (zoals Princeton University)  
- Gezondheidszorgplatformen  
- E‑commerce en enterprise websites  

Dit toont aan dat Drupal betrouwbaar, veilig en schaalbaar genoeg is voor professionele toepassingen.

## Waarom Drupal geschikt was voor mijn project

Voor mijn opdracht moest ik:

- een CMS kiezen  
- een eigen CV‑pagina bouwen  
- gebruikmaken van content types  
- een custom thema toepassen  

Drupal is hiervoor ideaal omdat:

- je eigen content types kunt maken (zoals “CV”)  
- je velden kunt toevoegen voor structuur  
- je thema’s kunt installeren voor een professionele uitstraling  
- het CMS zeer flexibel is voor uitbreidingen  

---

# Opstart‑instructies voor Drupal via Docker

In dit project gebruik ik Drupal als CMS, en ik start het systeem op via Docker Compose. Dankzij Docker kan Drupal snel en betrouwbaar draaien zonder handmatige installatie van PHP, MariaDB of webservers.

Hieronder toon ik de stappen die ik gebruik om Drupal op te starten.

---

## 1. Docker‑omgeving starten

Ik open PowerShell in de map waar mijn `docker-compose.yml` staat en start de containers met:

```
docker compose up -d
```

Dit commando:

- maakt de Docker‑netwerken aan  
- maakt de volumes aan  
- start de databasecontainer  
- start de Drupal‑container  

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-27 160421" src="https://github.com/user-attachments/assets/b7abf057-2ad5-4207-81fe-5718f452329b" />


## 2. Drupal‑installatie openen

Wanneer de containers draaien, open ik mijn browser en ga ik naar:

```
http://localhost:8080
```

Hier start automatisch de Drupal‑installatiewizard.

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-26 230903" src="https://github.com/user-attachments/assets/66ff28cb-6295-4ce3-b14e-12c24906507a" />



## 3. Taal selecteren

Ik kies Nederlands als taal en klik op Opslaan en doorgaan.

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-26 230903" src="https://github.com/user-attachments/assets/0470854a-9f37-4b6b-ad05-ac476c659250" />


## 4. Installatieprofiel kiezen

Ik kies het profiel Standaard, omdat dit de meest gebruikte functionaliteiten bevat.

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-26 230916" src="https://github.com/user-attachments/assets/80eed2d8-9464-47b8-a4d1-63f9d69d3655" />



## 5. Database instellen

Ik vul de databasegegevens in die in mijn Docker‑compose zijn ingesteld:

- Databasenaam: drupal  
- Gebruikersnaam: drupal  
- Wachtwoord: drupal  
- Host: db 
- Poort: 3306

Daarna klik ik op **Opslaan en doorgaan**.

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-26 230947" src="https://github.com/user-attachments/assets/e16f237a-43a8-4376-8b64-db752f20383c" />


<img width="1919" height="1199" alt="Schermafbeelding 2026-05-26 230957" src="https://github.com/user-attachments/assets/6a152f19-d83a-4449-9975-9456f11bbe78" />


## 6. Drupal installeren

Drupal installeert nu automatisch alle modules.  
Dit proces duurt enkele minuten.

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-26 231010" src="https://github.com/user-attachments/assets/57bc1a43-34ba-4055-9405-9758bd23777e" />



## 7. Vertalingen installeren

Drupal downloadt en installeert automatisch de Nederlandse vertalingen.

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-26 231034" src="https://github.com/user-attachments/assets/8ee1189f-ed76-479c-aa44-6dcd3cb8f411" />



## 8. Website instellen

Ik vul de basisgegevens van mijn website in:

- Websitenaam: Zerdasht 
- E-mailadres: zerdasht.farho@student.ucll.be
- Tijdzone: Brussels

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-26 231347" src="https://github.com/user-attachments/assets/c4880fda-f8b0-4cf3-bd21-b4f522ec6cf8" />



## 9. Beheerdersaccount aanmaken

Ik maak mijn admin‑account aan met:

- Gebruikersnaam  
- Wachtwoord  
- E-mailadres  

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-26 231400" src="https://github.com/user-attachments/assets/cf586b61-ab26-4fbb-871c-f7b03c16cb5d" />



<img width="1918" height="1199" alt="Schermafbeelding 2026-05-26 231418" src="https://github.com/user-attachments/assets/4cdd8348-dc9c-4c0d-8555-ea30f50a1040" />



## 10. Installatie voltooid

Wanneer alles klaar is, toont Drupal een bevestiging:

“Gefeliciteerd, u heeft Drupal geïnstalleerd!”

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-26 231757" src="https://github.com/user-attachments/assets/b6e933cc-d544-4165-adee-fd011f85f1a2" />


# Hulpbronnen bij problemen

✔️ Drupal documentatie  
[https://www.drupal.org/docs](https://www.drupal.org/docs)  

✔️ Docker documentatie  
[https://docs.docker.com/](https://docs.docker.com/)  

✔️ Drupal installatiehandleiding  
`https://www.drupal.org/docs/installing-drupal` [[(drupal.org in Bing)](https://www.bing.com/search?q=%22https%3A%2F%2Fwww.drupal.org%2Fdocs%2Finstalling-drupal%22)](https://www.bing.com/search?q="https%3A%2F%2Fwww.drupal.org%2Fdocs%2Finstalling-drupal")  

✔️ StackOverflow (Drupal + Docker problemen)  
`https://stackoverflow.com/questions/tagged/drupal` [[(stackoverflow.com in Bing)](https://www.bing.com/search?q=%22https%3A%2F%2Fstackoverflow.com%2Fquestions%2Ftagged%2Fdrupal%22)](https://www.bing.com/search?q="https%3A%2F%2Fstackoverflow.com%2Fquestions%2Ftagged%2Fdrupal")  

---

# **Jouw CV‑pagina**

In dit onderdeel beschrijf ik hoe ik mijn CV‑pagina heb opgebouwd in Drupal.  
Voor elk veld heb ik dezelfde stappen uitgevoerd: een veld toevoegen, het juiste veldtype kiezen, de instellingen opslaan en daarna het veld invullen op de uiteindelijke CV‑pagina.

---

## **1. Content type “CV” openen**

Ik ga naar:

**Beheren → Structuur → Inhoudstypen → CV → Velden beheren**

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-26 234534" src="https://github.com/user-attachments/assets/3667c2af-477a-46e8-856c-4313f7ea3743" />



## 2. Nieuw veld toevoegen

Voor elk onderdeel van mijn CV klikte ik op:

+ Een nieuw veld aanmaken

Daarna koos ik het juiste veldtype:

- Naam → Tekst (plat)  
- Introductie → Tekst (plat, lang)  
- Vaardigheden → Tekst (plat, lang)  
- Opleiding → Tekst (plat, lang)  
- Werkervaring → Tekst (plat, lang)  
- Contact → E‑mail  

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-26 234545" src="https://github.com/user-attachments/assets/9941ab2b-3106-45bc-b3ee-5a7359f4ad6f" />


## **3. Veldinstellingen configureren**

Na het kiezen van het veldtype kwam ik op het instellingen‑scherm.  
Hier liet ik bijna alles standaard staan:

- Toegestane aantal waarden: **1**  
- Helptekst: **leeg**  
- Verplicht veld: **optioneel**  

Daarna klikte ik op **Instellingen opslaan**.

---

## **4. Alle velden aanmaken**

Ik heb deze stappen voor elk veld opnieuw uitgevoerd:

- Nieuw veld aanmaken  
- Veldtype kiezen  
- Instellingen opslaan  

---

## **5. CV‑pagina invullen**

Wanneer alle velden klaar waren, ging ik naar:

**Inhoud → Inhoud toevoegen → CV**

Daar vulde ik mijn volledige CV in:

- Naam  
- Introductie  
- Vaardigheden  
- Opleiding  
- Werkervaring  
- Contact  


## **6. Eindresultaat bekijken**

Na het opslaan kreeg ik mijn volledige CV‑pagina te zien, opgebouwd met alle velden die ik zelf heb aangemaakt.

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-27 154116" src="https://github.com/user-attachments/assets/fa8701b6-8c64-4dca-afd3-0ee9aa70e812" />


<img width="1919" height="1199" alt="Schermafbeelding 2026-05-27 154127" src="https://github.com/user-attachments/assets/86d78c37-6cda-463c-9076-a33d2d4714c6" />


## **Belangrijke opmerking**

Bij het aanmaken van elk veld heb ik telkens exact dezelfde stappen uitgevoerd:

- Nieuw veld aanmaken  
- Veldtype kiezen  
- Instellingen opslaan  
- Terug naar veldenlijst  
- Volgend veld aanmaken  

Dit toont aan dat Drupal werkt met een gestructureerde en herhaalbare workflow, wat ideaal is voor het bouwen van een CV‑pagina.

