## Dashboard

| env()                                    | type     | config()                                |
|------------------------------------------|----------|-----------------------------------------|
| `PLAYGROUND_SITE_BLADE_DASHBOARD_ENABLE` | `bool`   | `playground-site-blade.dashboard.enable`|
| `PLAYGROUND_SITE_BLADE_DASHBOARD_GUEST`  | `bool`   | `playground-site-blade.dashboard.guest` |
| `PLAYGROUND_SITE_BLADE_DASHBOARD_USER`   | `bool`   | `playground-site-blade.dashboard.user`  |
| `PLAYGROUND_SITE_BLADE_DASHBOARD_VIEW`   | `string` | `playground-site-blade.dashboard.view`  |

## Loading

| env()                               | type   | config()                            |
|-------------------------------------|--------|-------------------------------------|
| `PLAYGROUND_SITE_BLADE_LOAD_VIEWS`  | `bool` | `playground-site-blade.load.views`  |
| `PLAYGROUND_SITE_BLADE_LOAD_ROUTES` | `bool` | `playground-site-blade.load.routes` |

`PLAYGROUND_SITE_BLADE_LOAD_ROUTES` must be enabled to load the routes in the application (unless published to your app - the control for this is in the [ServiceProvider.php](/gammamatrix/playground-site-blade/blob/develop/src/ServiceProvider.php))

## Middleware

The middleware values can be customized. See the default values on the command line with: `artisan about`

| env()                                      | type    | config()                               |
|--------------------------------------------|---------|----------------------------------------|
| `PLAYGROUND_SITE_BLADE_MIDDLEWARE_AUTH`    | `mixed` | `playground-site-blade.routes.auth`    |
| `PLAYGROUND_SITE_BLADE_MIDDLEWARE_DEFAULT` | `mixed` | `playground-site-blade.routes.default` |
| `PLAYGROUND_SITE_BLADE_MIDDLEWARE_GUEST`   | `mixed` | `playground-site-blade.routes.guest`   |

## Routes

| env()                                    | type   | config()                                 |
|------------------------------------------|--------|------------------------------------------|
| `PLAYGROUND_SITE_BLADE_ROUTES_ABOUT`     | `bool` | `playground-site-blade.routes.about`     |
| `PLAYGROUND_SITE_BLADE_ROUTES_BOOTSTRAP` | `bool` | `playground-site-blade.routes.bootstrap` |
| `PLAYGROUND_SITE_BLADE_ROUTES_DASHBOARD` | `bool` | `playground-site-blade.routes.dashboard` |
| `PLAYGROUND_SITE_BLADE_ROUTES_HOME`      | `bool` | `playground-site-blade.routes.home`      |
| `PLAYGROUND_SITE_BLADE_ROUTES_INDEX`     | `bool` | `playground-site-blade.routes.index`     |
| `PLAYGROUND_SITE_BLADE_ROUTES_SITEMAP`   | `bool` | `playground-site-blade.routes.sitemap`   |
| `PLAYGROUND_SITE_BLADE_ROUTES_THEME`     | `bool` | `playground-site-blade.routes.theme`     |
| `PLAYGROUND_SITE_BLADE_ROUTES_WELCOME`   | `bool` | `playground-site-blade.routes.welcome`   |

## Sitemap

| env()                                  | type     | config()                               |
|----------------------------------------|----------|----------------------------------------|
| `PLAYGROUND_SITE_BLADE_SITEMAP_ENABLE` | `bool`   | `playground-site-blade.sitemap.enable` |
| `PLAYGROUND_SITE_BLADE_SITEMAP_GUEST`  | `bool`   | `playground-site-blade.sitemap.guest`  |
| `PLAYGROUND_SITE_BLADE_SITEMAP_USER`   | `bool`   | `playground-site-blade.sitemap.user`   |
| `PLAYGROUND_SITE_BLADE_SITEMAP_VIEW`   | `string` | `playground-site-blade.sitemap.view`   |

## UI

If `PLAYGROUND_SITE_BLADE_LAYOUT` is not set, it defaults to `PLAYGROUND_BLADE_LAYOUT` from the base [Playground Blade](https://github.com/gammamatrix/playground-blade) package.

| env()                          | type   | config()                       |
|--------------------------------|--------|--------------------------------|
| `PLAYGROUND_SITE_BLADE_LAYOUT` | `bool` | `playground-site-blade.layout` |
| `PLAYGROUND_SITE_BLADE_VIEW`   | `bool` | `playground-site-blade.view`   |

