Inleiding tot Docker

Docker is een technologie waarmee je applicaties eenvoudig kunt bouwen, testen en uitvoeren in containers. Een container bevat niet alleen de applicatie zelf, maar ook alle bestanden en instellingen die nodig zijn om ze correct te laten werken.

Het voordeel hiervan is dat de applicatie overal hetzelfde werkt, zowel op een laptop als op een server of in de cloud. Hierdoor vermijd je problemen waarbij software op het ene systeem wel werkt en op het andere niet.

Waarom Docker gebruiken?

Docker wordt veel gebruikt omdat het verschillende voordelen heeft:

Containers starten snel op.
Applicaties werken overal op dezelfde manier.
Je kan meerdere containers tegelijk gebruiken zonder conflicten.
Het is eenvoudiger om projecten te delen met andere ontwikkelaars.
Docker is handig voor cloud- en serveromgevingen.
Installatie van Docker Desktop
Inleiding

In deze handleiding installeer ik Docker Desktop op Windows. Tijdens de installatie heb ik screenshots genomen van de belangrijkste stappen.

Stap 1 — Docker Desktop downloaden

Eerst ga ik naar de officiële website van Docker en download ik Docker Desktop voor Windows.

<img width="1919" height="1199" alt="Docker website" src="https://github.com/user-attachments/assets/3ce52db7-f7be-4278-8b38-98484f550788" />
Stap 2 — Juiste versie kiezen

Op de downloadpagina kies ik de Windows-versie (AMD64).

<img width="1919" height="1199" alt="Download Docker" src="https://github.com/user-attachments/assets/5d6bed93-2ca5-4dd3-a4fb-06291acef7e4" />
Docker installeren
Stap 3 — Installer openen

Na het downloaden open ik het bestand:

Docker Desktop Installer.exe
<img width="1919" height="1079" alt="Installer openen" src="https://github.com/user-attachments/assets/e9c0563f-cf76-4345-95d8-743916699ff2" />
Stap 4 — Installatie-opties

Tijdens de installatie selecteer ik de aanbevolen instellingen:

All users installation
Use WSL 2 instead of Hyper-V
Add shortcut to desktop
<img width="1917" height="1079" alt="Installatie opties" src="https://github.com/user-attachments/assets/7f6e157d-ec65-4060-a758-1ec75053171c" />
Stap 5 — Installatie starten

Daarna klik ik op OK zodat de installatie kan beginnen.

Docker-account aanmaken
Stap 6 — Registreren

Na de installatie vraagt Docker Desktop om in te loggen. Ik maak een account aan met mijn schoolmail.

<img width="1919" height="1079" alt="Registreren" src="https://github.com/user-attachments/assets/8d0fcfb3-f623-4ea9-8a63-be44d49b08dc" />
Stap 7 — E-mail bevestigen

Ik ontvang een code via e-mail en vul die in om mijn account te bevestigen.

<img width="1919" height="1079" alt="Verificatie" src="https://github.com/user-attachments/assets/0f4a8740-5389-48b6-8b44-ba956572cfd1" />
Stap 8 — Docker Desktop openen

Na de verificatie opent Docker Desktop automatisch.

<img width="1919" height="1079" alt="Docker Desktop" src="https://github.com/user-attachments/assets/fb3be29a-1e55-47e6-ba07-a5d6f8d371fd" />
Eerste keer opstarten
Stap 9 — WSL updaten

Bij het opstarten kreeg ik een melding dat mijn WSL-versie verouderd was. Daarom voerde ik dit commando uit:

wsl --update
<img width="1919" height="1079" alt="WSL update" src="https://github.com/user-attachments/assets/430c2ee8-5db8-4f7a-a7e2-e19d3f042c83" /> <img width="1919" height="1079" alt="WSL update klaar" src="https://github.com/user-attachments/assets/843ae1c2-af2a-4abf-b460-24f388e52941" />

Na de update startte ik Docker Desktop opnieuw op.

Stap 10 — Controleren of Docker werkt

Wanneer Docker volledig gestart is, verschijnt het hoofdscherm met de containers.

<img width="1918" height="1079" alt="Docker werkt" src="https://github.com/user-attachments/assets/bfdf480f-9d1e-42cf-bf30-9a5358af9c6a" />
docker pull hello-world

Het commando:

docker pull hello-world

downloadt een image van Docker Hub naar je computer.

De image hello-world wordt vaak gebruikt om te testen of Docker correct werkt.

Je kan ook een specifieke versie downloaden, bijvoorbeeld:

docker pull ubuntu:22.04
<img width="1013" height="386" alt="Docker pull" src="https://github.com/user-attachments/assets/f1e9d8d3-5b47-4094-bc66-7c25ecd2aa8f" />
docker ps -a

Met het commando:

docker ps -a

zie je alle containers die op je systeem staan.

Dat zijn:

actieve containers
gestopte containers
oudere containers

Je krijgt informatie zoals:

container ID
gebruikte image
status
naam van de container

Dit is handig om te controleren welke containers nog aanwezig zijn.

<img width="1346" height="446" alt="docker ps a" src="https://github.com/user-attachments/assets/a60a3c1e-417a-4e5b-b269-ab2374fbc9fe" />
docker images

Met:

docker images

kan je alle Docker-images bekijken die lokaal opgeslagen zijn.

Een image bevat alle bestanden en instellingen die nodig zijn om een container te starten.

Je ziet onder andere:

naam van de image
ID
grootte van de image

Dit commando gebruik je om te controleren welke images je al hebt gedownload.

<img width="1330" height="293" alt="docker images" src="https://github.com/user-attachments/assets/04667243-f6f6-474b-8748-1f433f2328ff" />
Wat is een Dockerfile?

Een Dockerfile is een tekstbestand waarin je beschrijft hoe Docker een image moet opbouwen.

Voorbeeld:

FROM python:3.9

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

CMD ["python", "app.py"]

Hier gebeurt het volgende:

FROM kiest de basis-image
WORKDIR bepaalt de werkmap
COPY kopieert bestanden
RUN voert commando’s uit
CMD start de applicatie

Een Dockerfile maakt het makkelijker om dezelfde omgeving opnieuw op te bouwen.

Wat is Docker Compose?

Docker Compose gebruik je om meerdere containers tegelijk te beheren via één configuratiebestand.

Dat bestand heet:

docker-compose.yml

Hierin kan je instellen:

welke containers nodig zijn
welke poorten gebruikt worden
hoe containers met elkaar verbonden zijn

Met het commando:

docker compose up

start je alle containers.

Met:

docker compose down

stop je alles opnieuw.

Docker Compose is handig wanneer een project meerdere onderdelen bevat, zoals een applicatie en een database.

Conclusie

Docker maakt het eenvoudiger om applicaties op verschillende systemen te gebruiken zonder compatibiliteitsproblemen. Dankzij containers werkt een applicatie overal op dezelfde manier.