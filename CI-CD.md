CI/CD – Automatisch Docker Images Bouwen & Publiceren

Wat is CI/CD?

CI/CD staat voor Continuous Integration en Continuous Deployment.
Het is een moderne DevOps‑aanpak waarbij software automatisch wordt gebouwd, getest en gepubliceerd.

Continuous Integration (CI)
Elke keer dat je code pusht naar GitHub:

wordt de code automatisch opgehaald

wordt de applicatie gebouwd

worden fouten sneller opgespoord

Continuous Deployment (CD)
Na het bouwen wordt de applicatie automatisch:

verpakt in een Docker image

gepubliceerd naar een container registry

klaar om te gebruiken of te deployen

Waarom gebruik ik CI/CD in dit project?

CI/CD biedt verschillende voordelen:

Automatisatie: builds gebeuren automatisch

Minder fouten: geen manuele stappen die mis kunnen gaan

Snellere workflow: elke push levert een nieuwe versie op

Consistentie: builds gebeuren altijd op dezelfde manier

Professionele aanpak: dit is hoe moderne softwareteams werken

Hoe ik mijn CI/CD pipeline heb gebouwd
1. Repository voorbereiden
Ik heb eerst de basisbestanden aangemaakt:

app.js

package.json

Dockerfile

.github/workflows/docker-publish.yml

📸 Screenshot: overzicht van de repository

2. Workflowbestand aanmaken
Ik heb een nieuw workflowbestand aangemaakt in:

Code
.github/workflows/docker-publish.yml
📸 Screenshot: aanmaken van het workflowbestand

In dit bestand komt de volledige CI/CD pipeline.

3. De workflow configureren
De workflow doet het volgende:

haalt de code op

logt in op GitHub Container Registry

bouwt een Docker image

publiceert de image automatisch

📸 Screenshot: inhoud van de workflow

De belangrijkste stappen:

yaml
- name: Build Docker image
  run: |
    docker build -t ghcr.io/$(echo "${{ github.repository_owner }}" | tr '[:upper:]' '[:lower:]')/it_landscape:latest .

- name: Push Docker image
  run: |
    docker push ghcr.io/$(echo "${{ github.repository_owner }}" | tr '[:upper:]' '[:lower:]')/it_landscape:latest
Hier wordt de repository owner automatisch omgezet naar lowercase, zodat de Docker image‑naam altijd geldig is.

4. Workflow uitvoeren
Na het committen van het workflowbestand start GitHub Actions automatisch een nieuwe run.

📸 Screenshot: Actions tab met lopende workflow

5. Succesvolle build
De workflow doorloopt alle stappen:

code checkout

login op registry

Docker build

Docker push

Wanneer alles correct is uitgevoerd, verschijnt er een groene checkmark.

📸 Screenshot: geslaagde workflow (groene bol)

6. Docker image gepubliceerd
De Docker image wordt automatisch gepubliceerd naar:

GitHub Packages → Container Registry

📸 Screenshot: mijn Docker image in Packages

📘 Conclusie
In dit hoofdstuk heb ik uitgelegd:

wat CI/CD is

waarom het nuttig is

hoe ik mijn eigen pipeline heb opgezet

hoe mijn workflow automatisch Docker images bouwt en publiceert

hoe GitHub Actions dit proces volledig automatiseert

Mijn CI/CD pipeline werkt nu volledig automatisch en professioneel.