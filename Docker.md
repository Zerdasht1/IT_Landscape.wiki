## Inleiding tot Docker
Docker is een technologie die het eenvoudiger maakt om software te bouwen, te testen en te draaien. Het idee is simpel: je stopt een applicatie samen met alles wat ze nodig heeft (libraries, configuraties, afhankelijkheden) in een soort “doosje”. Zo’n doosje noemen we een container.

Het grote voordeel is dat die container overal hetzelfde werkt: op jouw laptop, op een server, in de cloud. Je hoeft dus niet meer te worstelen met “bij mij werkt het wel”.

### Waarom wordt Docker gebruikt?

* Consistentie: een container bevat alles wat de applicatie nodig heeft, waardoor je geen verrassingen krijgt op andere systemen.

* Snelheid: containers starten in seconden, veel sneller dan klassieke virtuele machines.

* Efficiëntie: meerdere containers kunnen op dezelfde machine draaien zonder elkaar in de weg te zitten.

* Eenvoudig deployen: ontwikkelaars kunnen hun applicatie in één pakket doorgeven aan testers of productie, zonder extra installatiegedoe.

* Schaalbaarheid: ideaal voor moderne cloud‑omgevingen waar applicaties automatisch kunnen opschalen.

### Installatie-instructies

Inleiding
In deze handleiding toon ik hoe ik Docker Desktop installeer op een Windows‑computer. Docker gebruik ik om applicaties in containers te draaien, zodat ze overal op dezelfde manier werken. Tijdens de installatie heb ik elke stap vastgelegd met screenshots.

Docker Desktop downloaden
Stap 1 — Naar de officiële Docker‑website gaan
Ik open mijn browser en ga naar de officiële Docker‑website.

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-14 200047" src="https://github.com/user-attachments/assets/3ce52db7-f7be-4278-8b38-98484f550788" />

Stap 2 — Juiste download kiezen
Op de downloadpagina kies ik de versie voor Windows (AMD64).

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-14 200106" src="https://github.com/user-attachments/assets/5d6bed93-2ca5-4dd3-a4fb-06291acef7e4" />

Docker Desktop installeren
Stap 3 — Installer openen
Na het downloaden open ik het bestand Docker Desktop Installer.exe.
<img width="1919" height="1079" alt="Schermafbeelding 2026-05-14 203524" src="https://github.com/user-attachments/assets/e9c0563f-cf76-4345-95d8-743916699ff2" />

Stap 4 — Installatie‑opties kiezen
De installer toont enkele instellingen. Ik kies:

All users installation

Use WSL 2 instead of Hyper‑V

Add shortcut to desktop

Deze instellingen zijn aanbevolen voor de meeste gebruikers.

<img width="1917" height="1079" alt="Schermafbeelding 2026-05-14 203627" src="https://github.com/user-attachments/assets/7f6e157d-ec65-4060-a758-1ec75053171c" />

Stap 5 — Installatie starten
Ik klik op OK om de installatie te starten.

Docker account aanmaken
Stap 6 — Account registreren
Docker Desktop vraagt om in te loggen. Ik maak een nieuw account aan met mijn schoolmail.

<img width="1919" height="1079" alt="Schermafbeelding 2026-05-14 204935" src="https://github.com/user-attachments/assets/8d0fcfb3-f623-4ea9-8a63-be44d49b08dc" />

Stap 7 — E‑mail verifiëren
Ik ontvang een 6‑digit code in mijn mailbox en vul die in.

<img width="1919" height="1079" alt="Schermafbeelding 2026-05-14 205433" src="https://github.com/user-attachments/assets/0f4a8740-5389-48b6-8b44-ba956572cfd1" />

Stap 8 — Terug naar Docker Desktop
Na de verificatie word ik automatisch doorgestuurd naar de desktop‑app.

<img width="1919" height="1079" alt="Schermafbeelding 2026-05-14 205759" src="https://github.com/user-attachments/assets/fb3be29a-1e55-47e6-ba07-a5d6f8d371fd" />

5. Eerste keer opstarten
Stap 9 — WSL‑update uitvoeren (indien nodig)
Docker Desktop meldde dat mijn WSL‑versie te oud was. Ik heb daarom het commando uitgevoerd:

Code
wsl --update
<img width="1919" height="1079" alt="Schermafbeelding 2026-05-14 205815" src="https://github.com/user-attachments/assets/430c2ee8-5db8-4f7a-a7e2-e19d3f042c83" />
  
<img width="1919" height="1079" alt="Schermafbeelding 2026-05-14 210052" src="https://github.com/user-attachments/assets/843ae1c2-af2a-4abf-b460-24f388e52941" />

Na de update start ik Docker Desktop opnieuw.

Stap 10 — Controle of Docker werkt
Wanneer Docker Desktop volledig is opgestart, zie ik het hoofdscherm met de Containers‑pagina.
<img width="1918" height="1079" alt="Schermafbeelding 2026-05-14 210216" src="https://github.com/user-attachments/assets/bfdf480f-9d1e-42cf-bf30-9a5358af9c6a" />

