# Musizeer

Musizeer is a self-hosted, provider-agnostic music manager. Search catalogs, manage favorites and playlists, download music into your library, and keep it in sync with a media server.

Providers are separate programs installed from catalogs. Musizeer does not hardcode provider names; the host decides how data is matched, stored, and acted on.

## Get started

- [Install Musizeer](Getting-Started) with Docker Compose.
- [Understand the architecture](Architecture), including the provider gateway and sandbox model.
- [Install and configure providers](Providers).
- [Operate and administer an instance](Administration).

## Documentation

This Wiki is an introduction. The repository documentation is the source of truth for detailed procedures:

- [Deployment guide](https://github.com/sossiogll/musizeer/blob/master/docs/deployment.md)
- [Architecture overview](https://github.com/sossiogll/musizeer/blob/master/docs/architecture.md)
- [Sources and catalogs](https://github.com/sossiogll/musizeer/blob/master/docs/catalog.md)
- [Provider gateway](https://github.com/sossiogll/musizeer/blob/master/docs/gateway.md)
- [Permissions](https://github.com/sossiogll/musizeer/blob/master/docs/permissions.md)
- [PostgreSQL](https://github.com/sossiogll/musizeer/blob/master/docs/postgresql.md)
- [All documentation](https://github.com/sossiogll/musizeer/tree/master/docs)

## Contributing

Start with the [README](https://github.com/sossiogll/musizeer#develop). Providers are developed in their own repositories; see the [provider author guide](https://github.com/sossiogll/musizeer/blob/master/docs/provider-authors.md).
