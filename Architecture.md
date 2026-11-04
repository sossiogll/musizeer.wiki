# Architecture

Musizeer separates the host from providers. The host owns users, settings, credentials, the library, and policy. Providers are independent OCI images that answer contract calls; they do not get direct access to host infrastructure.

## Services

- **Frontend:** React application served by nginx, which proxies API requests.
- **API:** FastAPI routes and host services.
- **Workers:** Separate Celery queues for downloads, user-started jobs, and maintenance.
- **Database and Redis:** Persistent application data and task/event transport.
- **Provider gateway:** Installs and supervises provider images and runs each in a sandbox.

## Provider calls and isolation

The host communicates with providers through a versioned SDK protocol over Unix sockets. A provider runs in its own bubblewrap sandbox, without a network namespace connection, environment variables, or access to other providers' files. Declared network destinations are exposed through an egress proxy; file operations use per-provider workspaces.

Providers return data. The host applies policy such as identity matching, download approvals, retries, and library membership. Provider names and behavior are not hardcoded in host or frontend code.

## Main flows

- Search results are collected from installed metadata providers and reconciled by host-side matching.
- Download requests pass a common policy gate before they are queued or delegated.
- Library membership is derived from downloaded files, storage, and the sync index.
- Periodic work runs through routines on the worker queues.

See the detailed [architecture overview](https://github.com/sossiogll/musizeer/blob/master/docs/architecture.md), [worker topology](https://github.com/sossiogll/musizeer/blob/master/docs/workers.md), and [gateway guide](https://github.com/sossiogll/musizeer/blob/master/docs/gateway.md).
