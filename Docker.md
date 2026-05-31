# inleiding tot docker

docker is een technologie waarmee je applicaties eenvoudig kunt bouwen, testen en uitvoeren in containers. een container bevat niet alleen de applicatie zelf, maar ook alle bestanden en instellingen die nodig zijn om ze correct te laten werken.

het voordeel hiervan is dat de applicatie overal hetzelfde werkt, zowel op een laptop als op een server of in de cloud. hierdoor vermijd je problemen waarbij software op het ene systeem wel werkt en op het andere niet.

## waarom docker gebruiken?

docker wordt veel gebruikt omdat het verschillende voordelen heeft:

- containers starten snel op  
- applicaties werken overal op dezelfde manier  
- je kan meerdere containers tegelijk gebruiken zonder conflicten  
- het is eenvoudiger om projecten te delen met andere ontwikkelaars  
- docker is handig voor cloud‑ en serveromgevingen  

# installatie van docker desktop

## inleiding

in deze handleiding installeer ik docker desktop op windows. tijdens de installatie heb ik screenshots genomen van de belangrijkste stappen.

## stap 1 — docker desktop downloaden

eerst ga ik naar de officiële website van docker en download ik docker desktop voor windows.

<img width="1919" height="1199" alt="Docker website" src="https://github.com/user-attachments/assets/3ce52db7-f7be-4278-8b38-98484f550788" />

## stap 2 — juiste versie kiezen

op de downloadpagina kies ik de windows‑versie (amd64).

<img width="1919" height="1199" alt="Download Docker" src="https://github.com/user-attachments/assets/5d6bed93-2ca5-4dd3-a4fb-06291acef7e4" />

# docker installeren

## stap 3 — installer openen

na het downloaden open ik het bestand:

docker desktop installer.exe

<img width="1919" height="1079" alt="Installer openen" src="https://github.com/user-attachments/assets/e9c0563f-cf76-4345-95d8-743916699ff2" />

## stap 4 — installatie‑opties

tijdens de installatie selecteer ik de aanbevolen instellingen:

- all users installation  
- use wsl 2 instead of hyper‑v  
- add shortcut to desktop  

<img width="1917" height="1079" alt="Installatie opties" src="https://github.com/user-attachments/assets/7f6e157d-ec65-4060-a758-1ec75053171c" />

## stap 5 — installatie starten

daarna klik ik op ok zodat de installatie kan beginnen.

# docker‑account aanmaken

## stap 6 — registreren

na de installatie vraagt docker desktop om in te loggen. ik maak een account aan met mijn schoolmail.

<img width="1919" height="1079" alt="Registreren" src="https://github.com/user-attachments/assets/8d0fcfb3-f623-4ea9-8a63-be44d49b08dc" />

## stap 7 — e‑mail bevestigen

ik ontvang een code via e‑mail en vul die in om mijn account te bevestigen.

<img width="1919" height="1079" alt="Verificatie" src="https://github.com/user-attachments/assets/0f4a8740-5389-48b6-8b44-ba956572cfd1" />

## stap 8 — docker desktop openen

na de verificatie opent docker desktop automatisch.

<img width="1919" height="1079" alt="Docker Desktop" src="https://github.com/user-attachments/assets/fb3be29a-1e55-47e6-ba07-a5d6f8d371fd" />

# eerste keer opstarten

## stap 9 — wsl updaten

bij het opstarten kreeg ik een melding dat mijn wsl‑versie verouderd was. daarom voerde ik dit commando uit:

```
wsl --update
```

<img width="1919" height="1079" alt="WSL update" src="https://github.com/user-attachments/assets/430c2ee8-5db8-4f7a-a7e2-e19d3f042c83" />  
<img width="1919" height="1079" alt="WSL update klaar" src="https://github.com/user-attachments/assets/843ae1c2-af2a-4abf-b460-24f388e52941" />

na de update startte ik docker desktop opnieuw op.

## stap 10 — controleren of docker werkt

wanneer docker volledig gestart is, verschijnt het hoofdscherm met de containers.

<img width="1918" height="1079" alt="Docker werkt" src="https://github.com/user-attachments/assets/bfdf480f-9d1e-42cf-bf30-9a5358af9c6a" />

---

# docker pull hello‑world

het commando:

```
docker pull hello-world
```

downloadt een image van docker hub naar je computer.

de image **hello‑world** wordt vaak gebruikt om te testen of docker correct werkt.

je kan ook een specifieke versie downloaden, bijvoorbeeld:

```
docker pull ubuntu:22.04
```

<img width="1013" height="386" alt="Docker pull" src="https://github.com/user-attachments/assets/f1e9d8d3-5b47-4094-bc66-7c25ecd2aa8f" />

# docker ps -a

met het commando:

```
docker ps -a
```

zie je alle containers die op je systeem staan:

- actieve containers  
- gestopte containers  
- oudere containers  

je krijgt informatie zoals:

- container id  
- gebruikte image  
- status  
- naam van de container  

dit is handig om te controleren welke containers nog aanwezig zijn.

<img width="1346" height="446" alt="docker ps a" src="https://github.com/user-attachments/assets/a60a3c1e-417a-4e5b-b269-ab2374fbc9fe" />

# docker images

met:

```
docker images
```

kan je alle docker‑images bekijken die lokaal opgeslagen zijn.

een image bevat alle bestanden en instellingen die nodig zijn om een container te starten.

je ziet onder andere:

- naam van de image  
- id  
- grootte van de image  

dit commando gebruik je om te controleren welke images je al hebt gedownload.

<img width="1330" height="293" alt="docker images" src="https://github.com/user-attachments/assets/04667243-f6f6-474b-8748-1f433f2328ff" />

# wat is een dockerfile?

een dockerfile is een tekstbestand waarin je beschrijft hoe docker een image moet opbouwen.

voorbeeld:

```
FROM python:3.9
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
CMD ["python", "app.py"]
```

hier gebeurt het volgende:

- from kiest de basis‑image  
- workdir bepaalt de werkmap  
- copy kopieert bestanden  
- run voert commando’s uit  
- cmd start de applicatie  

een dockerfile maakt het makkelijker om dezelfde omgeving opnieuw op te bouwen.

# wat is docker compose?

docker compose gebruik je om meerdere containers tegelijk te beheren via één configuratiebestand.

dat bestand heet:

**docker-compose.yml**

hierin kan je instellen:

- welke containers nodig zijn  
- welke poorten gebruikt worden  
- hoe containers met elkaar verbonden zijn  

met het commando:

```
docker compose up
```

start je alle containers.

met:

```
docker compose down
```

stop je alles opnieuw.

docker compose is handig wanneer een project meerdere onderdelen bevat, zoals een applicatie en een database.


# conclusie

docker maakt het eenvoudiger om applicaties op verschillende systemen te gebruiken zonder compatibiliteitsproblemen. dankzij containers werkt een applicatie overal op dezelfde manier.
