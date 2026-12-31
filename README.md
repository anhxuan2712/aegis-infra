# AegisInfra

**Hạ tầng Web Đa tầng Chuẩn Bảo mật tích hợp NOC, SOC, Cảnh báo Telegram & Tự động hóa SecOps**

> **AegisInfra** là dự án xây dựng mô hình hạ tầng Mini-Production chạy trên 4 máy ảo Linux độc lập, áp dụng kiến trúc phân vùng mạng (Multi-Tier Network Segmentation) và phòng thủ chiều sâu (Defense in Depth). Dự án kết hợp chặt chẽ 4 trụ cột nền tảng của DevSecOps/SRE: **Hệ điều hành Linux**, **Mạng máy tính**, **An ninh mạng (SOC/NOC)** và **Tự động hóa bằng Python**.

---

## 1. Mục tiêu & Điểm nổi bật

- **Phân vùng mạng chặt chẽ (Zero Trust & Defense in Depth):** Tách biệt hoàn toàn vùng công khai (`DMZ`), vùng ứng dụng (`Private App`), vùng dữ liệu (`Isolated Data`) và vùng giám sát (`SOC/NOC`) với chính sách tường lửa **Default Deny** và **Egress Filtering**.
- **Mã hóa đầu cuối & Quản trị an toàn:** Toàn bộ kết nối ngoài dùng **HTTPS (TLS 1.3)**, kết nối nội bộ giữa Reverse Proxy và Backend xác thực hai chiều bằng **mTLS**; đóng hoàn toàn SSH và dashboard quản trị từ bên ngoài, chỉ cho phép truy cập qua hầm **WireGuard VPN**.
- **Giám sát tập trung NOC & SOC kèm cảnh báo Telegram:** Kết hợp **Prometheus + Grafana + Alertmanager** (NOC) và **Wazuh SIEM All-in-One** (SOC) cùng hệ thống bắn cảnh báo sự cố và tấn công thời gian thực về **Telegram Bot**.
- **Tự động hóa SecOps bằng Python (`secopsctl`):** Công cụ CLI nội bộ phục vụ kiểm tra sức khỏe dịch vụ, phát hiện và tự chặn IP tấn công qua `nftables`, sao lưu mã hóa có kiểm chứng toàn vẹn và kiểm tra tuân thủ bảo mật định kỳ.
- **Tách biệt Hạ tầng và Ứng dụng:** Hỗ trợ thay thế trực tiếp ứng dụng mẫu trong `app/` bằng bất kỳ dự án Web/API thực tế nào mà không cần thiết kế lại hạ tầng.

---

## 2. Kiến trúc Hệ thống

```text
                       [ Internet / Người dùng ]
                            │                 │
                HTTPS (443) │                 │ WireGuard VPN (UDP 51820)
                            ▼                 ▼
┌────────────────────────────────────────────────────────────────────┐
│ VM 1: edge-gw (Vùng DMZ — 10.10.1.10)                              │
│  • Nginx Reverse Proxy & L7 Load Balancer (TLS 1.3, Rate Limit)    │
│  • Firewall (nftables) + NAT Gateway cho các vùng Private          │
│  • WireGuard VPN Server (cổng duy nhất cho Admin SSH & Dashboard)  │
│  • Agents: node_exporter + wazuh-agent                             │
└───────────────────────────┬────────────────────────────────────────┘
                            │ mTLS (HTTPS nội bộ, xác thực 2 chiều)
                            ▼
┌────────────────────────────────────────────────────────────────────┐
│ VM 2: app-node (Vùng Private App — 10.10.2.10, không có Public IP) │
│  • 2 instance Web API chạy qua systemd + cgroups                   │
│  • DNS nội bộ (CoreDNS / dnsmasq: api.internal, db.internal)       │
│  • Egress Filtering + Agents: node_exporter + wazuh-agent          │
└───────────────────────────┬────────────────────────────────────────┘
                            │ TCP 5432 (chỉ cho phép IP của app-node)
                            ▼
┌────────────────────────────────────────────────────────────────────┐
│ VM 3: db-ops (Vùng Isolated Data & Ops — 10.10.3.10)               │
│  • PostgreSQL Database                                             │
│  • Python CLI `secopsctl` (Probe, Guard, Backup, Security Audit)   │
│  • Agents: node_exporter + wazuh-agent                             │
└───────────────────────────┬────────────────────────────────────────┘
                            │ Metrics (9100/9105) & Logs (1514/1515)
                            ▼
┌────────────────────────────────────────────────────────────────────┐
│ VM 4: soc-noc (Vùng SOC & NOC — 10.10.4.10, chỉ truy cập qua VPN)  │
│  • NOC: Prometheus + Grafana + Alertmanager                        │
│  • SOC: Wazuh SIEM All-in-One (Log tập trung, FIM, Active Response)│
└───────────────────────────┬────────────────────────────────────────┘
                            │ Cảnh báo thời gian thực (Webhook / Bot API)
                            ▼
                    [ Telegram Alert Bot ]
```

### Quy hoạch 4 Node & Phân vùng Mạng

| Node | Vùng (Zone) | Subnet | IP Tĩnh | Vai trò chính |
| :--- | :--- | :--- | :--- | :--- |
| `edge-gw` | DMZ / Public | `10.10.1.0/24` | `10.10.1.10` | Reverse Proxy, L7 Load Balancer, NAT Gateway, Firewall, WireGuard VPN |
| `app-node` | Private App | `10.10.2.0/24` | `10.10.2.10` | Chạy song song 2 instance Web API (`systemd` + `cgroups`), DNS nội bộ |
| `db-ops` | Isolated Data | `10.10.3.0/24` | `10.10.3.10` | Cơ sở dữ liệu PostgreSQL, chạy bộ công cụ Python `secopsctl` |
| `soc-noc` | SOC & NOC | `10.10.4.0/24` | `10.10.4.10` | Prometheus, Grafana, Alertmanager (NOC) & Wazuh SIEM All-in-One (SOC) |

---

## 3. Công nghệ & Thành phần Cốt lõi

| Trụ cột | Thành phần & Công cụ | Vai trò trong AegisInfra |
| :--- | :--- | :--- |
| **Linux OS** | Ubuntu Server, `systemd`, `cgroups`, `journald`, `auditd`, `sysctl`, ACL | Quản lý dịch vụ tự phục hồi, giới hạn CPU/RAM, phân quyền tối thiểu, ghi vết nhân Linux và khóa cứng hệ điều hành. |
| **Networking** | `Nginx`, `dnsmasq` / `CoreDNS`, `ip`, `ss`, `dig`, `curl`, `tcpdump` | Định tuyến đa subnet, SNAT/MASQUERADE, DNS nội bộ, cân bằng tải L7, căn chỉnh Keepalive và chẩn đoán gói tin. |
| **Security** | `OpenSSL` (PKI/TLS 1.3/mTLS), `nftables`, `WireGuard`, `OpenSSH`, `nmap` | Mã hóa đầu cuối, tường lửa Default Deny & Egress Filtering, truy cập quản trị qua VPN, chống L7 Flood (Rate Limiting). |
| **Python SecOps** | Python 3, `secopsctl`, `prometheus_client`, `PostgreSQL` (`pg_dump`) | Tự động kiểm tra health/chứng chỉ TLS (`probe`), chặn IP tấn công (`guard`), sao lưu mã hóa kiểm tra `sha256sum` (`backup`) và rà soát bảo mật (`audit`). |
| **NOC & SOC** | `Prometheus`, `Grafana`, `Alertmanager`, `node_exporter`, `Wazuh SIEM All-in-One` | Theo dõi hiệu năng toàn hạ tầng (NOC), gom log bảo mật, giám sát toàn vẹn file (FIM) và phản ứng tự động (SOC). |
| **Alerting** | **Telegram Bot API** | Nhận cảnh báo tức thời về điện thoại/nhóm vận hành khi có tấn công, quá tải tài nguyên, dịch vụ sập hoặc chứng chỉ sắp hết hạn. |

---

## 4. Cấu trúc Thư mục

```text
aegis-infra/
├── README.md                 # Tài liệu tổng quan và kiến trúc đề tài
├── .gitignore                # Loại trừ khóa bí mật, chứng chỉ, log và file backup
├── infra/                    # Cấu hình hạ tầng theo từng node
│   ├── edge-gw/              # Nginx LB/Rate-Limit, WireGuard VPN, NAT & sysctl
│   ├── app-node/             # systemd units, cgroups limits, DNS nội bộ
│   ├── db-ops/               # PostgreSQL, auditd rules, OS hardening
│   └── soc-noc/              # Prometheus, Grafana, Alertmanager (Telegram) & Wazuh SIEM
├── security/                 # Cấu hình bảo mật mạng & mật mã
│   ├── pki/                  # Hệ thống chứng chỉ nội bộ (Root CA, Intermediate CA, mTLS)
│   └── firewall/             # Bộ luật nftables (Inbound Default Deny & Egress Filtering)
├── app/                      # Ứng dụng Web/API mẫu (có thể thay bằng dự án Web hoàn chỉnh)
├── secopsctl/                # Mã nguồn công cụ CLI Python tự động hóa SecOps
├── drills/                   # Kịch bản diễn tập sự cố và kiểm thử bảo mật
└── docs/                     # Sơ đồ chi tiết, ghi chú kỹ thuật và runbook vận hành
```

---

## 5. Kịch bản Kiểm chứng Hệ thống

Hiệu quả vận hành và khả năng phòng thủ của **AegisInfra** được đánh giá qua 3 kịch bản diễn tập thực tế:

1. **Diễn tập Tấn công (Port Scan & HTTP Flood):** Mô phỏng quét cổng (`nmap`) và flood HTTP (`ab`/`wrk`) vào `edge-gw` để kiểm chứng khả năng giới hạn tốc độ, tự động chặn IP qua `nftables`, ghi nhận sự kiện trên **Wazuh SIEM**, hiển thị tải trên **Grafana** và bắn cảnh báo về **Telegram**.
2. **Diễn tập Sự cố Hệ điều hành (Memory Leak / OOM):** Mô phỏng rò rỉ bộ nhớ trên 1 instance ứng dụng để kiểm chứng `cgroups` cô lập sự cố, `systemd` tự khởi động lại, `Nginx` chuyển tải không gián đoạn và **Alertmanager** gửi cảnh báo về **Telegram**.
3. **Diễn tập Sự cố Mạng (Misconfiguration):** Mô phỏng lỗi cấu hình Keepalive Timeout và luật tường lửa để kiểm chứng quy trình truy vết nguyên nhân gốc bằng `curl -w`, `ss`, `tcpdump` và `journalctl`.

---

## 6. Định hướng Phát triển (Roadmap)

Sau khi hoàn thiện toàn bộ nền tảng hạ tầng, NOC và SOC, định hướng phát triển tiếp theo tập trung vào tự động hóa quy trình phát hành ứng dụng (**CI/CD**):

- **CI/CD trên hạ tầng VM với Docker & GitLab CI:** Đóng gói ứng dụng thành Docker image, thiết lập pipeline **GitLab CI** tự động kiểm thử, quét lỗ hổng bảo mật image (**Trivy**), đẩy lên Container Registry và triển khai tự động lên `app-node`.
- **GitOps trên Kubernetes với ArgoCD:** Nâng cấp tầng ứng dụng sang cụm Kubernetes nhẹ (**K3s**), kết hợp **GitLab CI** (CI) và **ArgoCD** (CD) để đồng bộ trạng thái triển khai từ Git theo mô hình GitOps và hỗ trợ rollback nhanh.
