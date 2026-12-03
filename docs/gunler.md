# Günler

| Tag | Gün | O günün hali |
|---|---|---|
| `gun-1` | ERP Simulator | [tree/gun-1](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-1) |
| `gun-2` | Invoice Service'in ilk sürümü | [tree/gun-2](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-2) |
| `gun-3` | Güvenli Gönderim | [tree/gun-3](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-3) |
| `gun-4` | ERP'den Gelen Haberler | [tree/gun-4](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-4) |
| `gun-5` | Mutabakat | [tree/gun-5](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-5) |
| `gun-6` | Operasyon Ekranı | [tree/gun-6](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-6) |
| `gun-7` | Operasyon ekranındaki eksikler | [tree/gun-7](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-7) |
| `gun-8` | Yoğun Dönem | [tree/gun-8](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-8) |
| `gun-9` | Gerçek Veritabanıyla Otomatik Testler | [tree/gun-9](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-9) |
| `gun-10` | Tekrar Denenen Faturaların Sırası | [tree/gun-10](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-10) |
| `gun-11` | Metrikler, Pano ve Alarm | [tree/gun-11](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-11) |
| `gun-12` | Bir Faturanın Yolculuğunu İzlemek | [tree/gun-12](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-12) |
| `gun-13` | İzlerin Örneklenmesi | [tree/gun-13](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-13) |
| `gun-14` | Collector'ı Yüke Karşı Korumak | [tree/gun-14](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-14) |
| `gun-15` | İzlemeyi Toparlamak | [tree/gun-15](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-15) |
| `gun-16` | Metrikleri İz Yükünden Ayırmak | [tree/gun-16](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-16) |
| `gun-17` | Kimlik Doğrulama, Keycloak ve API | [tree/gun-17](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-17) |
| `gun-18` | Operasyon Ekranına Giriş | [tree/gun-18](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-18) |
| `gun-19` | Kimlik Doğrulamanın Otomatik Testleri | [tree/gun-19](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-19) |
| `gun-20` | Güvenlik Gözden Geçirmesi | [tree/gun-20](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-20) |
| `gun-21` | Güvenlik Bulgularını Kapatmak | [tree/gun-21](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-21) |
| `gun-22` | İptal Faturası ve Sıra Garantisi | [tree/gun-22](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-22) |
| `gun-23` | İptal Faturası ve Sıra Garantisi (2/2) | [tree/gun-23](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-23) |
| `gun-24` | Felaket Senaryosu | [tree/gun-24](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-24) |
| `gun-25` | ERP Sürüm Değişikliği | [tree/gun-25](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-25) |
| `gun-26` | [Kaos Otomasyonu](#gün-26--kaos-otomasyonu) | [tree/gun-26](https://github.com/metinkaryagdi/reliable-invoice-delivery/tree/gun-26) |

## Gün 26 — Kaos Otomasyonu

Bugünün işi: bugüne kadar ayrı günlerde denenen arızaları yük altında, rastgele sırayla ve tek komutla çalıştırıp sonunda bütün
garantileri birlikte kontrol eden otomasyon. Dünden kalan iki konu.

- **Yeni sürümde farklı içerikle kayıtlı numara:** [ERP sürümü](invoice-service.md#erp-sürümü); mutabakatın `Alan Farkı` bulgusu tarihi de karşılaştırır ([Mutabakat](invoice-service.md#mutabakat)).
- **Kaos otomasyonu:** [Kaos otomasyonu](testler.md#kaos-otomasyonu).
- **Otomasyonun bulduğu hata:** ağ kopukken gönderilip vazgeçilen POST, ağ geri gelince ERP'ye geç ulaşıp ERP'de çift fatura açıyordu (Gün 3'ten beri yazılı çift kayıt sınırının bir hali); ERP bağlantısı artık zaman aşımında RST ile kapanıyor ([Outbox Worker](invoice-service.md#outbox-worker), "Çift kayıt").

Kontrol listesi: 1 [`manual-tests/gun26/1-farkli-icerik.ps1`](../manual-tests/gun26/1-farkli-icerik.ps1); 2 [`manual-tests/gun26/2-takili-neden.ps1`](../manual-tests/gun26/2-takili-neden.ps1); 3-5 `chaos/kaos.ps1`; 6 `chaos/kaos.ps1` ve [`manual-tests/gun26/3-gec-gelen-post.ps1`](../manual-tests/gun26/3-gec-gelen-post.ps1); 7 [Kaos otomasyonu](testler.md#kaos-otomasyonu); 8 [Testler](testler.md#testler).
