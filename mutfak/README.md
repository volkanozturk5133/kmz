# Mutfak Stoğu

Eşinizle birlikte kullanabileceğiniz mutfak stok ve harcama takibi.

**Adres:** https://volkanozturk5133.github.io/kmz/mutfak/

- Ürünlerin stoğunu −/+ ile güncelleyin; kritik seviyeye inenler kırmızı olur.
- "Aldım" ile alınan miktarı ve tutarı girin; stok artar, harcama kaydedilir.
- Harcamalar sekmesinde aylık toplam, önceki aya göre fark ve kategori dağılımı.
- "Bildirimleri aç" ile bir ürün kritik seviyeye düştüğünde telefona bildirim gelir (uygulama açıkken; örneğin eşiniz bir ürünü azalttığında sizin ekranınızda da bildirim çıkar).

## Nasıl çalışıyor

Veriler Firebase'deki `mutfak-stogu` projesinde (Firestore, Avrupa) tutulur. Sayfa açılınca otomatik olarak anonim oturum açar; giriş yapmaya gerek yoktur.
Bağlantıyı bilen herkes listeyi görüp değiştirebilir, bu yüzden bağlantıyı yalnızca eşinizle paylaşın.

Firestore kuralı: `allow read, write: if request.auth != null;`

## Telefonda uygulama gibi kullanmak

- **Android (Chrome):** menü → *Ana ekrana ekle*.
- **iPhone (Safari):** Paylaş → *Ana Ekrana Ekle*. iPhone'da bildirimler yalnızca ana ekrana eklenmiş uygulamada çalışır.
