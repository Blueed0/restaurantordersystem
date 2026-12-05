# Şehir Hastanesi — Grupi 2

Packet Tracer dosyası: `Sehir-Hastanesi-v82.pkt`  
Bu dosya gerçek bir Packet Tracer **8.2.0** kaydıdır. 8.2.0, 8.2.1, 8.2.2 ve 9 ile açılır. Masaüstündeki eski `Sehir-Hastanesi.pkt` dosyasını kullanma; o dosya 9.0 içindir.

Açınca kip **Realtime** olsun. DHCP için 15–20 saniye bekle. Sığmazsa **View → Zoom Out**.

## Şartlar

Tablodaki dört ağ adresi de `192.168.2.0` diye yazılmış. Hepsini aynı anda vermek çakışır: `/24` içinde `/25`, `/26` ve `/27` aynı adresten başlarsa üst üste biner. Ana blok **192.168.2.0/24**. İçindeki ağlar birbirine girmeyecek şekilde bölündü.

| Şart | Ne istendi | Bu projede |
|---|---|---|
| 4 | Topoloji ve Wi-Fi, 192.168.2.0/24 | Bütün hastane bu blokta. Wi-Fi VLAN 40: `192.168.2.224/27` |
| 5 | IP adresleme ve DHCP, 192.168.2.0/25 | VLAN 10 birebir `192.168.2.0/25`, DHCP açık |
| 6 | Hostname ve temel konfigürasyon, 192.168.2.0/26 | Her cihazda hostname, şifre, banner. VLAN 20: `192.168.2.128/26` |
| 7 | Bağlantı testi, 192.168.2.0/27 | VLAN 30: `192.168.2.192/27`. Sunucu ve PC-Test bu ağda |

## Adres planı

| VLAN | Ad | Ağ | Maske | Geçit | Kim var |
|---|---|---|---|---|---|
| 10 | HASTANE | 192.168.2.0/25 | 255.255.255.128 | 192.168.2.1 | PC-Resepsiyon, PC-Hemsire, PC-Doktor (DHCP). Switch yönetimi: SW-Hastane `.2`, SW-Klinik `.3` |
| 20 | KLINIK | 192.168.2.128/26 | 255.255.255.192 | 192.168.2.129 | PC-Klinik, PC-Eczane (DHCP) |
| 30 | SUNUCU | 192.168.2.192/27 | 255.255.255.224 | 192.168.2.193 | SRV-HIS `192.168.2.194`, PC-Test `192.168.2.195` (sabit) |
| 40 | WIFI | 192.168.2.224/27 | 255.255.255.224 | 192.168.2.225 | AP-WiFi, LAP-WiFi (DHCP) |

DHCP, R-Hastane router'ındadır. DNS sunucusu `192.168.2.194`.

## Topoloji

```
                    R-Hastane
                    (router, DHCP)
                          |
                     SW-Hastane ---------------- SW-Klinik
                     |    |    |    |              |      |
                 Resepsiyon Hemsire Doktor     Klinik   Eczane
                     |         |
                  AP-WiFi    SRV-HIS
                     |       PC-Test
                  LAP-WiFi
```

LAP-WiFi kabloyla bağlı değildir. `Hastane-WiFi` ağına kendisi düşer.

## Giriş

| Yer | Değer |
|---|---|
| Kullanıcı | `admin` |
| Enable ve kullanıcı şifresi | `Hospital2026` |
| Wi-Fi SSID | `Hastane-WiFi` |
| Wi-Fi şifresi | `WiFi2026` |

CLI `Username:` sorarsa `admin` / `Hospital2026`. Sonra `enable` ve aynı şifre.

Hostname'ler: `R-Hastane`, `SW-Hastane`, `SW-Klinik`. Banner metni: `Sehir Hastanesi - Grupi 2`.

## Bağlantı testi

PC'de **Desktop → Command Prompt**. Tarayıcı: **Desktop → Web Browser**.

1. PC-Resepsiyon'da `ipconfig`. Adres `192.168.2.10` ile `192.168.2.126` arasında, geçit `192.168.2.1`, maske `255.255.255.128` olmalı.
2. Aynı PC'den `ping 192.168.2.129` (klinik geçidi) ve `ping 192.168.2.194` (HIS).
3. Tarayıcıda `http://his.hastane.local` veya `http://192.168.2.194`.
4. PC-Klinik'te `ipconfig`. Adres `192.168.2.140` civarı, maske `255.255.255.192`. Sonra `ping 192.168.2.195`.
5. PC-Test'te `ping 192.168.2.1` ve `ping 192.168.2.129`. Bu, `/27` ağından diğer ağlara çıkışı gösterir.
6. LAP-WiFi'de `ipconfig`. Adres `192.168.2.230` civarı olmalı. Olmazsa **Desktop → PC Wireless** ekranından `Hastane-WiFi` seç, şifre `WiFi2026`.
7. R-Hastane CLI: `show ip interface brief` ve `show ip dhcp binding`. SW-Hastane'de `show vlan brief`.

## Olmazsa bakılacak yer

- Adres `0.0.0.0` ise 20 saniye bekle, `ipconfig`i yenile. Hâlâ boşsa PC'de **Desktop → IP Configuration** ve DHCP seçili mi bak.
- Ping geçide gidiyor, başka VLAN'a gitmiyorsa R-Hastane'de `show ip interface brief` ile GigabitEthernet0/0/0.10, .20, .30 ve .40 `up` olmalı.
- Sadece bir PC cevap vermiyorsa kablo ve portun VLAN'ı: SW-Hastane'de `show vlan brief`.
- Wi-Fi düşmüyorsa dizüstü kablosuz kartı `Hastane-WiFi` / `WiFi2026` ile elle bağlanır. VLAN 40'ı PC-Test ile karıştırma; Wi-Fi adresi `192.168.2.224` ile başlayan aralıktadır.
