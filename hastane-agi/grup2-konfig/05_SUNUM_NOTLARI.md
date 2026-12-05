# 05 — Sunum Notları (Grup 2)

Kısa konuşma metni. Hocanın 4 şartını tek tek karşıla.

## Giriş (30 sn)

“Topoloji hazırdı: RouterRS, Sw-Core, bölüm switch’leri, sunucular ve Wi-Fi.
Eski adresleme `192.168.10.x` idi. Hocanın istediği blok `192.168.2.0/24`.
Topolojiye dokunmadan VLSM ile yeniden adresledik; DHCP, hostname/banner ve
bağlantı testlerini buna göre kurduk.”

## Şart 1 — Network topology & Wi-Fi → `192.168.2.0/24`

- Tüm hastane tek blokta: **192.168.2.0/24**
- Router-on-a-stick: RouterRS `Gi0/0` üzerinde 8 subinterface
- Wi-Fi: Access Point0 → Sw-Core Fa0/7 → VLAN 80 (`192.168.2.224/27`)
- SSID: `HASTANE-WIFI` (WPA2-PSK), telefonlar DHCP ile bu bloktan adres alıyor

Göster: topoloji tuvali + AP Config SSID + bir telefonun `ipconfig` çıktısı.

## Şart 2 — IP addressing & DHCP → `/25`

- `/25` grubu: **192.168.2.0/25** = VLAN 10–40 (doktor, hemşire, admin, lab)
- Bu alanın içinde her bölüm `/27` dilim
- DHCP **RouterRS** üzerinde; her havuzda ilk 9 adres excluded
- DNS: `192.168.2.194`

Göster: `show ip dhcp pool` + bir PC’de DHCP ile gelmiş adres
(`192.168.2.0/25` aralığında, maske `/27`).

Konuşma cümlesi:
“Hoca `/25` istedi; ana klinik/idare alanını `/25` yaptık, içeride
bölümleri `/27` ile ayırdık. Böylece hem şart sağlandı hem VLAN’lar çakışmadı.”

## Şart 3 — Hostnames & basic configuration → `/26`

- `/26` grubu: **192.168.2.128/26** = VLAN 50–60 (eczane + CCTV)
- Tüm cihazlarda:
  - hostname (`RouterRS`, `Sw-Core`, `SW-Dokter` …)
  - `enable secret`
  - `service password-encryption`
  - banner MOTD
  - console / vty login
  - Router’da SSH + kullanıcı `admin`, domain `hastane.local`

Göster: herhangi bir switch’te `show running-config` başı (hostname, banner)
ve Router’da `Gi0/0.50` / `.60` adresleri.

## Şart 4 — Connectivity test & troubleshoot → `/27`

- Sunucu ağı birebir `/27`: **192.168.2.192/27** (VLAN 70)
- Statikler: `.194` DATA, `.195` WEB, `.196` BACKUP
- Bölümler arası ping + `tracert`
- Simulation PDU
- Canlı arıza: trunk’tan VLAN 70’i çıkarıp geri ekleme
  (`04_TEST_VE_TROUBLESHOOT.md` senaryosu)

Göster: `ping 192.168.2.194`, `show vlan brief`, sonra hata-düzeltme demosu.

## Bir dakikalık kapanış

“Özet: `/24` hastane bloğu, `/25` DHCP’li klinik-idare, `/26` hostname ile
eczane-kamera grubu, `/27` sunucu test ağı. Topoloji aynı, plan hocanın
maskelerine uyuyor.”

## Hızlı kimlik bilgileri (sorarlarsa)

| Ne | Değer |
| --- | --- |
| enable / console | `Hospital2026` |
| kullanıcı | `admin` / `Hospital2026` |
| Wi-Fi | `HASTANE-WIFI` / `Wifi2026!` |
| DNS / web | `192.168.2.194` / `http://192.168.2.195` |
| Yönetim GW | `192.168.2.193` |
