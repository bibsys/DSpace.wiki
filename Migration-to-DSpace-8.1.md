## Backend

* set the `dspace.server.ssr.url` into `dspace.cfg`
* Update Tomcat to version 10
* Database migration

## Frontend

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
* Update to NodeJS lts 20 (at least 20.19.3)