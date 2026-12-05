# Sehir Hastanesi — Grupi 2

Packet Tracer dosyası: `Sehir-Hastanesi-Grupi2.pkt`  
Sürüm: **9.0.1.0858** (senin Packet Tracer ile aynı)

## Ödev şartları

| Madde | İstenen | Bu projede |
| --- | --- | --- |
| 4 | Topoloji + Wi-Fi, `192.168.2.0/24` | Bütün hastane bu blokta. Wi-Fi VLAN 40: `192.168.2.224/27`, SSID `Hastane-WiFi` |
| 5 | IP + DHCP, `192.168.2.0/25` | VLAN 10 birebir `192.168.2.0/25`, DHCP pool `HASTANE` |
| 6 | Hostname / şifre / banner, `192.168.2.0/26` | Her cihazda hostname, `admin`/`Hospital2026`, banner. Klinik VLAN 20: `192.168.2.128/26` |
| 7 | Bağlantı testi, `192.168.2.0/27` | Sunucu VLAN 30: `192.168.2.192/27` — SRV-HIS + PC-Test |

Tabloda dört satır da `192.168.2.0` yazıyor. Aynı anda `/25`, `/26`, `/27` hepsini `.0`dan başlatmak mümkün değil; bu yüzden `/24` ana blok, diğerleri çakışmayan VLSM dilimleri.

## Adresleme

| VLAN | Ad | Ağ | Maske | Gateway | Cihazlar |
| --- | --- | --- | --- | --- | --- |
| 10 | HASTANE | 192.168.2.0/25 | 255.255.255.128 | 192.168.2.1 | PC-Resepsiyon, PC-Hemsire, PC-Doktor (DHCP). Switch yönetimi `.2` / `.3` |
| 20 | KLINIK | 192.168.2.128/26 | 255.255.255.192 | 192.168.2.129 | PC-Klinik, PC-Eczane (DHCP) |
| 30 | SUNUCU | 192.168.2.192/27 | 255.255.255.224 | 192.168.2.193 | SRV-HIS `192.168.2.194`, PC-Test `192.168.2.195` |
| 40 | WIFI | 192.168.2.224/27 | 255.255.255.224 | 192.168.2.225 | AP-WiFi, LAP-WiFi (DHCP) |

DHCP: `R-Hastane`. DNS: `192.168.2.194` (`his.hastane.local`).

## Topoloji

```
                 R-Hastane (2911, DHCP + VLAN SVI/subif)
                         |
                    SW-Hastane
                   /          \
          uç cihazlar      SW-Klinik
     (VLAN 10/30/40)     (VLAN 20)
```

Wi-Fi: AP-WiFi → SW-Hastane Fa0/4 (VLAN 40). LAP-WiFi kablosuz bağlanır, bakır kablo yok.

## Giriş bilgileri

- Kullanıcı: `admin`
- Enable / secret: `Hospital2026`
- Wi-Fi: `Hastane-WiFi` / `WiFi2026`
- Hostname’ler: `R-Hastane`, `SW-Hastane`, `SW-Klinik`

## Test (madde 7)

1. PC-Resepsiyon → `ipconfig` → `192.168.2.10–126`, maske `255.255.255.128`, gateway `192.168.2.1`
2. `ping 192.168.2.129` ve `ping 192.168.2.194`
3. Tarayıcı: `http://192.168.2.194` veya `http://his.hastane.local`
4. PC-Klinik → adres `192.168.2.140` civarı, maske `255.255.255.192` → `ping 192.168.2.195`
5. PC-Test → `ping 192.168.2.1` ve `ping 192.168.2.129`
6. LAP-WiFi → `ipconfig`; olmazsa Desktop → PC Wireless → `Hastane-WiFi` / `WiFi2026`
7. R-Hastane: `show ip interface brief`, `show ip dhcp binding` — SW-Hastane: `show vlan brief`
