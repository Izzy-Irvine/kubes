# Security decisions and follow-ups

Updated 2026-12-08.

## Accepted risks

- Repository/deployment trust, including the Terraform AWS administrator role:
  accepted by Izzy, who is the only person with direct repository write access.
- The writable Longhorn backup target and lack of an independently protected
  immutable/offline copy: accepted by Izzy.

## Network boundaries

- Every public Gateway listener accepts routes only from its application's
  namespace. The stopped applications retain their listeners and routes.
- Longhorn UI ingress is limited to its dedicated Tailscale ingress proxy. Its
  egress is limited to DNS and the manager API. The chart's internal manager
  policy remains enabled; Alloy can access only `GET /metrics` on port 9500,
  rather than receiving access to the management API on the same port.
- Home Assistant HTTP access is limited to its dedicated Tailscale proxy and
  node health probes. Its egress is still unrestricted so existing local-device
  integrations continue to work; narrowing that requires an integration inventory.
- Immich and S3 accept application traffic only from their own Tailscale proxies,
  rather than every operator-managed proxy.
- The public website has Gateway-only ingress and no egress. Minecraft's router
  accepts the game port, limits its control API to node probes, and can contact
  only DNS, the Kubernetes API and the configured backend namespaces. The status
  monitor accepts metrics scrapes from Alloy and can reach DNS and Minecraft
  servers, not arbitrary internal management ports.
- The Discord bot has no ingress and only DNS/public HTTPS egress. Stremio has
  dedicated VPN-proxy ingress and DNS/public-internet egress; LAN, cluster,
  link-local and CGNAT destinations are excluded from its general egress rule.

These are application network boundaries. They do not narrow the live tailnet's
membership/access grants, and node-level access remains trusted.

Post-deployment checks confirmed VPN UI access, blocked access from unrelated
pods/proxies, healthy Longhorn metrics and storage, and working Minecraft status
routing. From the Alloy collector, `GET /metrics` returned 200 while
`GET /v1/volumes` returned 403. The Palworld game socket was listening on UDP/8211.

Further isolation candidates are Grafana/Alertmanager administration, Omada's
management interface (without blocking device adoption/inform traffic), and
Home Assistant's integration-specific outbound access. Pocket ID's broad
cluster-client allowance should be reviewed alongside its client migration.

## Home Assistant: device-scoped Zigbee access

The coordinator is on `rusty`. The existing Talos udev rule exposes it as
`/dev/zigbee`, and Home Assistant sees it at `/dev/ttyUSB0`. Inspection found a
root-owned character device, mode `0600`, major/minor `188:0`.

The existing hostPath mount provides the device node but does not grant the
container runtime's device-cgroup permission. Simply removing `privileged` is
therefore insufficient. A Kubernetes device plugin can allocate the single
device and supply that runtime permission, allowing Home Assistant itself to
run without full privilege.

The [generic device plugin](https://github.com/squat/generic-device-plugin)
supports individual serial-device paths and container mount paths. A candidate
device definition is:

```json
{"name":"zigbee","groups":[{"paths":[{"path":"/dev/zigbee","mountPath":"/dev/ttyUSB0"}]}]}
```

Migration steps:

1. Deploy a digest-pinned plugin only on `rusty`, in a separate privileged
   namespace. Scope it to this device; do not use the example's broad device
   discovery configuration. The plugin needs trusted kubelet/device access,
   but the network-facing Home Assistant application would no longer have it.
2. Verify Talos kubelet plugin registration, symlink handling and advertisement
   of one `devic.es/zigbee` resource.
3. Request/limit `devic.es/zigbee: 1` on Home Assistant. Remove its Zigbee hostPath
   and volumeMount, and remove `privileged: true`. Keep the container path stable.
   The existing root-starting init process and device ownership must be accounted
   for separately from full container privilege.
4. Verify startup, coordinator access, existing Zigbee devices, pod recreation
   and USB reconnect behaviour. Then remove Home Assistant's privileged namespace
   exemption and enforce baseline Pod Security there.

This is investigated, not deployed. The current working device setup remains
in place; network access to Home Assistant is now restricted. No Talos reboot is
needed just to investigate or install the plugin.

References:

- [Kubernetes device plugins](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/)
- [Generic device plugin configuration](https://github.com/squat/generic-device-plugin#usage)

## Image pinning and Renovate

Directly managed application images use `tag@sha256:...`. Retaining a floating
tag such as `latest` or `java21` alongside a digest does not make the deployed
image mutable: the runtime pulls the digest. Renovate proposes new digests as
PRs, retaining the existing weekly schedule and review process.

Both plain Kubernetes manifests and Flux HelmRelease values are scanned.
Immich server and machine-learning have separate repository/tag/digest settings;
one shared digest cannot identify two different images. Beans' hardcoded chart
image is pinned in a named-container post-renderer patch, also detected by Renovate.

Exceptions:

- `ghcr.io/tomay0/odincards` remains excluded because registry lookup is already
  known to fail; the application remains at zero replicas.
- The completed `zfs/copy-job*.yaml` migration Jobs are excluded. Changing their
  pod templates is rejected, and recreating them could repeat destructive copy
  operations.
- Flux bootstrap-generated files remain untouched. Images inherited from other
  Helm charts continue to follow their chart-managed defaults unless explicitly
  overridden; this is not a lock of every transitive chart image.

Digest pins do not freeze software downloaded at container startup, such as
Palworld's existing update-on-boot behaviour or game plugins.

## Pocket ID reminder

Deferred at Izzy's request; also recorded in `todo`:

- Recover administrator access and enrol passkeys for `auth.tail797fc.ts.net`.
  Passkeys for the previous hostname cannot authenticate at the new hostname.
- Update and test every relying party's issuer URL, callbacks and ability to
  reach the VPN-only provider. Keep a working administrator recovery path.

This is a persistent follow-up, not a scheduled notification.
