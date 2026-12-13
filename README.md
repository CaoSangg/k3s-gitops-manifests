# Song API · GitOps

Đích dự kiến `CaoSangg/k3s-gitops-manifests`, nhánh main. P3-1 chỉ tạo repo local. Chỉ build overlay. Base chứa tên image logic và hostname mẫu. Chưa có bốn SealedSecret, chưa sẵn sàng để sync live.

| Overlay | Namespace | Ingress | Phạm vi |
|---|---|---|---|
| dev | song-management-dev | song-api.dev.invalid | Chỉ validate offline. Dùng bản sao CA công khai, không cấp DSN dev. |
| prod | song-management | app.13.219.24.19.nip.io | Lab sau phê duyệt, Traefik và song-api-tls. |

## Kiểm tra local

Kustomize v5.8.3, kubeconform v0.8.0, Kubernetes 1.35.10. Dùng cache schema strict cục bộ. Chạy từ root repo bằng Bash với SCHEMAS là đường dẫn tuyệt đối. Không bỏ qua schema thiếu.

```bash
set -euo pipefail
validate() {
  kubeconform -strict -summary -kubernetes-version 1.35.10 \
    -schema-location "$SCHEMAS/{{.ResourceKind}}{{.KindSuffix}}.json" \
    -schema-location "$SCHEMAS/{{.ResourceKind}}-{{.ResourceAPIVersion}}.json" \
    -schema-location "$SCHEMAS/{{.ResourceKind}}.json"
}
for stage in dev prod; do
  kustomize build "apps/song-api/overlays/$stage" | validate
done
for file in argocd/*.yaml; do validate < "$file"; done
```

- Schema core và workload từ [Kubernetes 1.35.10 strict](https://github.com/yannh/kubernetes-json-schema/tree/master/v1.35.10-standalone-strict). Trích `spec.versions[].schema.openAPIV3Schema` của phiên bản v1alpha1 từ [Application](https://github.com/argoproj/argo-cd/blob/v3.6.6/manifests/crds/application-crd.yaml) và [SealedSecret](https://github.com/bitnami/sealed-secrets/blob/helm-v2.22.0/helm/sealed-secrets/crds/bitnami.com_sealedsecrets.yaml) thành `application-v1alpha1.json` và `sealedsecret-v1alpha1.json`. Kiểm tra schema không thay thế admission hay thử controller.
- Máy TV2 dùng PowerShell tại thư mục cha, chạy `python -B .p3-offline-tools/validate-p3.py`. Script ngoài Git dùng cache, kiểm thêm từng spec Phase 2, CA, nguồn SHA, digest, wave và Lua. Đây là kiểm tra snapshot P3-1, cần cập nhật kỳ vọng khi đổi release hoặc thêm ciphertext.
- Hai bản `certs/ca-bundle.pem` giống hệt file public `GATE2_RDS_CA_us-east-1.pem` ở thư mục gốc workspace. SHA-256 `b1711d12bae51838581281e23b6cb97b1074016873b4dafc80ed14002462dd77`. Ba CA, không có private key. Chỉ cho phép public CA đã review ở hai đường dẫn này.

## Contract phát hành

CI build runtime một lần, scan trước khi push tag Git SHA đủ 40 ký tự. Không rebuild. Đối chiếu nội dung đã scan và digest Harbor. Cập nhật `images[].digest` và `commonAnnotations.song-management.dev/source-sha` trong cùng commit. Không publish khi gate lỗi, Harbor unavailable hoặc SHA đã cũ. CI dùng SSH Deploy Key Write riêng, Argo CD dùng SSH Read-Only riêng. Xác minh host key GitHub bằng danh sách pin đã duyệt, không tắt StrictHostKeyChecking.

| Wave | Điều kiện |
|---|---|
| 0 | Namespace, ConfigMap rds-ca có hậu tố hash, [bốn SealedSecret](apps/song-api/overlays/prod/sealed-secrets/README.md) sau P3-3. Cả hai Pod spec phải tham chiếu đúng tên ConfigMap sinh ra. |
| 1 | Job song-migrate, Sync Hook, BeforeHookCreation, OnFailure, backoffLimit 3, hạn 600 giây. Chạy alembic upgrade head bằng song-db-migrator. Giữ Job lỗi để chẩn đoán trước lần chạy mới. |
| 2 | Deployment song-api dùng song-db-app, ClusterIP Service và Traefik Ingress. Worker, Restricted, UID/GID 10001, TLS verify-full và cùng digest với Job. |

## Day-1 adoption · chỉ sau phê duyệt

1. TV1 kiểm quyền của project `default` trong [Application](argocd/song-api-prod.yaml), giới hạn repo, namespace và quyền quản lý Namespace trước khi nhận workload. Đăng ký SSH và pin host keys. Application nằm ngoài đường dẫn đồng bộ, chỉ theo dõi prod. Giữ Auto-Sync, Prune, Self-Heal tắt.
2. TV1 merge khóa `data` của [snippet](argocd/argocd-cm-sealedsecret-health.yaml) vào Helm values quản lý argocd-cm, giữ các khóa khác. Kiểm tra controller báo observedGeneration hiện tại và Synced=True. Status thiếu, cũ hoặc Unknown phải chờ. False phải Degraded. Thử lỗi và xác nhận Wave 1 không chạy sớm.
3. Kiểm bốn Secret đầu ra và quy trình chuyển quyền quản lý. Review diff với tài nguyên Phase 2, tracking, selector bất biến, Namespace dùng chung, TLS, Job migration cũ, ConfigMap rds-ca tên cũ và tên có hash mới. Dừng nếu cần xóa, thay thế ngoài dự kiến hoặc có hai owner. Không tự xóa Secret hay CA cũ.
4. Manual full sync sau duyệt. Không selective sync vì có hook. Kiểm Wave 0, Job Complete đúng revision, grants, rollout, digest, probes, HTTPS CRUD và persistence. Lưu lỗi đã lọc trước retry. Một replica kế thừa Phase 2 cần sức chứa thêm một Pod khi surge. Đo tải HTTP trực tiếp.
5. Chỉ sau diff sạch, Synced & Healthy và review danh sách prune mới bật block automated, prune và selfHeal qua thay đổi được duyệt.

## Rollback

Chọn commit GitOps chỉ chứa release cần hoàn tác. Xác nhận digest cũ còn trên Harbor và schema hiện tại tương thích với ứng dụng cũ. Dùng `git revert <release-commit>`, kiểm tra cả hai overlay và review diff trước khi đồng bộ. Theo dõi Job, digest, rollout, probes và CRUD. Không tự downgrade. Nếu không tương thích, dừng và trình bản sửa tiến.
