# Vayrav5 · v2.5.0

Çok oyunculu parti oyunu. Bu sürüm, önceki v2.4.0 paketinin üzerine hazırlanmıştır.

## v2.5.0 değişiklikleri

- **Işıkları Söndür:** 4×4 tahta durumunun gönderimi ve kilitleme akışı sağlamlaştırıldı; gönderilen durum tur boyunca korunur.
- **Lazer Aynaları:** 9×9 aynalar belirgin `/` ve `\\` yüzeyleriyle gösterilir, giriş noktası belirtilir, tahta 5 saniye sonra gizlenir ve cevaplar tam kenar + satır/sütun olarak seçilir.
- **Şifre Kırıcı:** 90 saniyelik bağımsız süre, sınırsız deneme ve her denemede doğru konum / doğru renk geri bildirimi eklendi.
- **Hangisi Daha Büyük?:** Hedef nesnenin görsel ölçek aralığı genişletildi; slider görseli gerçek boy oranına göre güncellenir.
- **Kabı Doldur:** Basılı tutma süresiyle dolum, kısmi görünür dolum göstergesi, gizli son bölüm ve taşırma cezası eklendi.
- **Farklı Ol:** Herkes aynı açık uçlu soruyu yanıtlar; geçerli cevaplar içinde daha az tekrarlanan cevap daha yüksek puan alır, geçersiz cevap sıfır puandır.
- **YKS Bilgi Arenası:** TYT/AYT matematik, geometri, fizik, kimya ve biyoloji konularında 53 özgün soru eklendi.
- Yeni oyunlar tekli ve Karma Mod oyun listelerine eklendi; ilgili oyun kategorilerine yerleştirildi.

## Çalıştırma

```bash
npm install
npm start
```

## Kontroller

```bash
npm test
node --check server.js
```

`npm test` içerik ve oyun bağlantı kontrollerini çalıştırır. Çok oyunculu canlı test için bağımlılıkların kurulması ve sunucunun iki veya daha fazla istemciyle açılması gerekir.
