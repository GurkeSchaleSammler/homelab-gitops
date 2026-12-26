# Argo CD unter https://argocd.gurkeschale.ch

Der Cloudflare-Tunnel `master512` veröffentlicht `argocd.gurkeschale.ch`.
Cloudflare legt für diesen Host einen proxied CNAME auf den Tunnel an.
Der Tunnel baut die Verbindung zu Cloudflare ausgehend auf.

| Tunnel-Einstellung | Wert |
| --- | --- |
| Veröffentlichter Hostname | `argocd.gurkeschale.ch` |
| Origin | `https://192.168.0.241:443` |
| Origin Server Name | `argocd.gurkeschale.ch` |
| TLS-Zertifikatsprüfung | Aktiv |

Der interne Traefik nimmt HTTPS für diesen TLS-Servernamen über `websecure`
entgegen und leitet TLS an `argocd-server:443` im Namespace `argocd` durch.
Argo CD terminiert TLS selbst und verwendet seine eigene Anmeldung.
Für einen direkten Zugriff aus dem Heimnetz kann der lokale DNS-Resolver
`argocd.gurkeschale.ch` auf `192.168.0.241` auflösen.

## GitOps und Zertifikat

Die Root-Application lädt `applications/argocd-access.yaml`. Die Anwendung
synchronisiert `route-internal.yaml` und `certificate.yaml` aus
`infrastructure/argocd-access`. Der ClusterIssuer `letsencrypt-cloudflare`
stellt das Zertifikat per DNS-01 aus. Argo CD liest das Zertifikat aus dem
Secret `argocd-server-tls`, auch nach einer Erneuerung.

`bootstrap/argocd-values.yaml` enthält die zugehörigen Einstellungen für
spätere Bootstrap-Helm-Aufrufe. Der laufende `argocd-server` akzeptiert TLS
auf Port 443.

## Zugriff prüfen

Auf `master512` prüfen, dass die Anwendung `Synced` und das Zertifikat `Ready` ist.

```sh
sudo k3s kubectl -n argocd get application argocd-access
sudo k3s kubectl -n argocd get ingressroutetcp argocd-internal
sudo k3s kubectl -n argocd get certificate argocd-server
curl --fail --show-error --resolve argocd.gurkeschale.ch:443:192.168.0.241 https://argocd.gurkeschale.ch/
```

Anschliessend `https://argocd.gurkeschale.ch/` von ausserhalb des Heimnetzes
öffnen. Die Argo-CD-Anmeldung soll über den Tunnel laden.
