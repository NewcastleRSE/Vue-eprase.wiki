## Azure resources

The application has a dedicated subscription and resource group in Azure. The group has multiple resources, the most important being the virtual machine (VM) the staging application is hosted on `eprase-staging` and the container (image) registry - `epraseregistry`. These are two of the several resources shown below. The SSH key for accessing the staging server is also hosted here - `eprase-staging_key`. Click on the Overview tab to see the public key ssh-rsa hash.

![azure-resources](Images/azure-resources.png)

### Eprase-staging

For more information about accessing the QA staging server see:

[QA-Environment.md](QA-Environment.md)

### Eprase-production

For more information about accessing the production server (hosted by Newcastle Hospitals) see:

[Production-Environment.md](Production-Environment.md)

## Eprase-registry

When first setting up the Eprase application on a server, it may be necessary to authenticate the machine to the registry so that docker compose can pull new container images down. The registry has recently been updated with a token as well as password. This can be used to login instead than at 

```
echo "<REGISTRY_TOKEN> " | docker login epraseregistry.azurecr.io -u "<REGISTRY_USERNAME>" --password-stdin

```

The container registry has images for the client frontend and strapi backend applications, as well as images for the Postgres database (17:bullseye) and nginx (latest). New images are generated from the client and strapi code repositories and built by workflow files. These may be tagged as 'latest' and destined for use on the staging server, or as versioned releases for the production server. View the repositories by clicking on Services -> Repositories.

These images are pulled from the registry by the staging and production environments using `docker compose` commands.



