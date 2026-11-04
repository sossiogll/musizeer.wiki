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

## Full repository documentation

### Project and contribution guides

- [Repository-README](Repository-README)
- [Development-Guide](Development-Guide)
- [End-to-End-Tests](End-to-End-Tests)
- [NOTICE](NOTICE)

### Product documentation

- [Architecture-Overview](Architecture-Overview)
- [catalog](catalog)
- [credentials](credentials)
- [delegation-webhook](delegation-webhook)
- [deployment](deployment)
- [gateway](gateway)
- [migrations](migrations)
- [permissions](permissions)
- [playlists](playlists)
- [postgresql](postgresql)
- [provider-authors](provider-authors)
- [provider-login](provider-login)
- [workers](workers)

### Architecture decision records

- [ADRs](ADRs)
- [ADR-0001-download-reliability-and-library-reconciliation](ADR-0001-download-reliability-and-library-reconciliation)
- [ADR-0002-provider-instance-identity](ADR-0002-provider-instance-identity)
- [ADR-0003-provider-file-exchange-workspace](ADR-0003-provider-file-exchange-workspace)
- [ADR-0004-stored-host-url-references](ADR-0004-stored-host-url-references)
- [ADR-0005-identity-data-and-reads](ADR-0005-identity-data-and-reads)
- [ADR-0006-provider-distribution-and-sandbox](ADR-0006-provider-distribution-and-sandbox)
- [ADR-0007-versions-compatibility-and-upgrades](ADR-0007-versions-compatibility-and-upgrades)
- [ADR-0008-library-roots-and-staging](ADR-0008-library-roots-and-staging)
- [ADR-0009-configuration-surface-and-environment-names](ADR-0009-configuration-surface-and-environment-names)
- [ADR-0010-rename-to-musizeer](ADR-0010-rename-to-musizeer)

