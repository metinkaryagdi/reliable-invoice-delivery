# Teknik Detaylar

Bu klasördeki dokümanlar her uygulamanın davranışını, endpoint'lerini ve ayarlarını ayrıntılı olarak anlatır. Baştan sona okunması gerekmez;
bir konuya bakmak istediğinizde aşağıdaki listeden ilgili başlığa gidebilirsiniz.

- [Kurulum](#kurulum)
- [ERP Simulator](#erp-simulator): [endpoint'ler](#endpointler), [davranışlar](#davranışlar), [hız sınırı](#hız-sınırı), [webhook'lar](#webhooklar)
- [Invoice Service](#invoice-service): [veri](#veri), [endpoint'ler](#endpointler-1), [kimlik doğrulama](#kimlik-doğrulama), [Outbox Worker](#outbox-worker), [ERP webhook'ları](#erp-webhookları), [mutabakat](#mutabakat), [yedekleme](#yedekleme)
- [Operasyon Ekranı](#operasyon-ekranı)
- [İzleme](#i̇zleme): [metrikler](#metrikler), [alarmlar](#alarmlar), [trace'ler](#i̇zler)
- [Testler](#testler): [entegrasyon testleri](#entegrasyon-testleri), [yük testi](#yük-testi), [kaos otomasyonu](#kaos-otomasyonu)
- [Günler](#günler)

Ayrı dokümanlar:

- [ARCHITECTURE.md](ARCHITECTURE.md): kodun yapısı, katmanlar, port'lar, akışlar ve tasarım kararları
- [SECURITY-REVIEW.md](SECURITY-REVIEW.md): güvenlik bulguları, dereceleri ve nasıl kapatıldıkları
- [FELAKET-KITAPCIGI.md](FELAKET-KITAPCIGI.md): fatura veritabanı kaybedildiğinde operatörün adım adım yapacakları
- [ERP-GECIS.md](ERP-GECIS.md): ERP'nin v1 API'sinden v2'ye kademeli ve geri alınabilir geçiş
- [results/](results/): bu dokümanlardaki ölçümlerin komutları ve sonuçları
