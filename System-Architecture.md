
## System Architecture

### Overview

The application consists of a standard front-end Js (Vue) based application that queries a back-end API provided by Strapi. Strapi also has 'front-end' access through its administration panel. 

Staging Strapi access

https://eprase.ncldata.dev/strapi/admin


Production Strapi access

https://eprase.nuth.nhs.uk/strapi

#### Strapi headless CMS

Collection types are created through using the Content-Type builder and then data can be entered directly through the admin Content-Manager. This builds the table DB structure and fills field contents within the associated DB application dynamically. In this case Postgres DB.

Steph and Ellie have 'editor' roles in the system which allow them to enter data but not change table structures.

The application can have data amended while in production if necessary, but due to Strapi's ability to alter tables on the fly, structural changes should be progressed through local development > staging environment -> production.

## Deployment Overview

![deployment-diagram](Images/eprase-architecture.png)

Both the [vue-eprase](https://github.com/NewcastleRSE/Vue-eprase) and [epraseStrapiStagingProd](https://github.com/NewcastleRSE/epraseStrapiStagingProd) repos use workflows to control deployment to the staging and production environments.

`build.yml`- this does a build and release (automated deployment) to the staging environment.  
`release.yml` - this does a build for production, no automated deployment

#### .github/workflows/build.yml (build and deploy staging)

The build.yml files publish compressed code from the main branch to an Azure based container registry [epraseregistry.azurecr.io.](epraseregistry.azurecr.io.) part of the `eprase-resources` resource group. Untagged releases take the label 'latest' and have an associated digest which is specified in `VERSION: ${{ github.sha }}`.

The build scripts use secrets held in the repository labelled `REGISTRY_USERNAME`,`REGISTRY_PASSWORD`. Previously they also contained code to do an automated deployment to an Azure VM `eprase-staging`, although this is currently failing due to an authentication error between GitHub and the Azure VM (now commented out). Also, as the NUTH team enter data into the staging environment for testing and verification, manual deployment helps avoid unintention overwriting of content on the staging version of Strapi.

Client version

```
name: Build & Deploy Staging
on:
  push:
    branches:
      - master
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v3
      - name: Publish to Registry
        uses: elgohr/Publish-Docker-Github-Action@v5
        env:
          TARGET: staging
          VERSION: ${{ github.sha }}
        with:
          registry: epraseregistry.azurecr.io
          name: epraseregistry.azurecr.io/eprase-client
          username: ${{ secrets.REGISTRY_USERNAME }}
          password: ${{ secrets.REGISTRY_PASSWORD }}
          buildargs: TARGET,VERSION

```

#### .github/workflows/release.yml (release to production)

This workflow file runs automatically after a tagged version of the code base has been created. These tagged releases prepare code for the production environment. It has never been possible to do automated deployment to live production servers so this has always been done by a manual process.

The release.yml files publish another copy into the registry but labelled with a specific tag name which equates to a version number e.g. 2.9.1. All tag names must follow the Semantic Versioning format rules major.minor.patch - `tag_semver: true`.


Strapi version

```
name: Build and release
on:
  release:
    types: [published]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4
      - name: Publish to Registry
        uses: elgohr/Publish-Docker-Github-Action@v5
        env:
          TARGET: production
        with:
          registry: epraseregistry.azurecr.io
          name: epraseregistry.azurecr.io/eprase-strapi
          username: ${{ secrets.REGISTRY_USERNAME }}
          password: ${{ secrets.REGISTRY_PASSWORD }}
          tag_semver: true
          buildargs: TARGET
```

NB: GitHub action scripts need to be updated occasionally, as builds will eventually fail. Latest version viewable at : [https://github.com/elgohr/Publish-Docker-Github-Action](https://github.com/elgohr/Publish-Docker-Github-Action)

