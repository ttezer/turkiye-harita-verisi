# İl mahalle verisi yayın akışı

Bu repo için yeni il verisi çalışmasında aşağıdaki sırayı uygula. Bu kurallar il bazlı yayın isteğinde varsayılandır.

## 1. Başlangıç ve kaynak

- Önce `git status` ve ilgili il dosyalarını incele. Kullanıcının mevcut değişikliklerine, `.DS_Store` dosyalarına ve `exports/` altındaki QC/KMZ çıktılara dokunma.
- Kullanıcının işaret ettiği dosyayı kaynak kabul et. Kaynak adını ve lisans/izin bilgisini manifestte koru; geometri uydurma veya belirsiz mahalleyi otomatik eşleştirme.
- Kanonik il verisini `source/mahalle-manual/<plaka>-<il>/raw/` altında tut. Mahalle, köy ve özel alanları kendi türleriyle ayır; OSB poligonu varsa `type: "osb"` olarak ayrı tut ve haritada farklı göster. OSB'yi mülki idare mahalle/köy sayımına katma.

## 2. Yayın öncesi QC

- Mülki İdare listesini temel referans al; mahalle adı, ilçe ve mahalle ID eşleşmelerini ilçe bazında karşılaştır.
- Aynı ilçe içinde aynı ad, çakışan/özdeş geometri, boş geometri, çok parçalı geometri, ilçe dışına taşma, eksik/fazla kayıt ve özel alanları kontrol et.
- Kullanıcının açıkça doğru ad olarak onayladığı varyantları uygula. Çözülemeyen veya çift kayda yol açan eşleşmeleri yayımlama; QC raporunda açıkça listele.
- Raporu önceki illerdeki standart QC biçiminde, ilçe ve il toplamlarını içerecek şekilde hazırla. QC raporu ve KMZ `exports/` altında kalır; kullanıcı açıkça istemedikçe commit'e girmez.

## 3. Yayına hazırlama

- Kanonik kaynak dosyalarını ve gerekli ilçe bazlı GeoJSON'ları üret.
- `source/yayinlanabilir/sources.json`, geometri raporu ve her iki geometri kapsam dosyasını güncelle.
- README'deki kapsama yüzdelerini ve ilçe sayılarını güncelle.
- Mahalle/köy kayıtlarıyla OSB gibi ek poligonları ayrı türlerde sakla. İndirme ve harita özelliklerinde ID, ad, ilçe ID/adı, il ID/adı ve kaynak bilgilerini koru.
- Yayın öncesi GeoJSON'ların parse edildiğini, geometri ve özellik sayılarının kaynakla tutarlı olduğunu, README yüzdelerini ve kalite durumunu kontrol et. Kullanıcının belirttiği özel terim listesini değişikliklerin tümünde taramadan commit hazırlama.

## 4. Commit ve yayın

- Önce değişiklik listesini kullanıcıya gösterilecek kadar dar tut; yalnızca bu ilin gerekli kaynak ve üretilmiş yayın dosyalarını stage et. QC raporu, KMZ, geçici dosya, `.DS_Store` veya ilgisiz değişiklikleri ekleme.
- Commit konusu repo geçmişindeki biçime uyar: `<İl> İli İlçe Mahalle Verisi Ekle` (ör. `Bilecik İli İlçe Mahalle Verisi Ekle`).
- Kullanıcı açıkça commit istemedikçe commit atma. Kullanıcı açıkça `push` demedikçe push yapma.
- Push istenirse push sonrasında canlı sayfada il ve ilçe filtrelerini aç; poligon sayısını, harita yükleme durumunu ve indirme özetini doğrula. Sorun varsa yayını tamamlanmış sayma.
