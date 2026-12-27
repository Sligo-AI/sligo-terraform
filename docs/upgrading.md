---
layout: page
title: "Upgrading"
description: "Upgrade Sligo Enterprise application and Terraform module versions."
---

## Application version

An app release records the Helm chart and Terraform module that were current at that moment. Those two keep their own version numbers.

```bash
bun terraform/resolve-release.ts v1.32.0
# helm=1.4.2
# terraform=v2.8.6
```

The manifest is `terraform/release-manifest.json` in [sligo-cloud](https://github.com/Sligo-AI/sligo-cloud), also attached to that app's GitHub Release.

In your own repository, set `app_version` to the image tag. Set `chart_version` and the module `ref` to the recorded companions. You can set either pin yourself when you need a different chart or module than the one recorded for that app version.

```hcl
app_version   = "v1.32.0"
chart_version = "1.4.2"
```

```hcl
source = "github.com/Sligo-AI/sligo-terraform//modules/gcp/gke?ref=v2.8.6"
```

Copy `examples/<cloud>` from that tag into your repository, then change `source` from the relative module path to the `ref` above. On a later upgrade, diff your root against the example at the new tag. A new secret is a module variable with a default, shown in that example. Set the value in your own `terraform.tfvars` or secret manager. Your `main.tf` needs a new argument only when the input has no default.

`make create-environment` still copies the published example once into `environments/` for anyone working inside this repository. That copy does not track later example edits.

## Kubernetes / Cluster Upgrades

- **AWS EKS:** Update `cluster_version` in variables, then `terraform apply`.
- **GCP GKE:** Update `cluster_version`, then apply.
- **Azure AKS:** Update `cluster_version`, then apply.

Test upgrades in a non-production environment first.

## Azure Managed Redis search (module 2.9.23)

Module version **2.9.23** always loads RediSearch on Azure Managed Redis. Azure cannot add it to an existing database, so the first apply recreates the database and **deletes all Redis data**, including conversation file lists and pending workflow approvals. In the plan, this is a change to `module` under `azurerm_managed_redis`, shown as an update and not as a replacement. Export the data before the apply and import it afterwards, or confirm it can be lost. An environment that sets `redis_url` is not affected, nor are AWS and GCP.

Set the new `app_version` in the same apply. The access key can change with the new database. Terraform reads the new key after the database is recreated, updates the Kubernetes secrets, and then rolls out the new images, so one apply is enough. If `app_version` does not change, the pods keep the old key: restart the app, backend, MCP gateway and Temporal worker. Import data stores again so they are indexed.

## AWS Aurora and the CloudWatch add-on

The module default Aurora PostgreSQL patch is **15.17**, and the Aurora instance has automatic minor version upgrades turned off. An environment still on 15.15 plans an upgrade to 15.17 in the database maintenance window. An environment already on a newer patch must set `aurora_engine_version` to that patch so Terraform does not plan a downgrade. ElastiCache stays on the Redis 7 family and does not pin a patch.

The CloudWatch Observability add-on still follows the latest build (`cloudwatch_observability_most_recent = true`). Set that to false and set `cloudwatch_observability_addon_version` to the installed version when an apply should leave the add-on on that build.

---

[← Back to overview](../)
