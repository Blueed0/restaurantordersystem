# 00 — IP Planı (Grup 2)

Topoloji **değiştirilmez**. Sadece adresleme, VLAN, DHCP ve temel cihaz ayarları
hocanın şartlarına çekilir.

## Hocanın 4 şartı nasıl okunur?

Tabloda her satır `192.168.2.0` yazar ama maskeler farklıdır. Hepsini aynı anda
`.0`dan başlatmak mümkün değildir. Bu yüzden:

| Şart | Maske | Bu planda karşılığı |
| --- | --- | --- |
| 1. Topoloji & Wi-Fi | `/24` | Tüm hastane bloğu: **192.168.2.0/24** |
| 2. IP addressing & DHCP | `/25` | Klinik + idare grubu: **192.168.2.0/25** (VLAN 10–40) |
| 3. Hostname & basic config | `/26` | Eczane + CCTV grubu: **192.168.2.128/26** (VLAN 50–60) |
| 4. Connectivity test | `/27` | Sunucu + Wi-Fi grubu: **192.168.2.192/26** içindeki `/27` dilimler (VLAN 70–80) |

## VLSM özeti: `/24` → `/25` → `/26` → `/27`

```
192.168.2.0/24
├── 192.168.2.0/25          ← şart 2 (DHCP'nin ana klinik/idare alanı)
│   ├── 192.168.2.0/27      VLAN 10 DOKTER
│   ├── 192.168.2.32/27     VLAN 20 PERAWAT
│   ├── 192.168.2.64/27     VLAN 30 ADMIN
│   └── 192.168.2.96/27     VLAN 40 LAB
├── 192.168.2.128/26        ← şart 3 (hostname/basic ile birlikte gösterilecek blok)
│   ├── 192.168.2.128/27    VLAN 50 APOTEK
│   └── 192.168.2.160/27    VLAN 60 CCTV
└── 192.168.2.192/26        ← şart 4 (bağlantı testi / sunucu-WiFi)
    ├── 192.168.2.192/27    VLAN 70 SERVER
    └── 192.168.2.224/27    VLAN 80 WIFI
```

Her `/27` = 32 adres, 30 kullanılabilir (ağ + broadcast hariç).

## VLAN ve gateway tablosu

| VLAN | İsim | Ağ | Maske | Gateway | DHCP? |
| --- | --- | --- | --- | --- | --- |
| 10 | DOKTER | 192.168.2.0/27 | 255.255.255.224 | 192.168.2.1 | Evet |
| 20 | PERAWAT | 192.168.2.32/27 | 255.255.255.224 | 192.168.2.33 | Evet |
| 30 | ADMIN | 192.168.2.64/27 | 255.255.255.224 | 192.168.2.65 | Evet |
| 40 | LAB | 192.168.2.96/27 | 255.255.255.224 | 192.168.2.97 | Evet |
| 50 | APOTEK | 192.168.2.128/27 | 255.255.255.224 | 192.168.2.129 | Evet |
| 60 | CCTV | 192.168.2.160/27 | 255.255.255.224 | 192.168.2.161 | Evet |
| 70 | SERVER | 192.168.2.192/27 | 255.255.255.224 | 192.168.2.193 | Hayır (statik) |
| 80 | WIFI | 192.168.2.224/27 | 255.255.255.224 | 192.168.2.225 | Evet |

DNS sunucusu (tüm DHCP havuzlarında): **192.168.2.194** (`SRV-DATA`).

DHCP excluded: her havuzda gateway dahil **ilk 9 adres**.
Örnek VLAN 10: `192.168.2.1` … `192.168.2.9` dışarıda → istemciler `.10`dan başlar.

## Uç cihaz IP’leri

### VLAN 10 — DOKTER (DHCP)

| Cihaz | IP | Not |
| --- | --- | --- |
| RouterRS Gi0/0.10 | 192.168.2.1 | Gateway |
| PC-DKR1 | DHCP | SW-Dokter Fa0/2 |
| PC-DKR2 | DHCP | SW-Dokter Fa0/3 |

### VLAN 20 — PERAWAT (DHCP)

| Cihaz | IP | Not |
| --- | --- | --- |
| RouterRS Gi0/0.20 | 192.168.2.33 | Gateway |
| PC-PWT1 | DHCP | SW-PWR Fa0/2 |
| PC-PWT2 | DHCP | SW-PWR Fa0/3 |

### VLAN 30 — ADMIN (DHCP)

| Cihaz | IP | Not |
| --- | --- | --- |
| RouterRS Gi0/0.30 | 192.168.2.65 | Gateway |
| PC-ADM1 | DHCP | SW-ADM Fa0/2 |
| PC-ADM2 | DHCP | SW-ADM Fa0/3 |

### VLAN 40 — LAB (DHCP)

| Cihaz | IP | Not |
| --- | --- | --- |
| RouterRS Gi0/0.40 | 192.168.2.97 | Gateway |
| PC-LAB1 | DHCP | SW-LAB Fa0/2 |
| PC-LAB2 | DHCP | SW-LAB Fa0/3 |

### VLAN 50 — APOTEK (DHCP)

| Cihaz | IP | Not |
| --- | --- | --- |
| RouterRS Gi0/0.50 | 192.168.2.129 | Gateway |
| PC-APT1 | DHCP | SW-APT Fa0/3 |
| PC-APT2 | DHCP | SW-APT Fa0/2 |

### VLAN 60 — CCTV (DHCP)

| Cihaz | IP | Not |
| --- | --- | --- |
| RouterRS Gi0/0.60 | 192.168.2.161 | Gateway |
| CAM-1 | DHCP | SW-CCTV Fa0/2 |
| CAM-2 | DHCP | SW-CCTV Fa0/3 |

### VLAN 70 — SERVER (statik)

| Cihaz | IP | Maske | Gateway |
| --- | --- | --- | --- |
| RouterRS Gi0/0.70 | 192.168.2.193 | 255.255.255.224 | — |
| SRV-DATA | **192.168.2.194** | 255.255.255.224 | 192.168.2.193 |
| SRV-WEB | **192.168.2.195** | 255.255.255.224 | 192.168.2.193 |
| BACKUP | **192.168.2.196** | 255.255.255.224 | 192.168.2.193 |

### VLAN 80 — WIFI (DHCP)

| Cihaz | IP | Not |
| --- | --- | --- |
| RouterRS Gi0/0.80 | 192.168.2.225 | Gateway |
| Access Point0 | IP gerekmez (L2) | Sw-Core Fa0/7, access VLAN 80 |
| HP-Pasien1 | DHCP | Wi-Fi `HASTANE-WIFI` |
| HP-Pasien2 | DHCP | Wi-Fi `HASTANE-WIFI` |

## Switch yönetim IP’leri (VLAN 70)

Hepsi maske `255.255.255.224`, default-gateway `192.168.2.193`.

| Switch | Yönetim IP |
| --- | --- |
| Sw-Core | 192.168.2.200 |
| SW-Dokter | 192.168.2.201 |
| SW-PWR | 192.168.2.202 |
| SW-ADM | 192.168.2.203 |
| SW-LAB | 192.168.2.204 |
| SW-APT | 192.168.2.205 |
| SW-CCTV | 192.168.2.206 |
| SW-SRV | 192.168.2.207 |

## Kablo / port haritası (mevcut topoloji, değiştirme)

| Bağlantı | Port A | Port B |
| --- | --- | --- |
| RouterRS ↔ Sw-Core | Gi0/0 | Gi0/1 |
| Sw-Core ↔ SW-PWR | Fa0/1 | Fa0/1 |
| Sw-Core ↔ SW-ADM | Fa0/2 | Fa0/1 |
| Sw-Core ↔ SW-LAB | Fa0/3 | Fa0/1 |
| Sw-Core ↔ SW-Dokter | Fa0/4 | Fa0/1 |
| Sw-Core ↔ SW-CCTV | Fa0/5 | Fa0/1 |
| Sw-Core ↔ SW-APT | Fa0/6 | Fa0/1 |
| Sw-Core ↔ Access Point0 | Fa0/7 | Port 0 |
| Sw-Core ↔ SW-SRV | Fa0/8 | Fa0/1 |

## Uygulama sırası

1. `01_RouterRS.txt` → RouterRS CLI
2. `02_Sw-Core.txt` → Sw-Core CLI
3. Diğer `02_SW-*.txt` dosyaları → ilgili switch CLI
4. `03_GUI_ADIMLARI.md` → PC / sunucu / AP / telefon
5. `04_TEST_VE_TROUBLESHOOT.md` ile doğrula
6. Sunum için `05_SUNUM_NOTLARI.md`

Giriş bilgileri (tüm ağ cihazları):

- enable secret: `Hospital2026`
- kullanıcı: `admin` / `Hospital2026`
- Wi-Fi: SSID `HASTANE-WIFI`, parola `Wifi2026!`
