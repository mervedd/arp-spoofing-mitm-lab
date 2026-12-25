# ARP Spoofing ile Ortadaki Adam (MITM) Saldırısı — Laboratuvar Çalışması

Yerel ağda ARP protokolünün kimlik doğrulama eksikliğini kullanarak bir Ortadaki Adam (MITM) saldırısının nasıl kurulduğunu, şifresiz HTTP trafiğinden düz metin parolanın nasıl yakalandığını ve bu saldırıya karşı hangi önlemlerin alınabileceğini adım adım gösteren bir sızma testi çalışması.

Sakarya Uygulamalı Bilimler Üniversitesi Bilişim Güvenliği Teknolojisi programında, **Sızma Testi ve Güvenlik Açığı Analizi** dersi için hazırlanmıştır.

> ⚠️ **Yasal uyarı:** Tüm adımlar, dış ağlardan tamamen yalıtılmış sanal bir laboratuvarda (iki VirtualBox makinesi) eğitim amacıyla yapılmıştır. ARP spoofing'i size ait olmayan bir ağda, izin almadan uygulamak suçtur. Buradaki bilgiler yalnızca savunma ve farkındalık içindir.

## Saldırı nedir?

ARP (Address Resolution Protocol), yerel ağda IP adreslerini fiziksel MAC adresleriyle eşleştirir. ARP'ın **kimlik doğrulama mekanizması yoktur**: bir cihaz, kendisi sormamış olsa bile gelen ARP yanıtlarını doğrulamadan kabul eder.

ARP spoofing'de saldırgan, hem kurbana hem ağ geçidine sahte ARP yanıtları göndererek kendi MAC adresini karşı tarafın IP'siyle eşleştirir. Böylece iki taraf arasındaki bütün trafik saldırganın makinesinden geçer ve dinlenebilir.

## Laboratuvar ortamı

| Rol | Sistem | IP |
|---|---|---|
| Saldırgan | Kali Linux | 10.0.2.4 |
| Kurban | Windows 10 | 10.0.2.15 |
| Ağ geçidi | NAT Gateway | 10.0.2.1 |

Araçlar: `dsniff` (arpspoof), Wireshark, Python `http.server`. Adresler VirtualBox NAT ağının varsayılan değerleridir.

## Adımlar

### 1. Ağ bilgilerinin tespiti

Kali'de `ip a` ve `ip route`, Windows'ta `ipconfig` ile iki makinenin IP/MAC adresleri ve ağ geçidi belirlendi.

![Kali ağ arayüzü](docs/img/01-kali-arayuz.jpg)
![Kurban ipconfig](docs/img/03-kurban-ipconfig.png)

### 2. Saldırı öncesi ARP tablosu

Kanıt için, zehirlemeden önce kurbanda `arp -a` çalıştırıldı. Ağ geçidi (10.0.2.1) gerçek MAC adresi `52-55-0a-00-02-01` ile eşleşmiş durumdaydı.

![Saldırı öncesi ARP tablosu](docs/img/04-arp-once.jpg)

### 3. IP forwarding ve çift yönlü zehirleme

Kurbanın internetinin kesilmemesi için Kali'de IP yönlendirme açıldı:

```bash
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
```

İki ayrı terminalde `arpspoof` eşzamanlı çalıştırıldı:

```bash
# Kurbana: "ağ geçidi benim"
sudo arpspoof -i eth0 -t 10.0.2.15 10.0.2.1
# Ağ geçidine: "kurban benim"
sudo arpspoof -i eth0 -t 10.0.2.1 10.0.2.15
```

![arpspoof](docs/img/05-arpspoof.jpg)

### 4. Zehirlenmenin doğrulanması

Kurbanda `arp -a` tekrar çalıştırıldığında, ağ geçidinin MAC adresinin **saldırganın adresine** (`08-00-27-63-b0-05`) döndüğü görüldü. Artık tüm trafik Kali üzerinden akıyor.

![Saldırı sonrası ARP tablosu](docs/img/06-arp-sonra.jpg)

### 5. Trafiği dinleme ve parolayı yakalama

Kali'de Wireshark `eth0` üzerinde `ip.addr == 10.0.2.15 and http` filtresiyle başlatıldı. Kimlik bilgisi iletimini test etmek için Kali'de Python ile şifresiz bir HTTP oturum açma sayfası yayınlandı:

```bash
python3 -m http.server 8080
```

![Wireshark HTTP](docs/img/07-wireshark-http.jpg)
![Test HTTP sunucusu](docs/img/08-http-sunucu.jpg)

Kurban tarayıcıdan `http://10.0.2.4:8080/login.html` adresine ("Güvenli değil" uyarısına rağmen) girip formu gönderdi. Wireshark'ta `http.request.method == "POST"` filtresi uygulanıp paket üzerinde **Follow → HTTP Stream** yapıldığında, gönderilen `username` ve `password` değerleri **hiçbir şifreleme olmadan düz metin** olarak okundu.

![POST yanıtı](docs/img/09-post-yaniti.jpg)
![POST filtresi](docs/img/10-post-filtre.jpg)
![HTTP Stream](docs/img/11-http-stream.jpg)

## Saldırıyı mümkün kılan açıklar

1. **ARP'ın durumsuz yapısı:** Protokol, gelen ARP yanıtlarını doğrulamadan kabul eder. Kurban, sormadığı hâlde gelen sahte yanıtla önbelleğini günceller.
2. **Şifresiz HTTP:** Trafik saldırganın arasından geçse bile, veri HTTPS ile şifreli olsaydı okunamazdı. HTTP kullanıldığı için form verileri düz metin taşındı.

## Alınabilecek önlemler

| Önlem | Ne yapar |
|---|---|
| **Dynamic ARP Inspection (DAI)** | Switch'te DHCP Snooping tablosuna uymayan sahte ARP paketlerini engeller |
| **Statik ARP kaydı** (`arp -s`) | Kritik cihazlarda MAC-IP eşleşmesini sabitler, sahte yanıtla değişmez |
| **HTTPS + HSTS** | Veriyi uçtan uca şifreler, tarayıcının HTTP'ye düşmesini önler |
| **VPN** | Güvensiz ağlarda tüm trafiği şifreler |
| **VLAN segmentasyonu** | ARP yayınlarının yayılma alanını daraltır |
| **IDS/IPS** (ARPwatch, Snort) | Aynı MAC'in birden çok IP'ye atandığını tespit edip uyarır |

## Kaynaklar

- Plummer, D. C. (1982). *An Ethernet Address Resolution Protocol* (RFC 826). IETF.
- OWASP Foundation — *Man-in-the-Middle Attack & Transport Layer Protection Cheat Sheet*
- *Wireshark User's Guide* — Analyzing HTTP Streams and Display Filters
- Kali Linux Tools — *dsniff / arpspoof* dokümantasyonu
- Stallings, W. (2017). *Cryptography and Network Security* (7th ed.). Pearson.

---

**Hazırlayan:** Merve Demirel ([@mervedd](https://github.com/mervedd))
