## Backend

### Versions
* Update Tomcat to version 10
* Updates `Dspace-dependencies`
```
ARG DSPACE_VERSION=dspace-8_x
ARG DOCKER_REGISTRY=docker.io
FROM ${DOCKER_REGISTRY}/dspace/dspace-dependencies:${DSPACE_VERSION} AS build
```

### Config

* set the `dspace.server.ssr.url` into `dspace.cfg`
* Database migration
* Changes `permission.json` + `setup.sh` as class `CollectionPermissionManagement.java` has been updated

## Frontend

### Versions
* Update to NodeJS lts 20 (at least 20.19.3)
* Angular 17
* Yarn 1.X

### Config

* in `config.*.yml`, add :
  ```
    ssr: {
      enabled: true,
      enablePerformanceProfiler: false,
      inlineCriticalCss: false,
      transferState: true,
      replaceRestUrl: true,
      paths: [ '/home', '/items/', '/entities/', '/collections/', '/communities/', '/bitstream/', '/bitstreams/', '/handle/', '/reload/' ],
      enableSearchComponent: false,
      enableBrowseComponent: false,
  },
  ```
* set `rest.ssrBaseUrl` setting in `config.*.yml`
* set `ui.removeAccessURL` to `https://proxy.bib.ucl.ac.be/proxy-bib?url=[BASE_URL]` replace BASE_URL by correct url

## CRON

* Enable cron task as mentioned in `https://github.com/bibsys/DSpace/issues/211`
* Enable OAI indexing using cron command : `dspace oai import`
