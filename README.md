# AegisInfra

**Hạ tầng Web Đa tầng Chuẩn Bảo mật tích hợp NOC, SOC, Cảnh báo Telegram & Tự động hóa SecOps**

> **AegisInfra** là dự án xây dựng mô hình hạ tầng Mini-Production trên 4 máy ảo Linux độc lập, áp dụng kiến trúc phân vùng mạng (**Multi-Tier Network Segmentation**) và phòng thủ chiều sâu (**Defense in Depth**). Dự án kết hợp chặt chẽ 4 trụ cột nền tảng của DevSecOps/SRE: **Hệ điều hành Linux**, **Mạng máy tính**, **An ninh mạng (SOC/NOC)** và **Tự động hóa bằng Python**.

---

## 1. Mục tiêu & Điểm nổi bật

- **Phân vùng mạng chặt chẽ (Zero Trust & Defense in Depth):** Tách biệt hoàn toàn vùng công khai (`DMZ`), vùng ứng dụng (`Private App`), vùng dữ liệu (`Isolated Data`) và vùng giám sát (`SOC/NOC`) với chính sách tường lửa **Default Deny** và **Egress Filtering**.
- **Mã hóa đầu cuối & Quản trị an toàn:** Toàn bộ kết nối ngoài đi qua tường lửa `nftables` rồi vào `Nginx` bằng **HTTPS (TLS 1.3)**; kết nối nội bộ giữa Reverse Proxy và Backend xác thực hai chiều bằng **mTLS (`:8443`)**. Đóng hoàn toàn SSH và dashboard quản trị từ bên ngoài, chỉ cho phép truy cập qua hầm **WireGuard VPN (`UDP :51820`)**.
- **Giám sát tập trung NOC & SOC kèm cảnh báo Telegram:** Kết hợp **Prometheus + Grafana + Alertmanager** (NOC) và **Wazuh SIEM All-in-One** (SOC) với luồng bắn cảnh báo sự cố và tấn công thời gian thực về **Telegram Bot**.
- **Tự động hóa SecOps bằng Python (`secopsctl`):** Công cụ CLI nội bộ đảm nhiệm kiểm tra sức khỏe/chứng chỉ TLS (`probe :9105`), giám sát log & chặn IP tấn công (`guard`), sao lưu mã hóa kiểm chứng toàn vẹn `sha256sum` (`backup`) và kiểm tra tuân thủ bảo mật (`audit`).
- **Tách biệt Hạ tầng và Ứng dụng:** Hỗ trợ thay thế trực tiếp ứng dụng mẫu trong `app/` bằng bất kỳ dự án Web/API thực tế nào mà không cần thiết kế lại hạ tầng.

---

## 2. Kiến trúc Hệ thống

![AegisInfra Architecture Diagram](docs/aegis-infra-architecture.png)

### Quy hoạch 4 Node, Phân vùng Mạng & Cổng Dịch vụ

| Node | Vùng (Zone) | Subnet | IP Tĩnh | Cổng chính | Vai trò chính |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `edge-gw` | DMZ / Public | `10.10.1.0/24` | `10.10.1.10` | `TCP :443`, `UDP :51820`, `TCP :9100` | `nftables` Firewall (L3/L4, NAT), `Nginx` Reverse Proxy & L7 LB, `WireGuard` VPN |
| `app-node` | Private App | `10.10.2.0/24` | `10.10.2.10` | `TCP :8443` (mTLS), `TCP :9100`, `TCP :22` | Chạy song song 2 instance Web API (`systemd` + `cgroups`), DNS nội bộ, Egress Filtering |
| `db-ops` | Isolated Data | `10.10.3.0/24` | `10.10.3.10` | `TCP :5432`, `TCP :9100/:9105`, `TCP :22` | Cơ sở dữ liệu `PostgreSQL`, công cụ Python `secopsctl`, Linux Hardening & `auditd` |
| `soc-noc` | SOC & NOC | `10.10.4.0/24` | `10.10.4.10` | `TCP :1514/:1515`, `:9090/:9093`, `:3000/:443` | `Prometheus`, `Grafana`, `Alertmanager` (NOC) & `Wazuh SIEM All-in-One` (SOC) |

---

## 3. Công nghệ & Thành phần Cốt lõi

| Trụ cột | Thành phần & Công cụ | Vai trò trong AegisInfra |
| :--- | :--- | :--- |
| **Linux OS** | Ubuntu Server, `systemd`, `cgroups`, `journald`, `auditd`, `sysctl`, ACL | Quản lý dịch vụ tự phục hồi, giới hạn CPU/RAM, phân quyền tối thiểu, ghi vết nhân Linux và khóa cứng hệ điều hành. |
| **Networking** | `Nginx`, `CoreDNS` / `dnsmasq`, `ip`, `ss`, `dig`, `curl`, `tcpdump` | Định tuyến đa subnet, SNAT/MASQUERADE, DNS nội bộ (`*.internal`), cân bằng tải L7, căn chỉnh Keepalive và chẩn đoán gói tin. |
| **Security** | `nftables`, `OpenSSL` (PKI/TLS 1.3/mTLS), `WireGuard`, `OpenSSH`, `nmap` | Tường lửa Default Deny & Egress Filtering, mã hóa đầu cuối, truy cập quản trị qua VPN, chống L7 Flood (Rate Limiting). |
| **Python SecOps** | Python 3, `secopsctl`, `FastAPI` / `Flask`, `prometheus_client`, `PostgreSQL` | Web API mẫu và bộ công cụ CLI tự động: `probe` (xuất `/metrics :9105`), `guard`, `backup` (`pg_dump` + mã hóa + `sha256sum`) và `audit`. |
| **NOC & SOC** | `Prometheus`, `Grafana`, `Alertmanager`, `node_exporter`, `Wazuh SIEM` (`Manager`, `Indexer/Dashboard`, `Agent`, `Integratord`) | NOC chủ động scrape metrics (`:9100/:9105`) và trực quan hóa hiệu năng; SOC thu thập log tập trung (`:1514`), giám sát toàn vẹn file (FIM) và Active Response. |
| **Alerting** | **Telegram Bot API** (`Webhook HTTPS :443`) | Nhận cảnh báo tức thời từ 3 nguồn (`Alertmanager`, `Wazuh Integratord`, `secopsctl`) khi có tấn công, quá tải, dịch vụ sập hoặc chứng chỉ sắp hết hạn. |

---

## 4. Cấu trúc Thư mục

```text
aegis-infra/
├── README.md                             # Tài liệu tổng quan và kiến trúc đề tài
├── .gitignore                            # Loại trừ khóa bí mật, chứng chỉ, log và file backup
├── infra/                                # Cấu hình hạ tầng theo từng node
│   ├── edge-gw/                          # nftables NAT/Firewall, Nginx LB/Rate-Limit, WireGuard VPN
│   ├── app-node/                         # systemd units, cgroups limits, CoreDNS/dnsmasq
│   ├── db-ops/                           # PostgreSQL, auditd rules, OS hardening
│   └── soc-noc/                          # Prometheus, Grafana, Alertmanager & Wazuh SIEM All-in-One
├── security/                             # Cấu hình bảo mật mạng & mật mã
│   ├── pki/                              # Hệ thống chứng chỉ nội bộ (Root CA, Intermediate CA, mTLS)
│   └── firewall/                         # Bộ luật nftables (Inbound Default Deny & Egress Filtering)
├── app/                                  # Ứng dụng Web/API mẫu (dễ thay bằng dự án Web hoàn chỉnh)
├── secopsctl/                            # Mã nguồn công cụ CLI Python tự động hóa SecOps
├── drills/                               # Kịch bản diễn tập sự cố và kiểm thử bảo mật
└── docs/                                 # Sơ đồ kiến trúc, ghi chú kỹ thuật và runbook vận hành
    ├── aegis-infra-architecture.png      # Sơ đồ kiến trúc hệ thống (PNG độ phân giải cao)
    └── aegis-infra-architecture.svg      # File vector gốc của sơ đồ kiến trúc
```

---

## 5. Kịch bản Kiểm chứng Hệ thống

Hiệu quả vận hành và khả năng phòng thủ của **AegisInfra** được đánh giá qua 3 kịch bản diễn tập thực tế:

1. **Diễn tập Tấn công (Port Scan & HTTP Flood):** Mô phỏng quét cổng (`nmap`) và flood HTTP (`ab`/`wrk`) vào `edge-gw` để kiểm chứng `nftables` chặn cổng trái phép, `Nginx` giới hạn tốc độ, **Wazuh Active Response** / `secopsctl guard` chặn IP tự động, hiển thị trên **Wazuh Dashboard** & **Grafana**, đồng thời bắn cảnh báo về **Telegram**.
2. **Diễn tập Sự cố Hệ điều hành (Memory Leak / OOM):** Mô phỏng rò rỉ bộ nhớ trên 1 instance ứng dụng để kiểm chứng `cgroups` cô lập sự cố, `systemd` tự khởi động lại, `Nginx` chuyển tải không gián đoạn và **Alertmanager** gửi cảnh báo về **Telegram**.
3. **Diễn tập Sự cố Mạng (Misconfiguration):** Mô phỏng lỗi cấu hình Keepalive Timeout và luật tường lửa để kiểm chứng quy trình truy vết nguyên nhân gốc bằng `curl -w`, `ss`, `tcpdump` và `journalctl`.

---

## 6. Định hướng Phát triển (Roadmap)

Sau khi hoàn thiện toàn bộ nền tảng hạ tầng, NOC và SOC, định hướng phát triển tiếp theo tập trung vào tự động hóa quy trình phát hành ứng dụng (**CI/CD**):

- **CI/CD trên hạ tầng VM với Docker & GitLab CI:** Đóng gói ứng dụng thành Docker image, thiết lập pipeline **GitLab CI** tự động kiểm thử, quét lỗ hổng bảo mật image (**Trivy**), đẩy lên Container Registry và triển khai tự động lên `app-node`.
- **GitOps trên Kubernetes với ArgoCD:** Nâng cấp tầng ứng dụng sang cụm Kubernetes nhẹ (**K3s**), kết hợp **GitLab CI** (CI) và **ArgoCD** (CD) để đồng bộ trạng thái triển khai từ Git theo mô hình GitOps và hỗ trợ rollback nhanh.
