# 03 — GUI Adımları (Packet Tracer)

Router ve switch CLI’ları bittikten sonra bu adımları uygula.
Topolojiye / kabloya dokunma.

## A) Bütün PC’leri DHCP’ye al

Şu cihazlar: `PC-DKR1`, `PC-DKR2`, `PC-PWT1`, `PC-PWT2`, `PC-ADM1`, `PC-ADM2`,
`PC-LAB1`, `PC-LAB2`, `PC-APT1`, `PC-APT2`, `CAM-1`, `CAM-2`.

Her biri için:

1. Cihaza tıkla.
2. **Desktop** sekmesi.
3. **IP Configuration** simgesine tıkla.
4. **DHCP** seçeneğini işaretle (Static kapalı olsun).
5. Birkaç saniye bekle. IP, Subnet Mask, Default Gateway ve DNS dolmalı.
6. Beklenen örnekler:
   - Doktor PC: `192.168.2.10` civarı, maske `255.255.255.224`, GW `192.168.2.1`
   - Hemşire: GW `192.168.2.33`
   - Admin: GW `192.168.2.65`
   - Lab: GW `192.168.2.97`
   - Eczane: GW `192.168.2.129`
   - Kamera: GW `192.168.2.161`
7. DNS alanı `192.168.2.194` olmalı. Boşsa DHCP’den gelmesini bekle;
   gelmezse Router’da `show ip dhcp binding` kontrol et.

Hızlı doğrulama: Desktop → **Command Prompt** → `ipconfig` / `ping 192.168.2.1`

## B) Sunuculara statik IP (VLAN 70)

### SRV-DATA — `192.168.2.194`

1. `SRV-DATA` → **Desktop** → **IP Configuration**
2. **Static** seç
3. IP Address: `192.168.2.194`
4. Subnet Mask: `255.255.255.224`
5. Default Gateway: `192.168.2.193`
6. DNS Server: `192.168.2.194`

### SRV-WEB — `192.168.2.195`

1. `SRV-WEB` → **Desktop** → **IP Configuration** → **Static**
2. IP: `192.168.2.195`
3. Mask: `255.255.255.224`
4. Gateway: `192.168.2.193`
5. DNS: `192.168.2.194`

### BACKUP — `192.168.2.196`

1. `BACKUP` → **Desktop** → **IP Configuration** → **Static**
2. IP: `192.168.2.196`
3. Mask: `255.255.255.224`
4. Gateway: `192.168.2.193`
5. DNS: `192.168.2.194`

## C) SRV-WEB: DNS + HTTP

### DNS kaydı `www.hastane.local`

1. `SRV-WEB` cihazına tıkla.
2. **Services** sekmesi.
3. Sol menüden **DNS** seç.
4. Service’i **On** yap.
5. Name: `www.hastane.local`
6. Address: `192.168.2.195` (veya web’i DATA’da tutuyorsan o IP)
7. **Add** düğmesine bas.
8. Listede kayıt görünsün.

Öneri: Web sitesi `SRV-WEB` üzerinde olduğu için A kaydı `192.168.2.195` olsun.
DHCP’deki DNS sunucusu `192.168.2.194` (SRV-DATA) ise DNS servisini
**SRV-DATA** üzerinde de açıp aynı kaydı oraya ekle. En kolayı:

- DNS servisini **SRV-DATA (192.168.2.194)** üzerinde aç
- Kayıt: `www.hastane.local` → `192.168.2.195`
- HTTP’yi **SRV-WEB** üzerinde aç

### HTTP (SRV-WEB)

1. `SRV-WEB` → **Services** → **HTTP**
2. HTTP’yi **On** yap (HTTPS istersen ayrıca aç)
3. `index.html` içeriğini düzenleyebilirsin (ör. “Sehir Hastanesi Grup 2”)
4. Test: herhangi bir PC’de Desktop → **Web Browser**
   - Adres: `http://192.168.2.195`
   - veya `http://www.hastane.local` (DNS doğruysa)

## D) Access Point0 Wi-Fi ayarı

1. `Access Point0` cihazına tıkla.
2. **Config** sekmesi.
3. Sol tarafta **Port 1** (kablosuz) / **Wireless** bölümüne gir.
   (Bazı PT sürümlerinde doğrudan **GUI** veya üstte SSID alanı görünür.)
4. SSID: `HASTANE-WIFI`
5. Authentication: **WPA2-PSK**
6. PSK Pass Phrase: `Wifi2026!`
7. Kaydet / bırak (PT çoğu zaman anında uygular).
8. Kablo tarafı (**Port 0**) Sw-Core Fa0/7’ye bağlı kalacak; IP vermene gerek yok.

## E) Telefonlar (HP-Pasien1 / HP-Pasien2)

1. Telefona tıkla.
2. **Config** veya **Desktop / PC Wireless** benzeri kablosuz ekranına gir.
   Smartphone-PT’de genelde:
   - **Config** → **Wireless0**
3. SSID: `HASTANE-WIFI`
4. Authentication: WPA2-PSK
5. Password: `Wifi2026!`
6. IP Configuration’da **DHCP** seçili olsun.
7. Beklenen adres: `192.168.2.234` civarı, maske `255.255.255.224`,
   gateway `192.168.2.225`, DNS `192.168.2.194`.

Bağlanmazsa:

- AP SSID/parola ile telefonun aynı mı bak
- Sw-Core Fa0/7 access VLAN 80 mi bak (`show vlan brief`)
- Router’da Gi0/0.80 up mi bak (`show ip interface brief`)

## F) Kısa kontrol listesi

- [ ] Tüm PC/CAM DHCP aldı
- [ ] Üç sunucu statik (.194/.195/.196)
- [ ] `http://192.168.2.195` açılıyor
- [ ] `www.hastane.local` çözülüyor (DNS açıksa)
- [ ] İki telefon `HASTANE-WIFI`’ye bağlandı ve `192.168.2.224/27` aldı
- [ ] Bir PC’den `ping 192.168.2.193` ve `ping 192.168.2.225` başarılı
