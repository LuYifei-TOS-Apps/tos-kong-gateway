# Kong Gateway on TOS privacy policy

The NAS administrator operates the gateway and manages the application data directory, traffic routing, access logs, and backups.

## Processing and storage

The gateway processes the HTTP requests and responses it proxies, which can include addresses, bodies, query parameters, headers and credentials. It stores routing and plugin configuration in the application data directory mounted at `/config`. After reinstalling from 3.9.5.1, the initializer can copy the existing configuration from the old Docker volume. Its logs can record requests and responses, including client addresses and request paths.

## Sharing and external services

Kong forwards requests to endpoints defined by the administrator. Plugins and upstreams can process request data according to their settings. The initial sample responds locally. The package disables anonymous reporting, binds the gateway to the NAS loopback port, and disables the Admin API. Installation and updates can contact the TOS platform, GitHub Releases, and Docker Hub.

## Retention and data requests

The NAS administrator controls gateway logs and configuration, including retention, access, and backups. Stop the service and confirm the relevant app volume and TOS reinstall options before removing the configuration. Direct packaging questions to this repository's issue tracker and omit credentials, private upstream names, and unredacted request logs.
