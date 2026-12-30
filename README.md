# Kripto Lisans Paneli

Yazılımını mağazada listele, alıcının cüzdanına devredilebilir bir ERC-721 lisansı ver ve ürünün içinden lisansın hâlâ geçerli olup olmadığını denetle.

[Yerel kurulum](#yerel-kurulum) · [API örnekleri](#api-örnekleri) · [Entegrasyon rehberi](docs/integration.md)

Mağazadaki **Veri Panosu** 30 günlük, **Başlangıç Şablonu** ise süresiz bir lisans örneği. Uygulama her ikisinde de lisansın güncel sahibini ve geçerliliğini sorgulayabilir.

<details>
<summary>Örnek ürünleri mağazada gör</summary>

![Veri Panosu ve ücretsiz Başlangıç Şablonu için fiyat, süre ve satın alma seçenekleri](docs/screenshots/02-store.png)

Görseldeki TL fiyatı örnek veridir. Mağazadaki iptal ifadesine rağmen sözleşme, yöneticiye lisans iptali yetkisi verir.

[Diğer panel ekranları](docs/screenshots/)

</details>

## Yerel kurulum

PHP 8.3+ ile `gmp`, `curl`, `pdo`, `json`, `mbstring` ve seçtiğin veritabanı için `pdo_sqlite` veya `pdo_mysql` gerekir. Cüzdanla girişte kullanılan `gmp` eklentisinin etkin olduğunu kontrol et. [PHP bağımlılıkları](composer.json) `vendor/` ile birlikte gelir. Yeni kurulumda Composer çalıştırman gerekmez.

```bash
git clone https://github.com/ssilistre/cripto-lisans.git
cd cripto-lisans
php -S localhost:8080 -t public
```

1. `http://localhost:8080/install` adresini aç. İlk ziyarette oluşan `data/setup_token.txt` dosyasındaki tek kullanımlık kodu kendi kurulum ekranına gir. Kodu paylaşma.
2. Site adını ve URL’yi kontrol et. **MetaMask’ı bağla** ile seçtiğin cüzdan yönetici olur.
3. Yerelde SQLite seçebilir veya MySQL bilgilerini girip **Bağlantıyı test et** düğmesini kullanabilirsin. Ağ ayarlarını sonraya bırakmak için zincir adımını boş geç.
4. **Kurulumu tamamla** düğmesine bas. [Sihirbaz](app/Controllers/InstallController.php) tabloları oluşturur, `.env` dosyasını yazar, `data/installed.lock` ile kurulumu kilitler ve kurulum kodunu siler.

<details>
<summary>Paylaşımlı sunucuda kurulum ve dosya izinleri</summary>

- cPanel veya Plesk’te PHP sürümünü ve eklentileri kontrol et. ZIP ya da Git ile gelen projenin tamamını `vendor/` dahil yükle. Bağımlılıkları kilit dosyasından tekrar kurman gerekirse proje kökünde `composer install` çalıştır.
- Alan adının web kökünü yalnızca `public/` dizinine ayarla. `app/`, `data/` ve `.env` web kökünün dışında kalmalı. Apache için [yönlendirme kuralları](public/.htaccess) depoda.
- PHP’ye `data/` ve `tmp/` dizinlerine yazma, kurulum sırasında proje kökünde `.env` oluşturma izni ver. Sihirbaz `.env` ve kurulum kodu için `0600` iznini ayarlamayı dener. Sunucudaki izinleri kontrol et.
- Kendi alan adında `/install` sayfasını aç ve yukarıdaki adımları izle. Sonrasında site ve SEO ayarları `/admin/site`, SMTP ayarları `/admin/mail` altında.

</details>

## Üründen lisansa

**Ağı seç.** `/admin/network` ekranında ağ, RPC adresi ve sözleşme adresini ayarla. Mevcut bir sözleşmeyi kullanabilir veya **Kontratı kur** ile [LicenseNFT](contracts/LicenseNFT.sol) sözleşmesini MetaMask üzerinden yayımlayabilirsin. Deneme için Sepolia’yı seçebilirsin. Cüzdanla panelin aynı ağı kullandığını kontrol et. Sözleşme dağıtımı, lisans basımı ve devir ağ ücreti gerektirir.

**Lisansı hazırla.** `/admin/products` ekranında süreyi ve fiyatı belirleyip **Ürünü kaydet**’e bas. **Lisans oluştur** ile alıcıya özel bir belgeyi (voucher) MetaMask’ta imzala. Panel bir teslim bağlantısı üretir. NFT, alıcı bu bağlantıdan `redeem` işlemini onayladığında basılır. Alıcı, ücretsiz üründe bile ağ ücretini öder.

**Devri izle.** Kullanıcı `/licenses` ekranında lisanslarını görür ve `transferFrom` ile başka bir cüzdana devredebilir. Uygulama sonraki kontrolde güncel sahibi sorgulamalı. `/store` üzerinden gelen ücretsiz veya kripto ödemeli siparişler, otomatik imza kapalıyken yönetici imzasını bekler. Stripe üzerinden ödeme henüz desteklenmiyor.

## API örnekleri

Kurulumdan sonra ikinci terminalde `123` yerine sorgulamak istediğin lisans numarasını yaz.

```bash
curl -i "http://localhost:8080/api/verify?token_id=123"
```

RPC veya sözleşme adresi eksikse panel HTTP `503` ile şu yanıtı verir.

```json
{"valid":false,"error":"chain not configured"}
```

Bu durumda `/admin/network` ayarlarına bak. Ağ yapılandırıldığında basılmış bir lisans için [API](app/Controllers/ApiController.php) `valid`, `token_id`, `product_id`, `owner`, `expiry`, `perpetual` ve `product_uri` alanlarını döndürür. `expiry = 0` süresiz lisansı belirtir. Yönetici sözleşmede süresiz bir lisansı da iptal edebilir. İptal edilince `valid` değeri `false` olur.

| Uygulamanın sorusu | Çağrı |
| --- | --- |
| Bu lisans numarası geçerli mi? | `GET /api/verify?token_id=123` |
| Kullanıcı bu lisansın sahibi mi? | `GET /api/challenge?token_id=123` ile mesaj al. Cüzdana imzalatıp `token_id`, `message` ve `signature` alanlarını `POST /api/verify-owner` ile gönder. |
| Bu cüzdanın ürün için geçerli bir lisansı var mı? | `GET /api/access?product_id=1` ile mesaj al. `product_id`, `message` ve `signature` alanlarını `POST /api/access` ile gönder. |

Ürün erişimi için dönen `message` değerini değiştirmeden imzalat. Mesaj tek kullanımlık ve beş dakika geçerli. Başarılı yanıtta `valid`, `address` ve `token_id` bulunur. Lisans numarasını bilen herkes geçerlilik sorgusu yapabilir. Sahiplik gerektiren bir işlemde cüzdan kontrolünü de kullan.

[PHP entegrasyon örneğini](docs/php-integration.md) inceleyebilir veya kendi panelinden hazır istemciyi indirebilirsin. Panel, adresini `/download/license.php`, `/download/license.py`, `/download/license.go` ve `/download/license.cs` yollarından sunduğu istemcilere ekler.

## Çalışma biçimi ve sınırlar

- [Tarayıcı](public/assets/app.js) ethers.js ve MetaMask ile cüzdan girişini (SIWE), EIP-712 imzasını, basımı ve devri yürütür. PHP ve Fat-Free Framework imzaları doğrular, JSON-RPC üzerinden zinciri okur. Girişte adres, imza ve tek kullanımlık değer kontrol edilir. EIP-4361 iletisinin tüm alanları ayrıştırılmaz.
- Varsayılan akışta imzayı yönetici cüzdanı verir. İsteğe bağlı `SIGNER_KEY` tanımlanırsa [mağaza siparişlerini sunucu imzalar](app/Lib/Vouchers.php). Bu seçim özel anahtarın sunucuda tutulmasını gerektirir.
- [Lisanslarım](app/Controllers/LicenseController.php) ve ürün erişim kontrolü paneldeki lisans kayıtlarını tarayıp zincirdeki sahibi sorgular. Kayıtlar arttıkça daha fazla ağ sorgusu gerekebilir. Prototipte devir olaylarını izleyen bir indeksleyici, cihaz bağlama ve kopya koruması yok.

<details>
<summary>Panelin uyguladığı kontroller</summary>

[Giriş noktası](public/index.php) yönetim, kurulum ve satın alma isteklerinde CSRF kontrolü yapar. Oturum çerezlerinde `HttpOnly` ve `SameSite=Lax` kullanılır, HTTPS algılandığında `Secure` etkinleşir. Yanıtlarda `X-Frame-Options`, `X-Content-Type-Options` ve `Referrer-Policy` bulunur. Varsayılan hata ayarı `DEBUG=0` değeridir.

Giriş ve sahiplik mesajı isteyen uçlarda istek sınırı vardır. Süresi geçen mesaj kayıtları temizlenir. Panel parametreli SQL sorguları kullanır ve ürün görsellerinde SVG kabul etmez.

</details>

## Lisans

[MIT](LICENSE) © 2026 ssilistre
