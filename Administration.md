# Administration and Operations

## Folders and library

Declare root folders in the administration UI, then set the system working folder and any provider library folders. Folder settings refer to a declared root and a relative path. Downloads are blocked until the working folder and active storage library folder are ready.

The gateway validates folders and mounts only the locations authorized by the configured roots. See [Folders in the deployment guide](https://github.com/sossiogll/musizeer/blob/master/docs/deployment.md#folders) and [ADR-0008](https://github.com/sossiogll/musizeer/blob/master/docs/adr/0008-library-roots-and-staging.md).

## Backups and credentials

Back up the database and `MUSIZEER_CREDENTIALS_KEY` together. Stored provider credentials are encrypted at rest; losing the key means reconnecting accounts. Key rotation is documented in the [credentials guide](https://github.com/sossiogll/musizeer/blob/master/docs/credentials.md).

Database migrations run through the `init` service before the API and workers start. Musizeer takes a backup before pending migrations by default. See [database migrations](https://github.com/sossiogll/musizeer/blob/master/docs/migrations.md).

## Upgrades

Follow the [upgrade procedure](https://github.com/sossiogll/musizeer/blob/master/docs/deployment.md#upgrading) and read release notes before upgrading. Keep secrets and backups safe, and do not bypass the migration/init step.

## Troubleshooting

- **Providers are not running:** check gateway health and its sandbox availability. Review the [gateway troubleshooting table](https://github.com/sossiogll/musizeer/blob/master/docs/gateway.md#troubleshooting).
- **Downloads are blocked:** verify that the working folder and active storage library folder are set and accepted.
- **Sign-in is unavailable:** check whether authentication is enabled and an administrator account exists; see the [permissions guide](https://github.com/sossiogll/musizeer/blob/master/docs/permissions.md).
- **Credentials appear disconnected after restore:** confirm the matching credentials key is available to the app and workers.
