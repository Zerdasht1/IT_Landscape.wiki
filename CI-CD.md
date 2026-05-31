**CI/CD – Automatisch Docker Images Bouwen & Publiceren**

**Wat is CI/CD?**

**CI/CD** staat voor *Continuous Integration* en *Continuous Deployment*.  
Het is een geautomatiseerd proces dat ervoor zorgt dat software automatisch wordt gebouwd, getest en gepubliceerd zodra er nieuwe code wordt gepusht.

### **Continuous Integration (CI)**  
Bij elke push naar GitHub:

- wordt de code automatisch opgehaald  
- wordt de applicatie gebouwd  
- worden fouten sneller opgespoord  

### **Continuous Deployment (CD)**  
Na het bouwen wordt de applicatie automatisch:

- verpakt in een Docker image  
- gepubliceerd naar een container registry  
- klaar om te gebruiken of te deployen  


## **Waarom gebruik ik CI/CD in dit project?**

- **Automatisatie**: geen manuele Docker builds meer  
- **Minder fouten**: builds gebeuren altijd op dezelfde manier  
- **Snellere workflow**: elke push levert een nieuwe versie op  
- **Professionele aanpak**: dit is hoe moderne DevOps‑teams werken  


**Hoe ik mijn CI/CD pipeline heb gebouwd**

## **1. Repository voorbereiden**

Mijn repository bevat de basisbestanden voor mijn Node.js applicatie:

- `app.js`  
- `package.json`  
- `Dockerfile`  
- `.github/workflows/docker-publish.yml`
  

<img width="1919" height="1199" alt="Schermafbeelding 2026-05-31 013933" src="https://github.com/user-attachments/assets/2a94bf28-3ea8-48eb-849b-9dde3d08c959" />


 **2. Workflowbestand aanmaken**

Ik heb een nieuw workflowbestand aangemaakt in:


.github/workflows/docker-publish.yml
  

<img width="1524" height="873" alt="Schermafbeelding 2026-05-30 235655" src="https://github.com/user-attachments/assets/b6876815-4afb-4988-80b4-dfa10162c3b1" />


## **3. De workflow configureren**

De workflow zorgt ervoor dat:

- de code wordt opgehaald  
- GitHub Container Registry login gebeurt  
- een Docker image wordt gebouwd  
- de image automatisch wordt gepusht  


<img width="1919" height="1199" alt="Schermafbeelding 2026-05-31 014307" src="https://github.com/user-attachments/assets/867a4db1-3714-4976-a660-bc39dc646e14" />


De belangrijkste stappen:

```yaml
- name: Build Docker image
  run: |
    docker build -t ghcr.io/$(echo "${{ github.repository_owner }}" | tr '[:upper:]' '[:lower:]')/it_landscape:latest .

- name: Push Docker image
  run: |
    docker push ghcr.io/$(echo "${{ github.repository_owner }}" | tr '[:upper:]' '[:lower:]')/it_landscape:latest
```

Hier wordt de repository owner automatisch omgezet naar lowercase, zodat de Docker image‑naam altijd geldig is.


## **4. Workflow uitvoeren**

Na het committen van het workflowbestand start GitHub Actions automatisch een nieuwe run.


## **5. Succesvolle build**

De workflow doorloopt alle stappen:

- code checkout  
- login op registry  
- Docker build  
- Docker push  

Wanneer alles correct is uitgevoerd, verschijnt er een **groene checkmark**.
  

<img width="1421" height="100" alt="Schermafbeelding 2026-05-31 001710" src="https://github.com/user-attachments/assets/254565aa-94f0-4124-97af-a87815323c53" />


## **6. Docker image gepubliceerd**

De Docker image wordt automatisch gepubliceerd naar:

**GitHub Packages → Container Registry**

