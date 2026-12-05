---
page_title: "rarecloud_domain_quote Data Source - terraform-provider-rarecloud"
description: |-
  What registering or transferring a list of domains costs, with VAT, and whether the credit covers it.
---

# rarecloud_domain_quote (Data Source)

Prices up to 20 domains at once (`POST /v1/domains/quote`): whether each one can be ordered, its price, and the subtotal, VAT and total of the ones that can, in integer cents of `currency`. It also says whether the account's credit covers the total. The quote orders nothing. Requires the `domains:read` scope on the token. `real_credit_cents` and `shortfall_cents` also need billing read access (`billing:read`) and are null without it; `affordable` is always set.

Domains are paid from credit only, never promotional bonus. Registration stays one [`rarecloud_domain`](https://registry.terraform.io/providers/RareCloudio/rarecloud/latest/docs/resources/domain) per domain; use `for_each` for several. Each places its own order. A data source is read on every plan, and a domain you already registered quotes as `unavailable` with no price in the total, so do not make every plan fail on `orderable`.

## Example Usage

```terraform
locals {
  domains = ["example.com", "example.net", "example.org"]
}

data "rarecloud_domain_quote" "sites" {
  domains = local.domains
  years   = 1

  # Stops the plan before any order when the credit does not cover the total.
  # Once registered, the domains quote as unavailable and add nothing to the
  # total, so do not gate every plan on `orderable`.
  lifecycle {
    postcondition {
      condition     = self.affordable
      error_message = "Not enough credit: the order costs ${self.total_cents / 100} ${self.currency} including VAT."
    }
  }
}

output "not_orderable" {
  value = [for i in data.rarecloud_domain_quote.sites.items : "${i.domain}: ${i.status}" if !i.orderable]
}

output "total_with_vat" {
  value = format("%.2f %s", data.rarecloud_domain_quote.sites.total_cents / 100, data.rarecloud_domain_quote.sites.currency)
}

resource "rarecloud_domain" "site" {
  for_each = toset(local.domains)

  domain = each.value
  years  = 1

  depends_on = [data.rarecloud_domain_quote.sites]
}
```

## Schema

### Required

- `domains` (List of String) Domains to price, 1 to 20 (for example `["example.com", "example.net"]`). The API trims, lowercases and removes duplicates, keeping the order.

### Optional

- `type` (String) `register` (the default) or `transfer`.
- `years` (Number) Registration or transfer period, 1 to 10 years (default 1). Each domain is priced at the price of this period; a period the extension does not offer is `no_pricing` (most transfers are offered for 1 year only).

### Read-Only

- `currency` (String) ISO currency code of every amount, for example `EUR`.
- `tax_rate_percent` (Number) VAT rate applied to the subtotal, in percent.
- `items` (Attributes List) One entry per domain, in request order. (see [below for nested schema](#nestedatt--items))
- `subtotal_cents` (Number) Sum of `net_cents` of the orderable domains, excluding VAT.
- `vat_cents` (Number) VAT on the subtotal.
- `total_cents` (Number) Subtotal plus VAT: what the order costs.
- `real_credit_cents` (Number) Credit available for domains (promotional bonus excluded). Null without billing read access.
- `shortfall_cents` (Number) How much to add to the balance before ordering (0 when covered). Null without billing read access.
- `affordable` (Boolean) Whether the credit covers `total_cents`. Always set.

<a id="nestedatt--items"></a>
### Nested Schema for `items`

Read-Only:

- `domain` (String) The normalized domain name.
- `status` (String) `available`, `unavailable`, `premium`, `invalid`, `no_pricing` or `error`.
- `orderable` (Boolean) True only for `available`: the domain can be ordered here.
- `per_year_cents` (Number) The 1-year price, excluding VAT. Null when there is no price, or the extension has no 1-year period.
- `net_cents` (Number) This domain's line for the whole period (the price of that period, not always `per_year_cents` x years), excluding VAT. Null when the domain is not orderable.
- `message` (String) Why the domain cannot be ordered, when the API says (for example a premium domain). Null otherwise.
