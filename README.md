# ESP Service Adapter

A minimal PHP proxy created for posting JSON event payloads to a SAS Event Stream Processing HTTP publish/subscribe endpoint.

The endpoint accepts:

- `espRequestUrl` — the target ESP URL;
- `espRequestData` — the payload to forward.

## Historical usage

Host `index.php` on a PHP server and send the two parameters in a request. The script forwards the payload and returns the target response.

## Security warning

The implementation accepts an arbitrary target URL, has no authentication, and performs no validation. Deploying it as written creates a server-side request forgery risk and can expose internal services. Do not run it on a public or trusted network.

Use a modern authenticated service with a fixed destination allowlist, strict request validation, timeouts, and structured error handling instead.

## Status

Unmaintained proof of concept from 2016.
