# Job Tracker

Application web personnelle pour organiser et suivre mes candidatures. Le projet centralise les offres dans un Kanban, conserve l'historique des actions, aide a preparer les relances et pose une base pour adapter un CV et une lettre de motivation a chaque offre.

> Depot vitrine: ce repository presente le projet sans secrets, donnees personnelles, variables d'environnement ni acces MongoDB.

## Description courte

Application web de suivi de candidatures developpee avec React, TypeScript, FastAPI et MongoDB. Elle permet de gerer les offres en Kanban, suivre les actions, preparer les relances et associer des drafts JSON de CV/lettre avec preview, en preparation d'un workflow agent.

## Objectif

Le projet repond a un besoin concret: garder une vue claire sur les candidatures en cours, ne pas perdre le fil des relances, et preparer progressivement un workflow plus avance ou un agent pourra analyser une offre puis proposer un CV et une lettre adaptes.

## Screenshots

### Dashboard

Vue principale avec le Kanban, la Wishlist, les statistiques et le suivi des relances.

![Dashboard](assets/dashboard.png)

### Documents - preview CV

Edition du draft JSON du CV avec preview visuelle inspiree de la direction artistique des documents existants.

![Documents CV preview](assets/documents-cv-preview.png)

### Documents - preview lettre de motivation

Edition du draft JSON de lettre avec preview separee entre poste vise, destinataire, objet et contenu.

![Documents cover letter preview](assets/documents-letter-preview.png)

## Fonctionnalites

- Tableau Kanban par statut: wishlist, postulees, entretiens, offres, refusees.
- Section Wishlist separee pour les opportunites a surveiller.
- Fiche candidature avec informations principales, contact, notes et historique.
- Evenements manuels: note, relance, entretien, reponse.
- Evenements automatiques lors d'un changement de statut.
- Detection visuelle des candidatures a relancer selon un delai configurable.
- Onglet Documents avec drafts JSON de CV et lettre de motivation.
- Preview CV/lettre inspiree d'une direction artistique personnelle.
- Structure locale pour futurs exports PDF et Markdown.

## Stack technique

Frontend:
- React
- TypeScript
- Vite
- Tailwind CSS
- Axios
- @hello-pangea/dnd
- Playwright

Backend:
- FastAPI
- Pydantic
- Motor
- MongoDB Atlas
- Pytest

## Architecture

```mermaid
flowchart LR
  UI["React / TypeScript UI"] --> Client["Axios API client"]
  Client --> API["FastAPI backend"]
  API --> DB["MongoDB Atlas"]
  API --> FS["Local storage for exports"]
```

## Modele de donnees simplifie

```mermaid
classDiagram
  class Job {
    id
    company
    position
    status
    events
    documents
  }

  class JobEvent {
    type
    title
    note
    occurred_at
  }

  class JobDocuments {
    drafts
    exports
  }

  class DocumentDraft {
    type
    content_json
    generated_by
    updated_at
  }

  class DocumentExport {
    type
    format
    filename
    relative_path
  }

  Job "1" --> "*" JobEvent
  Job "1" --> "1" JobDocuments
  JobDocuments "1" --> "*" DocumentDraft
  JobDocuments "1" --> "*" DocumentExport
```

## Points techniques interessants

- Separation entre source editable et fichiers finaux:
  - MongoDB stocke les drafts JSON du CV et de la lettre.
  - Le filesystem local stocke seulement les exports finaux comme PDF ou Markdown.
- Les chemins stockes en base sont relatifs, pas dependants de Windows ou WSL.
- Le backend reste volontairement permissif sur le contenu JSON pour permettre une integration agent plus tard.
- Le frontend fournit deja un contrat JSON lisible et une preview specialisee.

## Roadmap

- Export PDF reel depuis les previews CV/lettre.
- Versioning des drafts de documents.
- Generation automatique de drafts depuis une offre.
- Analyse de matching plus detaillee.
- Import/scraping d'offres pour pre-remplir une candidature.
- Synchronisation email optionnelle pour detecter des reponses automatiquement.

## Statut

Projet personnel en cours de developpement. L'application fonctionne localement et sert aussi de support d'experimentation pour structurer un futur workflow agent autour des candidatures.
