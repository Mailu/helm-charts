# Migration guide

- [Upgrading to 3.0](#upgrading-to-30)
- [Upgrading to 1.0.0](#upgrading-to-100)

## Upgrading to 3.0

Chart 3.0 runs the Mailu release that follows 2024.06. It does not work with Mailu 2024.06 images: stay on chart 2.x to keep them.

> [!CAUTION]
> The first start changes the layout of the mail store, and there is no way back.
> To return to chart 2.x you must restore a backup made **before** the upgrade.

### Before you upgrade

1. Remove the values that no longer exist, see [Removed values](#removed-values).
2. Convert your Dovecot overrides to Dovecot 2.4, see [Dovecot overrides](#dovecot-overrides).
3. If you set `dovecot.updateStrategy`, `postfix.updateStrategy` or `admin.updateStrategy`, remove it or set only
   `type: Recreate`. Kubernetes rejects `rollingUpdate` settings together with `Recreate`.
4. Remove `dovecot.startupProbe`, `admin.startupProbe` and `webdav.startupProbe` from your values, or set them at least as high
   as the new defaults, with `enabled: true`. This matters most if your file is a full copy of the 2.x `values.yaml`: it still
   has `enabled: false` and `failureThreshold: 3`, and Kubernetes would then interrupt the migration again and again. We
   recommend to keep only your own changes in your values file, not a full copy, so that you get the new defaults.
5. Check the startup time allowed for Dovecot, see [Mailbox migration](#mailbox-migration).
6. Stop Mailu by scaling its deployments to 0, so that nothing changes during the backup.
7. Back up the database and all volumes: admin (with the DKIM keys), dovecot, postfix, rspamd, and webmail and webdav if you
   use them. Check that you can restore the backup.

Then upgrade. Do not use `helm upgrade --atomic` (`--rollback-on-failure` in Helm 4): a rollback in the middle of the
migration would start the old version on a partly migrated store. If you use `--wait`, set a `--timeout` longer than the
migration.

### Mailbox migration

Before Dovecot starts for the first time, Mailu moves every mailbox to a new directory layout and reads every message. Mail is
not available until this is done. The duration depends on the number and size of the messages and on the speed of the storage.

- `dovecot.startupProbe` is now enabled and allows 6 hours (`failureThreshold: 2160` x `periodSeconds: 10` = 21600 seconds).
  Raise `failureThreshold` if your store may need longer. If the time runs out, the container is restarted and reads all
  messages again, so a value that is too low may never let the migration finish.
- The migration needs the admin pod, because it reads the list of mailboxes from it.
- Follow the progress in the logs of the dovecot pod.
- Kubernetes may report the dovecot deployment as not progressing after 10 minutes. This is only a status, it does not stop
  the migration.
- After Dovecot has started, indexes are rebuilt in the background. Mail works during this time, but searches can be
  slow or incomplete and the load is higher.

`admin.startupProbe` is now enabled too and allows 10 minutes for the database migration. `webdav.startupProbe`
also allows 10 minutes, because the image sets the owner of all stored files before the service starts.

Dovecot, Postfix and admin now use the `Recreate` update strategy, so that two versions never work on the same data. Each update
of these pods therefore causes a short interruption.

Dovecot keeps runtime libraries in a memory volume of up to 128Mi. It counts against the memory limit of the container: raise
`dovecot.resources.limits.memory` if you set it tightly.

### Dovecot overrides

Mailu now uses Dovecot 2.4, which has a different configuration syntax. **Dovecot does not start with a 2.3 override that it
cannot read.** This applies to `dovecot.overrides`, and to a `proxy.conf` override for the front pod if you mount one.

- Follow the [Dovecot 2.3 to 2.4 upgrade guide](https://doc.dovecot.org/2.4.0/installation/upgrade/2.3-to-2.4.html).
- Do not set `dovecot_config_version`: Mailu sets it, and it can only be set once.
- Metrics (needed for `dovecot.serviceMonitor`) use a
  [new `group_by` syntax](https://doc.dovecot.org/2.4.0/core/config/statistics.html):

```text
# Dovecot 2.3
metric mail_delivery {
  filter = event=mail_delivery_finished
  group_by = duration:exponential:1:5:10
}

# Dovecot 2.4
metric mail_delivery {
  filter = event=mail_delivery_finished
  group_by duration {
    method exponential {
      min_magnitude = 1
      max_magnitude = 5
      base = 10
    }
  }
}
```

A complete example is in the comments of `dovecot.overrides` in `values.yaml`.

### Removed values

Mailu no longer supports custom web paths.

| Removed value | Fixed path |
| ------------- | ---------- |
| `admin.uri`   | `/admin`   |
| `webmail.uri` | `/webmail` |
| `api.webPath` | `/api`     |

The chart refuses to install if one of them is set to another path. Update bookmarks, API clients and your own ingress rules if
you used a custom path.

`webmail.type` must be `roundcube` or `snappymail`. To disable webmail, set `webmail.enabled` to `false`.

If you mount your own webmail overrides, use the new directories `/roundcube-overrides` and `/snappymail-overrides`.

### Authentication tokens

Mailu now requires authentication tokens for mail clients by default, and no longer accepts the account password there. The
chart keeps `authRequireTokens: false`, so mail clients continue to work with passwords. We recommend to create a token for
each mail client, and then to set `authRequireTokens` to `true`. Signing in to the web interface is not affected.

### Quarantine storage

Rejected messages are now kept for 90 days in `/data/quarantine` of the admin pod. Make sure that the volume has room for
them: a message can be as large as `limits.messageSizeLimitInMegabytes`. Change the number of days with
`admin.quarantineRetentionDays`.

The value that sets the size of this volume depends on `persistence.single_pvc`:

- `true` (default): all components share one volume, its size is `persistence.size`.
- `false`: the admin pod has its own volume, its size is `admin.persistence.size`.

### Internal port for released messages

When an administrator releases a message from the quarantine, the admin pod sends it to Postfix on the new port 10026. This port
is only on the internal Service. It skips the spam filter and accepts mail from every pod with an address inside `subnet`.

Set `networkPolicy.enabled` to `true` to limit access to the pods of this release. This needs a network plugin that enforces
network policies.

### Initial account

Mailu currently ignores the settings of `initialAccount`: no account is created on a new installation. Existing accounts are not
affected. Create the first administrator in the admin container:

```bash
kubectl exec -it deployment/<fullname>-admin -- flask mailu user add me@example.net
kubectl exec -it deployment/<fullname>-admin -- flask mailu admin add me@example.net
```

The first command prints a link to set the password. It works once and expires; keep it private.

## Upgrading to 1.0.0

Version `1.0.0` is a major release of Mailu Helm Chart. It is not compatible with previous versions.
This guide will help you migrate your data from a previous version to `1.0.0`.

**We strongly recommend to backup your data before migrating. We will not be responsible in case of any loss of data.**

### Migration steps

1. Backup your data
2. Create a new `values.yaml` file (we recommend to create a new one from scratch)
3. Uninstall the previous version of the chart
4. Install the new version of the chart
5. Restore your data

In-place upgrade could be possible but is not supported.
If you want to perform an in-place upgrade and you are using the built-in MySQL database, you will need to migrate your data manually and backup your existing data **before** attempting the upgrade.
You will also need to manually delete the existing `Ingress`, as well as all existing `Deployment` resources.

**Running the upgrade will remove the existing MySQL deployment and data!**

### Breaking changes

- The embedded MySQL database has been removed from this chart.
  This chart can now deploy MariaDB or Postgresql database using the Bitnami charts.
  An external database can also be configured.
- The embedded Redis installation has been removed from this chart.
  This chart will now deploy Redis using the Bitnami charts.
- Several configuration keys have been renamed, please see more in the [Values mapping](#values-mapping) section.

### Values mapping

| Old configuration key                   | New configuration key                       | Comments                                                                                                            |
| --------------------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `database.type`                         | `-`                                         | Removed. Use `postgresql.enabled` or `mariadb.enabled` instead.                                                     |
| `database.roundcubeType`                | `-`                                         | Removed. Use `postgresql.enabled` or `mariadb.enabled` instead.                                                     |
| `database.mysql.roundcubeDatabase`      | `global.database.roundcube.database`        |                                                                                                                     |
| `database.mysql.roundcubePassword`      | `global.database.roundcube.password`        | Ignored if using `global.database.roundcube.existingSecret`                                                         |
| `database.mysql.roundcubeUser`          | `global.database.roundcube.username`        |                                                                                                                     |
| `database.mysql.rootPassword`           | `mariadb.auth.rootPassword`                 | Check [Bitnami MariaDB](https://artifacthub.io/packages/helm/bitnami/mariadb) for more configuration options.       |
| `database.mysql.database`               | `mariadb.auth.database`                     | Check [Bitnami MariaDB](https://artifacthub.io/packages/helm/bitnami/mariadb) for more configuration options.       |
| `database.mysql.user`                   | `mariadb.auth.username`                     | Check [Bitnami MariaDB](https://artifacthub.io/packages/helm/bitnami/mariadb) for more configuration options.       |
| `database.mysql.password`               | `mariadb.auth.password`                     | Check [Bitnami MariaDB](https://artifacthub.io/packages/helm/bitnami/mariadb) for more configuration options.       |
| `database.postgresql.roundcubeDatabase` | `global.database.roundcube.database`        |                                                                                                                     |
| `database.postgresql.roundcubePassword` | `global.database.roundcube.password`        | Ignored if using `global.database.roundcube.existingSecret`                                                         |
| `database.postgresql.roundcubeUser`     | `global.database.roundcube.username`        |                                                                                                                     |
| `-`                                     | `postgresql.auth.postgresPassword`          | Check [Bitnami Postgresql](https://artifacthub.io/packages/helm/bitnami/postgresql) for more configuration options. |
| `database.postgresql.database`          | `postgresql.auth.database`                  | Check [Bitnami Postgresql](https://artifacthub.io/packages/helm/bitnami/postgresql) for more configuration options. |
| `database.postgresql.user`              | `postgresql.auth.username`                  | Check [Bitnami Postgresql](https://artifacthub.io/packages/helm/bitnami/postgresql) for more configuration options. |
| `database.postgresql.password`          | `postgresql.auth.password`                  | Check [Bitnami Postgresql](https://artifacthub.io/packages/helm/bitnami/postgresql) for more configuration options. |
| `mail.messageSizeLimitInMegabytes`      | `limits.messageSizeLimitInMegabytes`        |                                                                                                                     |
| `mail.authRatelimit`                    | `limits.authRatelimit.ip`                   | Additional limits available, please see `values.yaml` file for more options.                                        |
| `front.externalService.pop3.pop3`       | `front.externalService.services.pop3`       |                                                                                                                     |
| `front.externalService.pop3.pop3s`      | `front.externalService.services.pop3s`      |                                                                                                                     |
| `front.externalService.imap.imap`       | `front.externalService.services.imap`       |                                                                                                                     |
| `front.externalService.imap.imaps`      | `front.externalService.services.imaps`      |                                                                                                                     |
| `front.externalService.smtp.smtp`       | `front.externalService.services.smtp`       |                                                                                                                     |
| `front.externalService.smtp.smtps`      | `front.externalService.services.smtps`      |                                                                                                                     |
| `front.externalService.smtp.submission` | `front.externalService.services.submission` |                                                                                                                     |
| `front.controller.kind`                 | `-`                                         | Removed for now, using `Deployment` kind. To be addressed at a later stage.                                         |
| `certmanager.*`                         | `-`                                         | Removed. Configure using annotations on `ingress.annotations` to generate a valid certificate instead.              |
| `ingress.tlsFlavor`                     | `ingress.tlsFlavorOverride`                 |                                                                                                                     |
| `ingress.externalIngress`               | `ingress.enabled`                           |                                                                                                                     |
| `roundcube.*`                           | `webmail.*`                                 | `roundcube` has been renamed to `webmail`                                                                           |
