# inleiding tot mongodb

mongodb is een moderne, document-georiënteerde nosql‑database die gegevens opslaat in flexibele json‑achtige documenten (bson). in tegenstelling tot relationele databases (zoals sql server, mysql of postgresql) werkt mongodb zonder vaste tabellen en zonder rigide schema’s.

het resultaat: sneller ontwikkelen, makkelijker schalen en flexibeler omgaan met data.

## waarom mongodb? (voordelen van nosql)

### 1. flexibel datamodel (schema‑loos)
- je hoeft geen vaste tabellen of kolommen te definiëren.  
- elk document kan andere velden bevatten.  
- ideaal voor snel veranderende of ongestructureerde data.

### 2. hoge schaalbaarheid
- mongodb is gebouwd voor horizontale schaalbaarheid via sharding.  
- perfect voor grote datasets en high‑traffic applicaties.

### 3. snelle ontwikkeling
- json‑achtige documenten sluiten perfect aan bij moderne web‑ en mobile‑apps.  
- minder tijd kwijt aan migraties en schema‑aanpassingen.

### 4. hoge performance
- documenten worden als één geheel opgeslagen → snelle reads.  
- indexen, aggregaties en geavanceerde queries zijn ingebouwd.

### 5. cloud‑native
- mongodb atlas biedt automatische scaling, backups, monitoring en security.

## praktische toepassingen van mongodb

mongodb wordt gebruikt in situaties waar flexibiliteit, snelheid en schaalbaarheid belangrijk zijn. enkele typische use‑cases:

### web‑ en mobiele applicaties
- userprofielen  
- productcatalogi  
- content management systemen  

### real‑time data & iot
- sensor data  
- telemetrie  
- event logging  

### big data & analytics
- grote datasets die snel moeten worden opgeslagen en geanalyseerd  
- aggregation framework voor complexe queries  

### e‑commerce
- producten met variabele eigenschappen  
- winkelmandjes  
- orders met nested data  

### gaming
- player stats  
- leaderboards  
- in‑game events  

### social media & messaging
- posts, comments, likes  
- chatberichten  
- activiteitsfeeds  

## samenvatting

mongodb is een flexibele, schaalbare en moderne nosql‑database die ideaal is voor snel veranderende data en high‑performance applicaties.

# 1. installatie & opstarten via docker compose

## docker-compose.yml
dit bestand beschrijft de volledige omgeving:

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-29 023607" src="https://github.com/user-attachments/assets/cab783c7-e082-4f62-bf9e-43e86b20dd25" />

## containers starten

```
docker compose up -d
```

- up = start alle services  
- -d = in de achtergrond (detached mode)

## controleren of alles draait

```
docker compose ps
```

je ziet:

- mongodb → up  
- mongo-express → up  

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-29 033219" src="https://github.com/user-attachments/assets/4c6ab252-956e-4bf9-bc68-868a0cf98676" />

# 2. mongo express gebruiken

## dashboard openen

ga naar:

```
http://localhost:8081
```

log in met:

- gebruikersnaam: admin  
- wachtwoord: admin  

<img width="400" height="319" alt="Schermafbeelding 2026-05-29 003438" src="https://github.com/user-attachments/assets/7ceba8d0-e581-4577-aee3-9bbd51f83d01" />

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-29 003737" src="https://github.com/user-attachments/assets/b38c08cc-d4fc-4687-b35f-413cd340362d" />

# 3. database aanmaken

- vul een naam in, bv. **schooldb**  
- klik op **+ create database**

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-29 013349" src="https://github.com/user-attachments/assets/2dd8078c-9150-4577-8bf7-f1cf320d210b" />

# 4. collectie aanmaken

- open de database  
- vul een naam in, bv. **studenten**  
- klik op **create collection**

<img width="1914" height="1138" alt="Schermafbeelding 2026-05-29 013548" src="https://github.com/user-attachments/assets/e725a38d-24fe-4eb6-b953-3b9fdcc2499d" />


# 5. document toevoegen

- open de collectie  
- klik op **new document**  
- voeg json toe:

```
{
  "naam": "ali",
  "leeftijd": 20,
  "studentnummer": 12345
}
```

- klik op save

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-29 013902" src="https://github.com/user-attachments/assets/b85bfdb5-5192-42aa-ac7d-d96cdc0ed6a5" />

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-29 013918" src="https://github.com/user-attachments/assets/82340451-4083-400b-b8e9-6b4f385ed9f7" />


# 6. document bewerken

- klik op **edit** bij het document  
- pas waarden aan  

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-29 013957" src="https://github.com/user-attachments/assets/cd80aea4-f130-4094-ba67-84630b7792a1" />


# 7. back-ups maken

## methode 1 — via mongodump

```
docker exec mongodb mongodump --out /data/backup
```

back‑up kopiëren naar je pc:

```
docker cp mongodb:/data/backup ./backup
```

## methode 2 — via volume export

```
docker run --rm -v mongodb_mongodb_data:/data -v ${PWD}:/backup alpine tar czvf /backup/mongodb_backup.tar.gz /data
```

---

# 8. beheer & schaalbaarheid

## containers herstarten

```
docker compose restart
```

## containers stoppen

```
docker compose down
```

## volledige herstart

```
docker compose down
docker compose up -d
```

### waarom docker compose schaalbaar is

- je kunt eenvoudig extra services toevoegen  
- alle configuratie staat in één bestand  
- je kunt dezelfde setup op elke machine draaien  
- containers starten automatisch in de juiste volgorde  


# 9. conclusie

met docker compose heb ik een volledig werkende mongodb‑omgeving opgezet met:

- persistente opslag via volumes  
- een webinterface (mongo express)  
- beheerfuncties zoals back‑ups, herstarten en schaalbaarheid  
- databases, collecties en documenten  

deze setup is stabiel, reproduceerbaar en professioneel — ideaal voor ontwikkeling en testen.
