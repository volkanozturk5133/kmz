# Mutfak Stoğu

Eşinizle birlikte kullanabileceğiniz mutfak stok ve harcama takibi.

**Adres:** https://volkanozturk5133.github.io/kmz/mutfak/

- Ürünlerin stoğunu −/+ ile güncelleyin; kritik seviyeye inenler kırmızı olur.
- "Aldım" ile alınan miktarı ve tutarı girin; stok artar, harcama kaydedilir.
- Harcamalar sekmesinde aylık toplam, önceki aya göre fark ve kategori dağılımı.
- "Bildirimleri aç" ile bir ürün kritik seviyeye düştüğünde telefona bildirim gelir (uygulama açıkken; örneğin eşiniz bir ürünü azalttığında sizin ekranınızda da bildirim çıkar).

Kurulum yapılmadan da açılır: o zaman veriler yalnızca o cihazda tutulur (yerel mod). Eşinizle ortak kullanmak için aşağıdaki Firebase kurulumunu yapın.

## Kurulum (bir kez, ~10 dakika)

1. https://console.firebase.google.com adresinde **Proje ekle** → isim verin (ör. `mutfak`). Google Analytics gerekmez.
2. **Build → Authentication → Başlayın → Sign-in method → Google**'ı etkinleştirin.
3. **Authentication → Settings → Authorized domains** listesine `volkanozturk5133.github.io` ekleyin.
4. **Build → Firestore Database → Veritabanı oluştur** → konum `eur3 (europe-west)` → **production mode**.
5. Firestore → **Rules** sekmesine aşağıdakini yapıştırın, iki e-posta adresini kendinizinkiyle değiştirip **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null
        && request.auth.token.email in ['sizin@gmail.com', 'esiniz@gmail.com'];
    }
  }
}
```

6. **Proje ayarları (⚙) → Genel → Uygulamalarınız → Web (</>)** ile bir web uygulaması ekleyin; çıkan `firebaseConfig` değerlerini `mutfak/firebase-config.js` dosyasına yapıştırın.
7. Sayfayı açın, Google ile giriş yapın ve **Hazır listeyi yükle**'ye basın.

## Telefonda uygulama gibi kullanmak

- **Android (Chrome):** menü → *Ana ekrana ekle*.
- **iPhone (Safari):** Paylaş → *Ana Ekrana Ekle*. iPhone'da bildirimler yalnızca ana ekrana eklenmiş uygulamada çalışır.
