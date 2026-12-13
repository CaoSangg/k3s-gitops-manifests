# Sealed Secrets · prod · P3-3

P3-1 không có ciphertext. Chỉ thao tác sau khi TV1 bàn giao public sealing certificate, xác minh fingerprint qua kênh độc lập, sao lưu đủ các thế hệ khóa controller và thử khôi phục. Dùng kubeseal v0.41.2. Cert mã hóa của controller khác với CA Harbor, Ingress và RDS.

| Tên trong song-management | Type | Khóa cần có |
|---|---|---|
| song-db-migrator | Opaque | DATABASE_URL của role migrator |
| song-db-app | Opaque | DATABASE_URL của role ứng dụng |
| harbor-pull | kubernetes.io/dockerconfigjson | .dockerconfigjson, chỉ cấp quyền pull |
| song-api-tls | kubernetes.io/tls | tls.crt và tls.key |

Chuẩn bị đầu vào Secret tối thiểu ngoài Git trong thư mục bảo vệ. Metadata phải đúng tên và namespace `song-management`, không có annotation bỏ giới hạn namespace hay toàn cluster. Không in giá trị, không dùng shell tracing. Kiểm soát cả metadata và annotations vì chúng có thể ở dạng rõ. Không sao chép last-applied, ownerReferences hoặc managedFields.

Ví dụ chạy từ thư mục này trong môi trường riêng. Đặt SEAL_CERT, INPUT_DIR và REVIEW_DIR là đường dẫn tuyệt đối ngoài repo. Chỉ đưa ciphertext đã review vào Git sau khi xác nhận đầu ra hợp lệ.

```bash
set -euo pipefail
umask 077
for name in song-db-migrator song-db-app harbor-pull song-api-tls; do
  kubeseal --scope strict --cert "$SEAL_CERT" --format yaml \
    < "$INPUT_DIR/$name.yaml" > "$REVIEW_DIR/$name.yaml"
done
```

1. Kiểm kind SealedSecret, API bitnami.com/v1alpha1, metadata và type. Chỉ chấp nhận giá trị mã hóa trong spec.encryptedData. Không dùng plaintext, Secret base64 hoặc khóa riêng trực tiếp trong Git. Gắn annotation `argocd.argoproj.io/sync-wave: "0"` tại metadata của từng SealedSecret.
2. Chốt ownership trước khi thay Secret cùng tên. Kiểm tra backup phục hồi và chuyển quyền có chủ đích, tránh pruner xóa Secret đang dùng. Đưa bốn file đã duyệt vào thư mục này và thêm từng đường dẫn vào resources của overlay prod. Không thêm README hay toàn bộ thư mục.
3. Validate offline với schema CRD và kiểm diff đã che dữ liệu. Khi được phép, thử đúng scope và sai scope trên môi trường cô lập. Không đổi tên hoặc namespace của bản mã strict. Phải seal lại nếu đổi.
4. Trước Wave 1, kiểm Synced=True đúng generation, bốn Secret có đủ khóa và type. Kiểm quyền pull và TLS mà không log DSN, token hay private key. Nếu lỗi, giữ rollout dừng.
5. TV1 backup toàn bộ thế hệ key khi rotate, mã hóa cấp ứng dụng trước lưu trữ ngoài Git. Giữ khóa giải mã ở nơi độc lập. Khi phục hồi, nạp đủ key và nhãn gốc trước khi controller khởi động, thử giải mã bản cũ lẫn mới ở đúng scope.
