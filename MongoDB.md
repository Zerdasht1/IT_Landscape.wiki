Inleiding tot MongoDB

MongoDB is een moderne, document-georiënteerde NoSQL‑database die gegevens opslaat in flexibele JSON‑achtige documenten (BSON). In tegenstelling tot relationele databases (zoals SQL Server, MySQL of PostgreSQL) werkt MongoDB zonder vaste tabellen en zonder rigide schema’s.

Het resultaat: sneller ontwikkelen, makkelijker schalen en flexibeler omgaan met data.

Waarom MongoDB? (Voordelen van NoSQL)

1. Flexibel datamodel (schema‑loos)
Je hoeft geen vaste tabellen of kolommen te definiëren.

Elk document kan andere velden bevatten.

Ideaal voor snel veranderende of ongestructureerde data.

2. Hoge schaalbaarheid
MongoDB is gebouwd voor horizontale schaalbaarheid via sharding.

Perfect voor grote datasets en high‑traffic applicaties.

3. Snelle ontwikkeling
JSON‑achtige documenten sluiten perfect aan bij moderne web‑ en mobile‑apps.

Minder tijd kwijt aan migraties en schema‑aanpassingen.

4. Hoge performance
Documenten worden als één geheel opgeslagen → snelle reads.

Indexen, aggregaties en geavanceerde queries zijn ingebouwd.

5. Cloud‑native
MongoDB Atlas biedt automatische scaling, backups, monitoring en security.

Praktische toepassingen van MongoDB
MongoDB wordt gebruikt in situaties waar flexibiliteit, snelheid en schaalbaarheid belangrijk zijn. Enkele typische use‑cases:

Web‑ en mobiele applicaties
Userprofielen

Productcatalogi

Content management systemen

Real‑time data & IoT
Sensor data

Telemetrie

Event logging

Big Data & Analytics
Grote datasets die snel moeten worden opgeslagen en geanalyseerd

Aggregation Framework voor complexe queries

E‑commerce
Producten met variabele eigenschappen

Winkelmandjes

Orders met nested data

Gaming
Player stats

Leaderboards

In‑game events

Social media & messaging
Posts, comments, likes

Chatberichten

Activiteitsfeeds

Samenvatting
MongoDB is een flexibele, schaalbare en moderne NoSQL‑database die ideaal is voor snel veranderende data en high‑performance applicaties.


1. Installatie & Opstarten via Docker Compose
docker-compose.yml
Dit bestand beschrijft de volledige omgeving:

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-29 023607" src="https://github.com/user-attachments/assets/cab783c7-e082-4f62-bf9e-43e86b20dd25" />

Containers starten
Code
docker compose up -d
up = start alle services

-d = in de achtergrond (detached mode)

Controleren of alles draait
Code
docker compose ps
Je ziet:

mongodb → Up

mongo-express → Up

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-29 033219" src="https://github.com/user-attachments/assets/4c6ab252-956e-4bf9-bc68-868a0cf98676" />


2. Mongo Express gebruiken
Dashboard openen
Ga naar:

Code
http://localhost:8081
Log in met:

Gebruikersnaam: admin

Wachtwoord: admin

<img width="400" height="319" alt="Schermafbeelding 2026-05-29 003438" src="https://github.com/user-attachments/assets/7ceba8d0-e581-4577-aee3-9bbd51f83d01" />

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-29 003737" src="https://github.com/user-attachments/assets/b38c08cc-d4fc-4687-b35f-413cd340362d" />

3. Database aanmaken
Vul een naam in, bv. schooldb

Klik op + Create Database


<img width="1919" height="1199" alt="Schermafbeelding 2026-05-29 013349" src="https://github.com/user-attachments/assets/2dd8078c-9150-4577-8bf7-f1cf320d210b" />

4. Collectie aanmaken
Open de database

Vul een naam in, bv. studenten

Klik op Create Collection

<img width="1914" height="1138" alt="Schermafbeelding 2026-05-29 013548" src="https://github.com/user-attachments/assets/e725a38d-24fe-4eb6-b953-3b9fdcc2499d" />


5. Document toevoegen
Open de collectie

Klik op New Document

Voeg JSON toe:

json
{
  "naam": "Ali",
  "leeftijd": 20,
  "studentnummer": 12345
}
Klik op Save

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-29 013902" src="https://github.com/user-attachments/assets/b85bfdb5-5192-42aa-ac7d-d96cdc0ed6a5" />

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-29 013918" src="https://github.com/user-attachments/assets/82340451-4083-400b-b8e9-6b4f385ed9f7" />


6. Document bewerken
Klik op Edit bij het document en pas waarden aan.

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-29 013957" src="https://github.com/user-attachments/assets/cd80aea4-f130-4094-ba67-84630b7792a1" />


7. Back-ups maken
Methode 1 — via mongodump
Code
docker exec mongodb mongodump --out /data/backup
Back-up kopiëren naar je pc:

Code
docker cp mongodb:/data/backup ./backup
Methode 2 — via volume export
Code
docker run --rm -v mongodb_mongodb_data:/data -v ${PWD}:/backup alpine tar czvf /backup/mongodb_backup.tar.gz /data
8. Beheer & Schaalbaarheid
Containers herstarten
Code
docker compose restart
Containers stoppen

Code
docker compose down

Volledige herstart

Code
docker compose down
docker compose up -d
Waarom Docker Compose schaalbaar is
Je kunt eenvoudig extra services toevoegen

Alle configuratie staat in één bestand

Je kunt dezelfde setup op elke machine draaien

Containers starten automatisch in de juiste volgorde

9. Conclusie
Met Docker Compose heb ik een volledig werkende MongoDB‑omgeving opgezet met:

persistente opslag via volumes

een webinterface (Mongo Express)

beheerfuncties zoals back-ups, herstarten en schaalbaarheid

databases, collecties en documenten

Deze setup is stabiel, reproduceerbaar en professioneel — ideaal voor ontwikkeling en testen