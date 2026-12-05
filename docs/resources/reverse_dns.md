---
page_title: "rarecloud_reverse_dns Resource - terraform-provider-rarecloud"
description: |-
  The PTR record of a server's primary public IPv4: a cloud VM or a VPS.
---

# rarecloud_reverse_dns (Resource)

Manages the PTR record of a server's primary public IPv4, a cloud VM or a VPS (`GET`, `PUT` and `DELETE /v1/services/{id}/rdns`). The API derives the address from the server, so you never send an IP.

Changing `hostname` updates the record in place. Changing `service_id` creates a new resource. Destroying it removes only the PTR record, never the server. A refresh drops the resource from state when no PTR record exists.

The server must have a primary public IPv4 inside a RareCloud reverse zone; otherwise the API answers `INVALID_PARAM`. If the server was deleted outside Terraform, refresh and destroy fail with the API's error: remove the resource with `terraform state rm`.

## Example Usage

```terraform
resource "rarecloud_reverse_dns" "web" {
  service_id = rarecloud_server.web.id
  hostname   = "web.example.com"
}

# A VPS: its numeric service id, as shown in the console URL /servers/<id>.
resource "rarecloud_reverse_dns" "mail" {
  service_id = "14095"
  hostname   = "mail.example.com"
}
```

## Import

```shell
terraform import rarecloud_reverse_dns.web <server id>
```

The import reads `hostname`, `ip` and `ttl`. A server with no PTR record has nothing to import.

## Schema

### Required

- `service_id` (String) The server whose primary IPv4 receives the record: a `rarecloud_server.id` (cloud VM) or the numeric service id of a VPS. A change creates a new resource.
- `hostname` (String) Fully qualified hostname with at least two labels, for example `mail.example.com`. Write it in lower case without a trailing dot: the API normalizes it, and a value that differs fails the apply with an inconsistent result. A change updates the record in place.

### Read-Only

- `id` (String) Same value as `service_id`.
- `ip` (String) Primary public IPv4 resolved by the API.
- `ttl` (Number) PTR TTL in seconds.
