# Operasyon Ekranı

React + TypeScript (Vite), nginx ile sunulur. Tarayıcı doğrudan Invoice Service'in API'sine gider; adres derlemede
`VITE_API_URL` ile verilir (`docker-compose.yml`, varsayılan `http://localhost:5090`). Keycloak'ın adresi de derlemede
`VITE_KEYCLOAK_URL` ile verilir (varsayılan `http://localhost:8080`). Ekrandaki bütün metinler [`src/tr.ts`](../operations-ui/src/tr.ts)'dedir.

| Sayfa | İçerik |
|---|---|
| Özet | Her durumdaki fatura sayısı, takılı fatura sayısı (kart listeyi Takılı süzgeciyle açar), ERP'ye gönderim kuyruğu (kuyrukta bekleyen, en eski bekleme, son 1 dakikada gönderilen), son mutabakat çalışmasının durumu ve bulgu sayıları |
| Fatura Listesi | Durum süzgeci (yedi durum ve Takılı; takılı faturada durumun yanında "Takılı · süre" rozeti, takipteyse "Takipte: ad"), numarayla arama, sayfalama (20/50/100). Kolonlar: fatura no, müşteri kodu, tutar, durum, iptal satırının durumu (İptal), deneme sayısı (toplam), son hata, son güncelleme, detay bağlantısı. Başarısız faturalar seçilip (en fazla 100) toplu yeniden gönderilir; sonuçta kaçının kuyruğa alındığı, kaçının alınamadığı ve nedeni görünür |
| Fatura Detayı | "Faturayı İptal Et" düğmesi (Reddedildi, İptal Edildi ve bekleyen ya da tamamlanmış iptalde kapalı; başarısız iptalde "İptali Yeniden Dene"), iptal bölümü (durum, deneme, son hata, zamanlar), fatura bilgileri (mutabakatın ERP'ye son sorusu ve cevabı dahil), `erp_outbox` kaydı, gelen bütün haberler, faturanın mutabakat bulguları, müdahaleler (kim, ne, sonuç); Başarısız faturada "Yeniden Gönder"; takılı faturada "Takibe Al" (not ile) / "Takibi Kapat", açık takip ve takip geçmişi |
| Mutabakat | Sayfalı çalışma listesi (20'şer, başlatan dahil), seçili çalışmanın bulguları (Raporlanan ve Düzeltilen ayrı), "Mutabakatı Şimdi Çalıştır" |

- **Giriş:** ekran açılınca giriş yapılmamışsa Keycloak'ın giriş sayfasına gider (client `operasyon-ekrani`, Authorization Code +
  PKCE `S256`, kütüphane `keycloak-js`), girişten sonra açılan sayfaya döner. Giriş bitmeden hiçbir sayfa çizilmez.
- **Token** yalnızca bellekte tutulur, `localStorage`'a ya da `sessionStorage`'a yazılmaz; her istek `Authorization: Bearer` ile gider.
  Sayfa yenilenince token gider; Keycloak'ta oturum açıksa şifre sorulmadan yenisi alınır. Kütüphane giriş yönlendirmesi sırasında
  tek kullanımlık değerleri (state, nonce, PKCE verifier) `localStorage`'a yazar (`kc-callback-*`); tamamlanan girişte siler,
  tamamlanmayanınki bir saat sonra silinir.
- **Yenileme:** her istekten önce token'ın 30 sn'den az ömrü kaldıysa Keycloak'tan yenisi alınır (5 dakikalık token yaklaşık 4,5
  dakikada bir yenilenir); kullanıcı çalıştıkça oturum kesilmez.
- **İşlemsizlik:** kullanıcı 15 dakika hiçbir işlem yapmazsa (tıklama, tuş, kaydırma) oturum kapanır ve giriş sayfası açılır; ekranın
  kendi yenilemeleri işlem sayılmaz. Süre dolmadan bir dakika önce "Uzun süredir işlem yapılmadı; oturumunuz N saniye içinde
  kapanacak." uyarısı ve "Oturumu uzat" butonu çıkar. Süre [`src/config.ts`](../operations-ui/src/config.ts)'teki `idleTimeoutMinutes`'tır
  (en az 2), değiştirince ekran yeniden derlenir.
- **Üst çubuk:** sağ üstte token'daki kullanıcı adı ve "Çıkış". Çıkış ekrandaki verileri bellekten siler ve Keycloak'taki oturumu
  kapatır; sonra giriş sayfası açılır, geri tuşu ve yenileme yeniden giriş yapmadan veri göstermez.
- **Rol:** `fatura-operatoru` bütün butonları görür. `fatura-izleyici` verileri görür, müdahale butonlarını görmez (Yeniden Gönder, Faturayı İptal Et,
  Takibe Al / Takibi Kapat, toplu seçim ve toplu yeniden gönderme, Mutabakatı Şimdi Çalıştır). İkisi de yoksa yalnızca "Yetkiniz yok"
  sayfası açılır. Butonları gizlemek ekranın davranışıdır; aynı kurallar serviste de uygulanır (izleyicinin müdahale isteği `403`).
- **Keycloak'a ulaşılamazsa** ekran açılmaz, "Giriş servisine (Keycloak, http://localhost:8080) ulaşılamıyor. Ekran giriş
  yapılmadan açılmaz; Keycloak çalışınca sayfayı yenileyin." mesajı görünür; tarayıcı Keycloak'ın adresine yönlendirilmez (yönlendirilseydi tarayıcının hata sayfası çıkardı). Token yenilenirken ulaşılamazsa istek gönderilmez ve
  mesaj nedeni Keycloak olarak söyler.
- Her sayfa 10 saniyede bir kendiliğinden yenilenir ve son yenileme zamanını yazar.
- Invoice Service'e ulaşılamazsa sayfa çökmez: "Fatura Servisi'ne ulaşılamıyor" mesajı gösterilir; daha önce veri geldiyse son
  bilinen veri uyarıyla kalır. Servis açılınca bir sonraki yenilemede kendiliğinden toparlanır.
- Reddedilen müdahalede (fatura bu arada başkası tarafından yeniden gönderildiyse, mutabakat zaten çalışıyorsa) servisin `code`
  alanına göre ne olduğunu anlatan Türkçe mesaj gösterilir.

Geliştirme: `npm install --prefix operations-ui`, `npm run dev --prefix operations-ui` (http://localhost:5100);
testler `npm test --prefix operations-ui`.
