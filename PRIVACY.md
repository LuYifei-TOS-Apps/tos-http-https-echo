# HTTP-HTTPS Echo on TOS privacy policy

The NAS administrator operates the test service and controls clients, proxy configuration and logging.

## Processing and storage

The service processes and reflects HTTP request data, including addresses, methods, headers, cookies, paths and bodies. The package disables request logging by default and uses no data volume. Docker, clients and proxies can retain operational information or copies of responses depending on their settings. Use synthetic credentials and content.

## Sharing and external services

The HTTP and HTTPS test listeners bind to NAS loopback. Request details are returned to the requesting client. A separately configured proxy or client can handle this data according to its own settings. Installation and updates can contact the TOS platform, GitHub Releases and Docker Hub.

## Retention and data requests

The administrator manages client access and any logs. Clients manage copied responses. Avoid including request data or credentials in public issue reports.
