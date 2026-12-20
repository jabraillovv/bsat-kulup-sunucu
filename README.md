# Bilişim Kulübü Sunucusu

**Ad Soyad:** Mansur Zhabrailov  
**Port:** 8575

## Adımlar

- **Adım 0:** GitHub'da herkese açık bir depo oluşturdum ve SSH ile Ubuntu ortamına klonladım.
- **Adım 1:** Bellek, disk, işlemci çekirdeği sayısı ve ağ arayüzlerini kontrol ettim. Çıktıları kanıt dosyasına kaydettim.
- **Adım 2:** `kulup` grubunu ve `/srv/kulup` dizinini hazırladım. Dizin izinlerini 775 olarak ayarladım.
- **Adım 3:** Nginx'i kurup 8575 portunu ve sayfa dizinini ayarladım. Yapılandırmayı test ettim ve servisi açılışta başlayacak şekilde etkinleştirdim.
- **Adım 4:** Duyuruları HTML sayfasına dönüştüren Bash betiğini hazırladım. Cron ile beş dakikada bir çalışmasını sağladım ve yeni bir duyuru ekleyerek kontrol ettim.
- **Adım 5:** Dinlenen portu, HTTP yanıtını ve sayfanın tarayıcıda açıldığını kontrol ettim.
- **Adım 6:** Nginx servis günlüğünü ve erişim günlüğünü inceleyip son satırlarını kaydettim.
- **Adım 7:** Sayfa dizinini tarihli bir tar.gz arşivine yedekledim ve arşivin içeriğini listeledim.
- **Adım 8:** Kanıt dosyalarını, betiği, duyuruları ve README dosyasını Git ile kaydedip GitHub'a gönderdim.

## Yapay zekâ kullanımı

ChatGPT'yi ödev gereksinimlerini anlamak, Bash betiğini tamamlamak, kurulum ve otomasyon komutlarını hazırlamak, hataları çözmek, duyuru metinlerini ve README taslağını oluşturmak için kullandım. GitHub deposunun oluşturulmasında ise Claude'dan yararlandım.

Kanıt dosyaları kendi Ubuntu ortamımdaki gerçek komut çıktılarından oluşturuldu.
