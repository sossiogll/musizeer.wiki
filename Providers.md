# Providers

Providers add metadata search, downloading, lyrics, storage, synchronization, or audio identification. Each provider is a separate package and container image, distributed through a catalog. There are no provider implementations in this repository.

## Install providers

1. Add a catalog under **Administration → Sources**.
2. Review the provider's declared roles and requested permissions.
3. Install it. The gateway verifies the image digest and its declarations before running it.
4. Configure provider settings and connect any required accounts.

Providers run in restricted sandboxes. Network access, mounted folders, and resource limits are declared by each provider and enforced by the gateway. Installing a provider does not grant it arbitrary access to the host.

## Develop a provider

Start with the [provider template](https://github.com/sossiogll/musizeer-provider-template) and read the [provider author guide](https://github.com/sossiogll/musizeer/blob/master/docs/provider-authors.md). Providers use `musizeer_sdk`; they do not import host modules or access host infrastructure directly.

The SDK contract is in [`sdk/src/musizeer_sdk/interfaces.py`](https://github.com/sossiogll/musizeer/blob/master/sdk/src/musizeer_sdk/interfaces.py). Add a capability by extending the SDK contract with a generic optional method and declaration; the host must remain provider-agnostic.

More detail: [catalogs and sources](https://github.com/sossiogll/musizeer/blob/master/docs/catalog.md) · [gateway and sandboxes](https://github.com/sossiogll/musizeer/blob/master/docs/gateway.md).
