# Overview

The ePrescribing Risk and Safety Evaluation tool (ePRaSE) is designed to evaluate NHS Trust ePrescription services. The purpose of the tool is to encourage the correct use and optimisation of these systems to deliver improved patient outcomes. It is funded by NHS England and requires close working with the wider project team at Newcastle Hospitals NHS Foundation Trust and the wider team at NHS England.

The application has been in development since 2019 and has multiple repos, some of which are archived. The current application consists of a Vue3 SPA client and a Strapi back-end configured to work with Postgres.

[https://github.com/NewcastleRSE/Vue-eprase](https://github.com/NewcastleRSE/Vue-eprase)
[https://github.com/NewcastleRSE/epraseStrapiStagingProd](https://github.com/NewcastleRSE/epraseStrapiStagingProd)


#### Documentation links

* Client - [Vue.js](https://vuejs.org/)
* Strapi - [https://strapi.io/](https://strapi.io/)
* Database - [Postgres](https://www.postgresql.org/)

### Project Team

* Becky Osselton, Newcastle University, RSE/PI ([rebecca.osselton@newcastle.ac.uk](mailto:rebecca.osselton@newcastle.ac.uk))
* David Herbert, Newcastle University, RSE ([David.Herbert2@newcastle.ac.uk](mailto:David.Herbert2@newcastle.ac.uk))
* John Schoneboom, Newcastle University, RSE ([John.Schoneboom@newcastle.ac.uk](mailto:John.Schoneboom@newcastle.ac.uk))
* Stephanie Klein, The Newcastle Hospitals NHS Foundation Trust, Project Manager  ([stephanie.klein@nhs.net](mailto:stephanie.klein@nhs.net))
* Ellie Merrison, The Newcastle Hospitals NHS Foundation Trust, Medicines Management Systems Developer ([eleanor.merrison1@nhs.net](mailto:eleanor.merrison1@nhs.net))

### Associates
#### Newcastle Hospitals NHS Trust (NUTH):   
Andrew Heed - Andrew.Heed@nuth.nhs.uk  
#### NHS England:  
Ann Slee  
Neil Watson  
Jamie Coleman 

### Domains

The production version of Eprase is hosted under [https://eprase.nhs.net](https://eprase.nhs.net) and was previously hosted by a private provider with access to the primary NHS intranet (HSCN). Access was via soft tokens and SSH to the server. Hosting is now provided by Newcastle Hospitals NHS Foundation Trust (NUTH) IT service. The app is hosted on another protected network with a connection to HSCN. See [Production-Environment.md](Production-Environment.md).

Eprase also has a staging environment [https://eprase.ncldata.dev](https://eprase.ncldata.dev)
This runs on an Azure VM. See  [QA Environment](https://github.com/NewcastleRSE/Vue-eprase/wiki/QA-Environment)

