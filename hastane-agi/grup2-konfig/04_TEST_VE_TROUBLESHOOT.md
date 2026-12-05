# 04 — Test ve Troubleshooting (Grup 2 / şart 4)

Bu bölüm sunumda **canlı** gösterilecek. Önce Realtime ping’ler, sonra
Simulation PDU, en sonda bir hata-düzeltme demosu.

## 1) Ping / tracert tablosu

Kaynak cihazın **Command Prompt** (veya telefon terminal) ekranından çalıştır.

| # | Kaynak | Komut | Hedef anlamı | Beklenen |
| --- | --- | --- | --- | --- |
| 1 | PC-DKR1 | `ping 192.168.2.1` | Kendi gateway (VLAN 10) | Başarılı |
| 2 | PC-DKR1 | `ping 192.168.2.33` | Hemşire gateway (VLAN 20) | Başarılı (inter-VLAN) |
| 3 | PC-DKR1 | `ping 192.168.2.194` | SRV-DATA | Başarılı |
| 4 | PC-PWT1 | `ping 192.168.2.195` | SRV-WEB | Başarılı |
| 5 | PC-ADM1 | `ping 192.168.2.129` | Eczane gateway | Başarılı |
| 6 | PC-LAB1 | `ping 192.168.2.161` | CCTV gateway | Başarılı |
| 7 | PC-APT1 | `ping 192.168.2.225` | Wi-Fi gateway | Başarılı |
| 8 | CAM-1 | `ping 192.168.2.193` | Server gateway | Başarılı |
| 9 | HP-Pasien1 | `ping 192.168.2.194` | Wi-Fi → sunucu | Başarılı |
| 10 | PC-DKR1 | `tracert 192.168.2.195` | Yol: PC → Gi0/0.10 → Gi0/0.70 → SRV | İlk hop `.1`, sonra sunucu |
| 11 | PC-DKR1 | `ping 192.168.2.0` | Ağ adresi | Başarısız (normal) |
| 12 | PC-DKR1 | `ping 192.168.2.31` | Broadcast /27 | Başarısız veya transient (normal) |

Not: İlk ping’de ARP yüzünden 1 paket timeout olabilir; ikinci denemede yeşil olmalı.

## 2) Simulation modunda PDU testleri

1. Altta **Simulation** moduna geç.
2. **Add Simple PDU** (zarf ikonu) seç.
3. Kaynak: `PC-DKR1` → hedef: `SRV-WEB`
4. **Capture / Forward** ile paketi izle.
5. Beklenen yol özeti:
   - PC-DKR1 → SW-Dokter → Sw-Core → RouterRS (VLAN 10)
   - RouterRS routing → VLAN 70
   - Sw-Core → SW-SRV → SRV-WEB
6. İkinci PDU: `HP-Pasien1` → `PC-ADM1` (Wi-Fi VLAN 80 → Admin VLAN 30)
7. PDU List’te ikisi de **Successful** olmalı.

## 3) Kontrol komutları (CLI)

### RouterRS

```
show ip interface brief
show ip dhcp binding
show ip dhcp pool
show running-config | section interface GigabitEthernet0/0
```

Beklenen: `GigabitEthernet0/0.10` … `.80` satırları **up/up**, IP’ler plana uygun.

### Sw-Core

```
show vlan brief
show interfaces trunk
show cdp neighbors
show ip interface brief
```

Beklenen:

- VLAN 10–80 isimleri görünür
- Gi0/1 ve Fa0/1–6, Fa0/8 trunk
- Fa0/7 VLAN 80 access
- Vlan70 = `192.168.2.200`

### Bölüm switch (ör. SW-Dokter)

```
show vlan brief
show interfaces trunk
show ip interface brief
```

## 4) Beş sorun → belirti → çözüm

### Senaryo 1 — DHCP IP vermiyor

- **Belirti:** PC’de IP `0.0.0.0` veya APIPA (`169.254.x.x`)
- **Olası neden:** Access VLAN yanlış / router subif down / excluded aşırı
- **Çözüm:**
  1. Switch’te `show vlan brief` → PC portu doğru VLAN’da mı?
  2. Router’da `show ip interface brief` → ilgili `.x` up mu?
  3. `show ip dhcp pool` → havuz bitmiş mi?
  4. PC’de DHCP’yi kapatıp aç (Static’e alıp tekrar DHCP)

### Senaryo 2 — Aynı VLAN’da ping var, başka VLAN yok

- **Belirti:** `ping` gateway OK, `192.168.2.194` fail
- **Olası neden:** Trunk’ta VLAN eksik veya router’da subif yok
- **Çözüm:**
  1. Sw-Core `show interfaces trunk` → allowed list 10,20,30,40,50,60,70,80
  2. Router’da ilgili `encapsulation dot1Q` satırı var mı?
  3. Sunucu gateway’i `192.168.2.193` mi?

### Senaryo 3 — Trunk yerine access unutulmuş (eski config kalıntısı)

- **Belirti:** Bölüm PC’leri hiç gateway’e çıkamıyor; CDP komşu görünüyor
- **Olası neden:** Sw-Core Fa0/x hâlâ `switchport mode access`
- **Çözüm:** `02_Sw-Core.txt` içindeki trunk komutlarını tekrar yapıştır;
  bölüm switch Fa0/1’in de trunk olduğunu doğrula

### Senaryo 4 — Wi-Fi bağlı ama internet/sunucu yok

- **Belirti:** Telefon SSID’ye bağlı, IP aldı, `ping 192.168.2.194` fail
- **Olası neden:** AP portu VLAN 80 değil / Gi0/0.80 yok
- **Çözüm:**
  1. Sw-Core Fa0/7 → `switchport access vlan 80`
  2. Router `show ip interface brief` → `Gi0/0.80` = `192.168.2.225`
  3. Telefonda gateway `192.168.2.225` mi bak

### Senaryo 5 — `www.hastane.local` açılmıyor, IP ile açılıyor

- **Belirti:** `http://192.168.2.195` OK, isim fail
- **Olası neden:** DNS servisi kapalı veya DHCP DNS alanı boş
- **Çözüm:**
  1. SRV-DATA Services → DNS = On, kayıt `www.hastane.local` → `192.168.2.195`
  2. PC `ipconfig` → DNS `192.168.2.194`
  3. `ping www.hastane.local`

## 5) Sunumda canlı hata-düzeltme senaryosu (hazırla)

**Demo adı:** “Trunk’tan VLAN 70 düştü”

### Önceden (sunumdan hemen önce, hoca görmeden)

Sw-Core CLI:

```
configure terminal
interface GigabitEthernet0/1
 switchport trunk allowed vlan remove 70
 end
```

### Hocaya göster

1. `PC-DKR1` → `ping 192.168.2.194` → **FAIL**
2. Aynı PC → `ping 192.168.2.1` → **OK** (kendi VLAN sağlam)
3. Sw-Core → `show interfaces trunk` → Allowed listede **70 yok**
4. Teşhis cümlesi: “Inter-VLAN routing var ama trunk sunucu VLAN’ını taşımıyor.”

### Düzeltme (canlı)

```
configure terminal
interface GigabitEthernet0/1
 switchport trunk allowed vlan 10,20,30,40,50,60,70,80
 end
write memory
```

5. Tekrar `ping 192.168.2.194` → **OK**
6. İstersen Simulation’da bir PDU daha gönder → Successful

Bu demo şart 4’ü (connectivity test & troubleshoot) doğrudan karşılar.
