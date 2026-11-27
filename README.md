# terraform-provider-powerdns

The Terraform PowerDNS provider allows you to manage PowerDNS zones, records, views, and networks using Terraform. It is maintained by mmianl.

## Requirements

- [Terraform](https://www.terraform.io/downloads.html) 1.11.x
- [Go](https://golang.org/doc/install) >=1.27.x (to build the provider plugin)
- [Goreleaser](https://goreleaser.com) >=v6.3.x (for releasing provider plugin)

### PowerDNS versions

The provider is tested against PowerDNS Authoritative 4.9, 5.0 and 5.1, paired
with PowerDNS Recursor 5.1, 5.3 and 5.4. It is also run against the next
releases, Authoritative 5.2 and Recursor 5.5, where a failure is reported but
does not block a change. Older releases mostly work, but some
resources depend on features that arrived in a particular version:

| Feature | Resources | Requires |
| --- | --- | --- |
| Views and networks | `powerdns_view_zone_association`, `powerdns_network` | Authoritative 5.0+, LMDB backend with `views=yes` and a non-zero `zone-cache-refresh-interval` |
| Record comments | `comments` on `powerdns_record` | A backend that stores comments. LMDB gained this in Authoritative 5.1 |
| Catalog zones | `catalog` on `powerdns_zone` | Authoritative 4.7+ |
| Recursor resources | `powerdns_recursor_config`, `powerdns_recursor_forward_zone` | A recursor with `api-config-dir` set, which makes its API writable |

Everything else works on Authoritative 4.5 and newer.

Some of this depends on the storage backend rather than the version. The
acceptance tests run against both LMDB and gpgsql for that reason:

| Feature | LMDB | gpgsql |
| --- | --- | --- |
| Views and networks | Yes, from 5.0 | No |
| Record comments | From 5.1 | Yes |
| Autoprimaries | No | Yes |

The tests ask the server what it supports and skip what it cannot do, so the
same suite is meaningful against either backend.

The Go and Goreleaser minimum versions were set to be able to build plugin for Darwin/ARM64 architecture [see goreleaser notes.](https://goreleaser.com/deprecations/#builds-for-darwinarm64)

## Using the Provider

```hcl
terraform {
  required_providers {
    powerdns = {
      source = "mmianl/powerdns"
      version = "1.8.1"
    }
  }
}

provider "powerdns" {
  server_url          = "https://host:port/"  # authoritative server url (can also be provided with PDNS_SERVER_URL variable)
  server_id           = "localhost"           # authoritative server ID (can also be provided with PDNS_SERVER_ID variable)
  recursor_server_url = "https://host:port/"  # recursor server url (can also be provided with PDNS_RECURSOR_SERVER_URL variable)
  api_key             = "secret"              # can also be provided with PDNS_API_KEY variable
}

# Note: The provider supports both PowerDNS Authoritative Server and PowerDNS Recursor.
# Configure server_url for authoritative operations and recursor_server_url for recursor operations.
```

### Supported authoritative resources

- `powerdns_zone`
- `powerdns_zone_metadata`
- `powerdns_record`
- `powerdns_record_soa`
- `powerdns_ptr_record`
- `powerdns_reverse_zone`
- `powerdns_view_zone_association`
- `powerdns_network`
- `powerdns_tsigkey`
- `powerdns_zone_cryptokey`
- `powerdns_zone_notify`
- `powerdns_zone_rectify`

### Supported recursor resources

- `powerdns_recursor_config`
- `powerdns_recursor_forward_zone`

For detailed usage see [provider's documentation page](https://registry.terraform.io/providers/mmianl/powerdns/latest/docs)

## Environment Variables

The provider supports configuration via environment variables as an alternative to the provider block configuration:

- `PDNS_SERVER_URL` - The URL of the PowerDNS Authoritative Server (e.g., `https://host:port/`)
- `PDNS_SERVER_ID` - The ID of the PowerDNS Authoritative Server (defaults to `localhost`)
- `PDNS_API_KEY` - The API key for authenticating with the PowerDNS server
- `PDNS_RECURSOR_SERVER_URL` - The URL of the PowerDNS Recursor Server (e.g., `https://host:port/`)
- `PDNS_RECURSOR_SERVER_ID` - The ID of the PowerDNS Recursor Server (defaults to `localhost`)

When these environment variables are set, you can use the provider without explicit configuration:

```hcl
provider "powerdns" {}
```

## Building The Provider

Clone the provider repository:

```sh
$ git clone git@github.com:mmianl/terraform-provider-powerdns.git

Navigate to repository directory:

```sh
$ cd terraform-provider-powerdns
```

Build repository:

```sh
$ go build
```

This will compile and place the provider binary, `terraform-provider-powerdns`, in the current directory.

## Developing the Provider

If you wish to work on the provider, you'll first need [Go](http://www.golang.org) installed on your machine (version 1.11+ is _recommended_).
You'll also need to have `$GOPATH/bin` in your `$PATH`.

Make sure the changes you performed pass linting:

```sh
$ make lint
```

To install the provider, run `make build`. This will build the provider and put the provider binary in the current working directory.

```sh
$ make build
```

In order to run local provider tests, you can simply run `make test`.

```sh
$ make test
```

For running acceptance tests locally, you'll need to use `docker-compose` to prepare the test environment:

```sh
docker-compose run --rm setup
```

After setup is done, run the acceptance tests with `make testacc` (note the env variables needed to interact with the PowerDNS container)

- HTTP

```sh
~$  PDNS_SERVER_URL=http://localhost:8081 \
    PDNS_API_KEY=secret \
    make testacc
```

- HTTPS

```sh
~$  PDNS_SERVER_URL=localhost:4443 \
    PDNS_API_KEY=secret \
    PDNS_CACERT=$(cat ./tests/files/ssl/rootCA/rootCA.crt) \
    make testacc
```

And finally cleanup containers spun up by `docker-compose`:

```sh
~$ docker-compose down
```
