## Backend

### Versions
* Update Tomcat to version 10
* Java 17
* Maven 3.8+
* Ant 1.10.X
* PostgresSQL 12.x, 13.x, 14.x, 15.x, 16.x ou 17.x
* Solr 8.X

### Config

* set the `dspace.server.ssr.url` into `dspace.cfg`
* Database migration
* Changer 'permission.json' + setup.sh comme la classe 'CollectionPermissionManagement.java' a été modifiée.
* Vérifier que l'on pointe bien vers la bonne branche.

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
