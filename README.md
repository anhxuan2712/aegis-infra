# AegisInfra — Hạ tầng Web Đa tầng Chuẩn Bảo mật & Hệ thống Tự động hóa SecOps

> **Tên đề tài:** Xây dựng & Bảo vệ Hạ tầng Web Đa tầng Chuẩn Production kèm Hệ thống Tự động hóa SecOps bằng Python (**AegisInfra**)  
> **Mục tiêu:** Học thực chiến qua 1 dự án xuyên suốt 4 trụ cột: **Linux OS**, **Computer Networking**, **Network Security** và **Python Automation**.  
> **Thời lượng dự kiến:** 35 – 55 giờ (1 người + AI, làm để hiểu bản chất) · **Khả năng mở rộng:** Thiết kế tách biệt hạ tầng và ứng dụng — dễ dàng thay `app/` mẫu bằng dự án Web nâng cao của nhóm.

---

## 1. Kiến trúc Tổng thể (3 Vùng Mạng Cô lập)

Hệ thống chạy trên **3 máy ảo Linux (Ubuntu Server)** nhẹ (1 vCPU, 1GB RAM/VM — dùng Multipass, Lima, UTM hoặc VirtualBox), mô phỏng mô hình **Defense in Depth** (Phòng thủ chiều sâu):

```text
                       [ Internet / Máy Host của bạn ]
                            │                 │
                HTTPS (443) │                 │ WireGuard VPN (UDP 51820)
                            ▼                 ▼
┌────────────────────────────────────────────────────────────────────┐
│ VM 1: edge-gw (Vùng DMZ — 10.10.1.10)                              │
│  • Nginx Reverse Proxy & L7 Load Balancer (TLS 1.3, Rate Limit)    │
│  • Firewall (nftables) + NAT Gateway cho vùng Private              │
│  • WireGuard VPN Server (cửa duy nhất để Admin SSH vào trong)      │
└───────────────────────────┬────────────────────────────────────────┘
                            │ mTLS (HTTPS nội bộ, xác thực 2 chiều)
                            ▼
┌────────────────────────────────────────────────────────────────────┐
│ VM 2: app-node (Vùng Private App — 10.10.2.10, không có Public IP) │
│  • 2 instance Web API chạy qua systemd + cgroups                   │
│  • DNS nội bộ (CoreDNS / dnsmasq: api.internal, db.internal)       │
│  • Chỉ nhận traffic từ edge-gw; chặn outbound tùy tiện (Egress)    │
└───────────────────────────┬────────────────────────────────────────┘
                            │ TCP 5432 (chỉ cho phép IP của app-node)
                            ▼
┌────────────────────────────────────────────────────────────────────┐
│ VM 3: db-ops (Vùng Isolated Data & Ops — 10.10.3.10)               │
│  • PostgreSQL Database                                             │
│  • Công cụ Python CLI `secopsctl` (Monitor, Auto-Ban, Backup,      │
│    Security Audit) chạy tự động qua systemd timer                  │
└────────────────────────────────────────────────────────────────────┘
```

### Quy hoạch Mạng & Cổng (Network Matrix)

| Node | Vùng (Zone) | Subnet | IP Tĩnh | Cổng mở (Inbound) | Nguồn được phép |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `edge-gw` | DMZ / Public | `10.10.1.0/24` | `10.10.1.10` | `TCP 443`, `UDP 51820` | Internet / Host |
| `app-node` | Private App | `10.10.2.0/24` | `10.10.2.10` | `TCP 8443` (mTLS), `TCP 22` | `edge-gw` (mTLS), VPN subnet (SSH) |
| `db-ops` | Isolated Data | `10.10.3.0/24` | `10.10.3.10` | `TCP 5432`, `TCP 22` | `app-node` (DB), VPN subnet (SSH) |

---

## 2. Cấu trúc Thư mục Dự án

```text
.
├── README.md                 # Bản thiết kế đề tài, kiến trúc & checklist triển khai
├── .gitignore                # Chặn lộ khóa bí mật (.env, *.key, *.pem, *.pcap)
├── infra/                    # Cấu hình hạ tầng cho từng máy ảo Linux
│   ├── edge-gw/              # Nginx LB/Rate-Limit, cấu hình WireGuard, NAT/sysctl
│   ├── app-node/             # systemd unit, cgroups limits, CoreDNS/dnsmasq
│   └── db-ops/               # PostgreSQL config, auditd rules, OS hardening sysctl
├── security/                 # Bảo mật mạng & mã hóa
│   ├── pki/                  # Script tạo Root CA, Intermediate CA, mTLS certificates
│   └── firewall/             # Bộ luật nftables (Default Deny + Egress Filtering)
├── app/                      # Ứng dụng Web mẫu (sau này thay thẳng bằng Web của nhóm)
├── secopsctl/                # Bộ công cụ CLI Python tự động hóa vận hành & bảo mật
├── drills/                   # Kịch bản tự phá & tự cứu (Attack, OOM, Network Debug)
└── docs/                     # Ghi chú học tập, sơ đồ luồng gói tin, runbook xử lý sự cố
```

---

## 3. Lộ trình Triển khai & Checklist Học tập (4 Giai đoạn)

### Chuẩn bị môi trường (~2 – 4 giờ)
- [ ] Khởi tạo 3 VM Ubuntu Server (`edge-gw`, `app-node`, `db-ops`) với mạng nội bộ tách vùng.
- [ ] Kiểm tra kết nối cơ bản bằng `ip addr`, `ip route`, `ping`.

### Giai đoạn 1: Linux OS & System Hardening (~8 – 12 giờ)
*Trọng tâm: Tiến trình, phân quyền, cgroups, logging, auditing, khóa cứng hệ điều hành.*
- [ ] Tạo user dịch vụ không có quyền root (`appuser`, `opsuser`), phân quyền chuẩn (`chmod`/`chown`/`setfacl`), cấu hình `sudo` tối thiểu.
- [ ] Viết `systemd` service chạy 2 instance Web API trên `app-node` với giới hạn tài nguyên `cgroups` (`MemoryMax`, `CPUQuota`), `Restart=on-failure` và sandboxing (`NoNewPrivileges=true`, `ProtectSystem=strict`).
- [ ] Cấu hình `systemd-journald` lưu log bền vững và cài `auditd` theo dõi lệnh `sudo`, thay đổi trên `/etc/passwd` và `/etc/ssh/sshd_config`.
- [ ] Khóa SSH (tắt `PermitRootLogin`, chỉ dùng SSH key) và bền vững hóa tham số kernel trong `/etc/sysctl.d/99-hardening.conf`.

### Giai đoạn 2: Mạng Multi-Tier, Routing, DNS & Load Balancing (~8 – 12 giờ)
*Trọng tâm: Subnetting, Routing/NAT, DNS nội bộ, Reverse Proxy L7, chẩn đoán gói tin.*
- [ ] Cấu hình định tuyến tĩnh giữa 3 subnet và bật IP Forwarding + SNAT/MASQUERADE trên `edge-gw`.
- [ ] Dựng DNS nội bộ (`dnsmasq` hoặc CoreDNS) phân giải `api.internal`, `db.internal`; kiểm chứng bằng `dig`.
- [ ] Cấu hình Nginx trên `edge-gw` làm L7 Load Balancer cho 2 backend (Health Check, `X-Forwarded-For`, đồng bộ Keepalive Timeout).
- [ ] Thực hành đọc socket và bắt gói tin bằng `ss -tulpn`, `curl -w`, `tcpdump`.

### Giai đoạn 3: An ninh Mạng & Phòng thủ Chiều sâu (~10 – 15 giờ)
*Trọng tâm: PKI/TLS 1.3/mTLS, Firewall stateful, Egress Filtering, WireGuard VPN, Rate Limiting.*
- [ ] Tự dựng Root CA → Intermediate CA → cấp chứng chỉ bằng `openssl`; bật HTTPS (TLS 1.3) ở `edge-gw` và **mTLS** giữa `edge-gw` ↔ `app-node`.
- [ ] Áp dụng `nftables` theo nguyên tắc **Default Deny** cho cả 3 node; bật **Egress Filtering** chặn outbound tùy tiện trên `app-node` và `db-ops`.
- [ ] Dựng **WireGuard VPN** trên `edge-gw` và đóng hẳn SSH port 22 từ bên ngoài (chỉ cho SSH qua VPN).
- [ ] Cấu hình Rate Limiting trên Nginx (`limit_req_zone`) chống L7 HTTP Flood.

### Giai đoạn 4: Tự động hóa SecOps bằng Python — `secopsctl` (~6 – 10 giờ)
*Trọng tâm: Python CLI, `subprocess`, structured JSON logging, Prometheus metrics, `systemd timer`.*
- [ ] `secopsctl probe`: Kiểm tra định kỳ HTTP health, TCP port, DNS và hạn chứng chỉ TLS; xuất `/metrics` bằng `prometheus_client`.
- [ ] `secopsctl guard`: Đọc log Nginx & `/var/log/auth.log`, phát hiện brute-force SSH / quét 404 / flood → tự thêm rule `nftables` chặn IP và gửi cảnh báo Webhook.
- [ ] `secopsctl backup`: Tự động `pg_dump` + nén `/etc/nginx`, tạo mã băm `sha256sum`, mã hóa và xoay vòng bản backup cũ.
- [ ] `secopsctl audit`: Tự kiểm tra cấu hình bảo mật (SSH, open ports từ `ss`, quyền file secret `0600`, hạn cert) và xuất báo cáo Markdown.

---

## 4. Bài Kiểm tra "Tốt nghiệp" (Chaos & Attack Drills — ~2 – 3 giờ)

- [ ] **Drill 1 (Tấn công giả lập):** Dùng `nmap` quét `edge-gw` và `ab`/`wrk` bắn flood HTTP 404 → xác nhận `secopsctl guard` tự phát hiện, chặn IP trên `nftables` và gửi cảnh báo.
- [ ] **Drill 2 (Sự cố OS):** Gây rò rỉ RAM trên 1 instance của `app-node` → xác nhận `cgroups` OOM-kill đúng tiến trình đó, `systemd` tự khởi động lại và Nginx vẫn phục vụ không gián đoạn qua instance còn lại.
- [ ] **Drill 3 (Sự cố Mạng):** Giả lập lỗi sai Keepalive Timeout hoặc chặn nhầm port trên `nftables` → tự khoanh vùng nguyên nhân gốc bằng `curl -w`, `ss`, `tcpdump` và `journalctl`.

---

## 5. Hướng dẫn Thay thế bằng Web Nâng cao của Nhóm

Khi hoàn thành học phần Lập trình Web Nâng cao, bạn có thể cắm trực tiếp dự án thật vào hạ tầng này:
1. **Code ứng dụng:** Thay nội dung thư mục `app/` và cập nhật lệnh khởi chạy trong `infra/app-node/` (`systemd` unit).
2. **Frontend + Backend tách riêng:** Cho Nginx trên `edge-gw` phục vụ file build tĩnh của Frontend và proxy `/api/*` vào `app-node`.
3. **Database & Secret:** Nếu đổi sang MySQL/MongoDB/Redis, cập nhật dịch vụ trên `db-ops`, port trong `security/firewall/` và lệnh dump trong `secopsctl/`; nạp biến môi trường qua file `.env` quyền `0600`.
4. **Stateless & Tài nguyên:** Lưu session/file upload vào DB/Redis/storage chung để chạy song song 2 instance an toàn; tăng `MemoryMax` trong `systemd` nếu ứng dụng cần thêm RAM.

---

## 6. Hướng phát triển Mở rộng (CI/CD, SOC & NOC)

Sau khi hoàn thiện phần lõi **AegisInfra** trên 3 VM Linux, hệ thống có thể nâng cấp trực tiếp lên mô hình **DevSecOps / SRE** hoàn chỉnh theo 3 nhánh:

1. **NOC — Giám sát hạ tầng & Cảnh báo (`Prometheus` + `Grafana` + `Alertmanager`)**
   - Kết nối trực tiếp với endpoint `/metrics` đã có sẵn của `secopsctl probe`.
   - Cài thêm `node_exporter` trên cả 3 VM (`edge-gw`, `app-node`, `db-ops`) để thu thập CPU, RAM, Disk I/O, Network và hiển thị dashboard tập trung trên Grafana.
2. **SOC — Giám sát an ninh tập trung (`Wazuh SIEM All-in-One`)**
   - Triển khai 1 node Wazuh All-in-One riêng *(khuyến nghị tối thiểu 4GB RAM)* và cài **Wazuh Agent** lên 3 VM.
   - Gom log `auditd`, `/var/log/auth.log`, Nginx, bật giám sát toàn vẹn file (FIM) và Active Response chặn IP tự động (nâng cấp từ Mini-SIEM `secopsctl guard`).
3. **CI/CD — Tự động hóa Build & Triển khai (`GitLab CI` + `ArgoCD`)**
   - *Bước trung gian (trên VM):* Đóng gói `app/` bằng **Docker**, dùng **GitLab CI** để tự động lint, test, quét lỗ hổng image (Trivy) và deploy lên `app-node` qua SSH/Ansible.
   - *Bước nâng cao (GitOps trên Kubernetes):* Chuyển tầng ứng dụng sang cụm Kubernetes nhẹ (**K3s**), kết hợp **GitLab CI** (CI: build/scan/push image) và **ArgoCD** (CD: tự động đồng bộ manifest YAML từ Git vào cụm K8s).

