# Stok Takip Scripti kurulumu (cPanel)

Bu belge, [stok takip scripti](https://hazirsiteler.com/scriptler/stok-takip-programi) paketini kendi hostinginize nasıl kuracağınızı anlatır. Uğraşmak istemezseniz hosting bilgilerinizi iletin, [kurulumu ücretsiz yapalım](https://hazirsiteler.com/ucretsiz-kurulum).

## Gerekenler

- PHP 8.2, 8.3 ve 8.4
- MySQL veya MariaDB
- Alan adınızın hostinge yönlendirilmiş olması
- SSL sertifikası
- Zamanlanmış görev (cron): E-posta ve SMS için 5 dakikada bir cron gerekir

## Adımlar

1. **PHP sürümü:** cPanel'de MultiPHP Yöneticisi ekranından alan adınız için uygun PHP sürümünü seçin.
2. **Veritabanı:** MySQL Veritabanı Sihirbazı ile veritabanı ve kullanıcı açın, kullanıcıya tüm yetkileri verin.
3. **Dosyalar:** ZIP dosyasını `public_html` içine yükleyip orada çıkarın. Dosyalar alt klasörde kalmasın.
4. **Sihirbaz:** Tarayıcıda `alanadiniz.com/install` adresini açın, veritabanı bilgilerini ve yönetici hesabını girin.
5. **Temizlik:** Kurulum bitince `install` klasörünü silin.
6. **E-posta:** Panelde SMTP bilgilerini girip deneme e-postası gönderin.
7. **Cron:** cPanel'de Cron Jobs ekranından panelde yazan komutu ekleyin. E-posta ve SMS için 5 dakikada bir cron gerekir.

## İlk ayarlar

- Depoları ve birimleri tanımlayın.
- Ürünleri Excel ile aktarın.
- Açılış sayımını yapıp stoğu eşitleyin.
- Barkod etiketini yazdırıp okuyucuyla deneyin.

## Sık görülen hatalar

| Belirti | Olası neden |
| --- | --- |
| 500 hatası | PHP sürümü eski ya da `.htaccess` yüklenmemiş |
| Veritabanına bağlanılamadı | Kullanıcı veritabanına eklenmemiş veya şifre yanlış |
| Sayfalar 404 veriyor | `.htaccess` eksik ya da mod_rewrite kapalı |
| E-posta gelmiyor | SMTP bilgileri girilmemiş |

[Stok Takip Scripti sayfasına dön ve satın al](https://hazirsiteler.com/scriptler/stok-takip-programi)
