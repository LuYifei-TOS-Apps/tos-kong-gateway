# Kong Gateway on TOS privacy policy

The NAS administrator operates the gateway and manages the application data directory, traffic routing, access logs, and backups.

## Processing and storage

The gateway processes the HTTP requests and responses it proxies, which can include addresses, bodies, query parameters, headers and credentials. It stores routing and plugin configuration in the application data directory mounted at `/config`. After reinstalling from 3.9.5.1, the initializer can copy the existing configuration from the old Docker volume. Its logs can record requests and responses, including client addresses and request paths.

## Sharing and external services

Kong forwards requests to upstreams selected by the NAS administrator. The destination, data forwarded, and any additional recipients depend on configured routes and plugins. The initial sample responds without contacting an upstream. The package disables anonymous reporting, publishes the proxy port, and uses the image's default Admin API listener. Installation and updates can contact the TOS platform, GitHub Releases, and Docker Hub.

## Retention and data requests

Kong keeps the declarative configuration until the administrator replaces it or removes the app data. The Docker logging driver on the NAS controls how long container logs are kept and when they rotate. The administrator sets access rules for the gateway and its management interface, and controls access to the application data and backups. To inspect, correct, or delete configuration or request data, contact the NAS administrator. They can review route settings in `/config/kong.yml` and handle log records through the NAS logging and backup configuration. Direct packaging questions to this repository's issue tracker. Omit credentials, private upstream names, and unredacted request logs from public reports.
