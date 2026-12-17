# Alertmanager Slack Webhook · P4-2

- **Secret name:** `alertmanager-slack-webhook`
- **Namespace:** `monitoring`
- **Type:** `Opaque`
- **Scope:** `--scope strict` (mã hóa bằng `D:\Project_DevOps\handoff-tv1\P3_SEALED_SECRETS_PUBLIC.pem` với `kubeseal v0.41.2`)
- **Required key:** `slack-webhook-url` (Slack Incoming Webhook cho kênh `#k3s-alert`)
- **Target path sau khi người dùng tự niêm phong:** `apps/monitoring/sealed-secrets/alertmanager-slack-webhook.yaml` (sau đó bỏ chú thích dòng `- sealed-secrets/alertmanager-slack-webhook.yaml` trong `apps/monitoring/kustomization.yaml`).

## Snippet bàn giao cho TV1 (Helm values `kube-prometheus-stack`)

```yaml
alertmanager:
  alertmanagerSpec:
    secrets:
      - alertmanager-slack-webhook
  config:
    global:
      resolve_timeout: 5m
    route:
      group_by: ["alertname", "namespace", "severity"]
      group_wait: 10s
      group_interval: 1m
      repeat_interval: 1h
      receiver: slack-k3s-alert
      routes:
        - matchers:
            - alertname="Watchdog"
          receiver: "null"
    receivers:
      - name: "null"
      - name: slack-k3s-alert
        slack_configs:
          - api_url_file: /etc/alertmanager/secrets/alertmanager-slack-webhook/slack-webhook-url
            channel: "#k3s-alert"
            send_resolved: true
            title: '[{{ if eq .Status "firing" }}CRITICAL{{ else }}RESOLVED{{ end }}] {{ .CommonLabels.alertname }}'
            text: '{{ range .Alerts }}*{{ .Labels.severity | toUpper }}* ({{ .Labels.namespace }}): {{ .Annotations.summary }}\n{{ .Annotations.description }}\n{{ end }}'
```
