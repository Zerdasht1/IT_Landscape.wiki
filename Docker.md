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

#### Stap 1 – Downloaden van Docker Desktop  
Ik open de officiële website van Docker en download de Windows-versie van Docker Desktop.
<img width="1919" height="1199" alt="Schermafbeelding 2026-05-14 200047" src="https://github.com/user-attachments/assets/16c5069d-8142-4236-a9e6-c82a53bec9ae" />

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-14 200106" src="https://github.com/user-attachments/assets/211e5374-a3d3-4798-93b8-896aca55a00d" />

#### Stap 2 – Installer starten  
In de Downloads-map start ik het bestand Docker Desktop Installer.exe.

<img width="1919" height="1079" alt="Schermafbeelding 2026-05-14 203524" src="https://github.com/user-attachments/assets/055b7f6a-52b7-4b42-8e96-464308281644" />

#### Stap 3 – Installatiewizard doorlopen  
Ik volg de stappen van de wizard en laat de standaardinstellingen staan. Ik vink de optie aan om WSL2 te gebruiken.

<img width="1917" height="1079" alt="Schermafbeelding 2026-05-14 203627" src="https://github.com/user-attachments/assets/2db8785a-445c-471a-b2f4-343429882017" />

#### Stap 4 – Herstart (indien nodig)  
Als Docker daarom vraagt, herstart ik de computer zodat alle componenten correct geladen worden.
Helaas kon ik geen screen nemen.

#### Stap 5 – Docker Desktop starten  
Na de herstart open ik Docker Desktop via het Startmenu. Ik wacht tot Docker aangeeft dat het actief is.
