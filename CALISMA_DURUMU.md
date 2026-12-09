# Çalışma durumu — 6 Aralık 2026

## İstek ve mevcut durum

Kullanıcı önce projeyi çalıştırmayı, ardından rastgele sayıda ve açıdaki fotoğraf ile bir videodan otomatik model üretmeyi istedi. Sonraki hedef göz, kulak ve burnun daha gerçekçi olmasıydı. Kullanıcı son olarak şimdiye kadarki bütün çalışmanın kaydedilmesini istedi. Bu kayıt o noktadaki durumu korur; gerçekçilik hedefi kullanıcı tarafından henüz onaylanmadı ve kusursuz rekonstrüksiyon tamamlandı diye değerlendirilmemelidir.

Aktif uygulama `/Users/bartudonmez/Desktop/3dsimilasyon/burun3D` içindedir. Aynı üst klasördeki `3-modelleme` uygulamasına bu çalışmada değişiklik yapılmadı. Üst klasörde ve `burun3D` içinde Git deposu bulunmadığından Git commit'i oluşturulmadı. Kaynak kod zaten diske yazılmıştır; ayrıca bu notta belirtilen kontrol noktasında kaynak anlık görüntüsü vardır.

Yerel sunucu `http://127.0.0.1:8000` üzerinde çalışır. Son kontrol sırasında PID 76103 dinliyordu. Yeniden başlatma: `cd /Users/bartudonmez/Desktop/3dsimilasyon/burun3D` ve `bash run.sh`. Sunucu yalnız yerel arayüze bağlıdır.

## Yapılan değişiklikler

- Fotoğraf yükleme kodunun başlamasını engelleyen eksik Three.js dosyaları giderildi. README'nin belirttiği 0.187.0 sürümü resmi npm paketinden `frontend/vendor/three` altına alındı. Modül zinciri ve HTTP 200 yanıtları doğrulandı.
- Arayüz ham fotoğrafları `photos` listesinde tutar, tekrar seçilen aynı dosyayı ayıklar, önizleme ve kaldırma sağlar. Fotoğraflar sunucuya yinelenen `files` multipart alanlarıyla gider. Elle açı yerleştirme isteğe bağlı ayrıntı alanındadır; zorunlu üç açı kaldırıldı.
- `/api/jobs`, sırasız `files` girdisini sunucuda açılara ayırır; eski isimli açı alanları korunur. Aynı açıdaki aday seçiminde hata sayısı, açı uyumu ve keskinlik kullanılır. Sabit ön/sağ45/sol45 varlığı şart değildir. Kullanılabilir yüz verisi bulunmadığında açık hata verilir. Video, tercih edilen kare sayısının altında da kullanılabilir kare içeriyorsa işleme katılır. Video kullanım metaverisi buna göre tutarlı hale getirildi.
- Yalnız video ile üretimde boş fotoğraf listesi nedeniyle doku aşamasında oluşabilecek hata düzeltildi. Fotoğraf, fotoğraf+video ve yalnız video akışlarında daha önce GLB üretimi doğrulandı.
- Gözlerde farklı bakış/kırpma anlarının karışmasını azaltmak için her gözün ayrıntısı tutarlı tek görüntüden alınır. Yeterli görünürlük varsa iki göz ve burun için ortak ön fotoğraf tercih edilir.
- FaceXlib BiSeNet'in 19 sınıflı yüz ayrıştırıcısı eklendi. Kaynak dosyalar `third_party/face_parsing`, lisans ve kaynak/model özeti aynı klasördedir. Ağırlık `assets/mediapipe/parsing_bisenet.pth` dosyasıdır; indirme aracı güncellendi. Son sürüm resmi örnekteki RGB ImageNet ortalama/standart sapma normalizasyonunu kullanır. Önceki [-1,1] normalizasyonu yanlıştı ve düzeltildi.
- Kulak pikselleri semantik maskelerle ayrılır; yakın ve uzak görünen kulak piksellerinin yanak/saç yüzeyine ikinci kez boyanması engellenir. Kulak örneklemesi gözlenen kulak sınırlarına göre hizalanır. Çevrede 35 mm destekli yumuşak konum hizalaması yapılır; çevre dokuda ölçekleme yapılmaz. Göz ve burun bu kaydırmadan korunur.
- Kulağın fotoğrafta örttüğü yüzeylerde mevcut yerel LaMa modeliyle doku tamamlama kullanılabilir. Tamamlanan örneklerin ağırlığı 0,05'tir. Bu dokular doğrudan gözlenmiş yüzeyler değildir. Yöntem `meta.json → info.ear_texture_completion` altında belirtilir. Orijinal yüklemeler değiştirilmedi.
- Kulak konumu/boyutu için birden fazla yöndeki semantik sınır gözlemleriyle sınırlı bir aday hesaplanır. Ancak güvenilirlik eşiğini geçmeyen aday uygulanmaz. Kulak kökü ve kulak dışındaki geometri sabit kalır; üçgeni ters çeviren veya aşırı daraltan aday reddedilir. Son iki örnekte güvenilir olmayan büyük hareketler reddedildi.
- Mevcut eski modelde de bulunan bir burun uzunluğu sınır hatası saptandı: ikinci veri kümesinde +5 mm iki üçgeni ters çeviriyordu. Doğrusal alanın üçgen yönelim polinomunun ilk köküne göre güvenli aralık hesaplanır. Son ilk modelde -5/+5 mm, ikinci modelde -5/+4,5 mm aralığı geçerlidir. Milimetre kalibrasyonu değiştirilmedi. Son iki modelin metaverisi güncellendi; tarihsel oturumlar topluca değiştirilmedi.
- Model yüklenince görünüm düğmesi ön açıya eşitlenir. Yeni standart açıya geçerken önceki kamera animasyonu ve sönümlenen hareket temizlenir. Bunlar `frontend/js/main.js` ve `viewer.js` içindedir.

Başlıca dosyalar: `backend/app/main.py`, `pipeline/quality.py`, `pipeline/texture.py`, `pipeline/run.py`, yeni `pipeline/face_parse.py`, yeni `pipeline/ear_fit.py`, `nose/regions.py`, `frontend/js/main.js`, `api.js`, `upload.js`, `viewer.js`, `frontend/index.html`, `tools/download_models.py`, `tools/test_face_regions.py`, `tools/test_tool_ranges.py` ve README dosyaları.

## Son modeller ve veri eşlemesi

1. `sessions/kisi1/20261206_011641_674`: Kullanıcının son ekran görüntüsündeki sakallı kişi; `data/dev/kisi2` içindeki beş WhatsApp JPEG fotoğrafı ve bir MP4 video ile üretildi. Yerel bağlantı: http://127.0.0.1:8000/?session=kisi1%2F20261206_011641_674
2. `sessions/kisi2/20261206_011642_670`: Önceki ekran görüntüsündeki diğer kişi; `sessions/kisi1/20261206_000436_650/inputs` içindeki beş HEIC fotoğraf ve MOV video tekrar yüklendi. Yerel bağlantı: http://127.0.0.1:8000/?session=kisi2%2F20261206_011642_670

Slot isimleri gerçek kişi kimliği değildir; veriler test sırasında yukarıdaki slotlara yüklendi. İki oturum da GLB, doku, metaveri, pafta ve orijinal yüklemeleriyle proje içinde durur. Kontrol noktasındaki `models` dizininde bu iki oturumun tam kopyaları bulunur. Eski modeller ve kullanıcı yüklemeleri silinmedi.

Son ölçülen profil burun konturu hataları sırasıyla yaklaşık 1,277 ve 0,997 mm'dir. Bunlar tek başına genel gerçekçilik veya klinik doğruluk kanıtı değildir. VGGT ağırlıkları bu makinede yoktur; mevcut üretimde VGGT derinliği atlanır. Ölçek göz bebekleri arası yaklaşık 63 mm varsayımına dayanır.

## Test ve görsel kontrol kanıtları

İki veri kümesi uygulamanın in-app browser dosya seçicisinden beşer fotoğraf ve videolarıyla yüklendi; sadece API çağrısıyla sınırlı kalınmadı. Toplu yeniden üretim düğmesi de kullanıldı. Son modeller gerçek 3D modunda önden ve profillerden incelendi. Fotoğraf üstü mod, gerçek 3D model kontrolünün yerine kullanılmadı.

Kontrol noktası oluşturulurken yeniden çalıştırılan kontroller:

- `tools/test_face_regions.py`: geçti. Kırpımın özgün görüntü koordinatlarına dönüşü, normalizasyon, kulak eşlemesi, tek kulak gözleminde diğer kulağın kopyalanmaması, çok açılı geometri ve korunan bölgeler.
- `tools/test_tool_ranges.py`: geçti. Ara aralıkta katlanmayı da yakalayan kök hesabı ve katlanma olmayan alanın korunması.
- `tools/test_tools.py` son iki oturumda: ikisinde de `ARACLAR: TAMAM`. Her aracın uç değerlerinde kalibrasyon, üçgen yönelimi, simetri ve etki sınırları kontrol edildi.
- Python derleme ve değiştirilmiş JavaScript dosyalarının sözdizimi kontrolleri geçti.
- Gerçek Three.js OrbitControls ile Node denemesi, sağ/sol profil hedeflerini ve eski animasyon iptalini doğruladı. Sağ hedef x=-0,62, sol hedef x=+0,62; z yaklaşık 0 olarak korundu.
- İki GLB'nin başlık/sürüm/dosya boyu tutarlılığı ile PNG/PDF pafta varlığı doğrulandı. Arayüzde bir burun sürgüsünün +0,1 mm değişimi ve sıfırlanması da denendi.

Bu kontrol noktasındaki test günlükleri günceldir. `experiments` içindeki bazı eski günlükler bilerek başarısız veya reddedilen denemeleri içerir; bunlar güncel geçer testler olarak yorumlanmamalıdır.

## Reddedilen denemeler ve kalan işler

Tek kulak giriş noktasına göre büyük 3D kulak kaydırması, profil kamerasını yalnız az sayıdaki algılayıcı noktaya uydurma, yalnız kulak dokusunu kaydırıp çevresini sabit bırakma ve kulak/yüz UV boşluk doldurmasını tamamen ayırma denemeleri bazı ölçümleri iyileştirse de görsel olarak kötüleşti. Son akış bu yöntemlerin körlemesine uygulanmasına dayanmaz. Deneme betikleri ve karşılaştırmaları `experiments` altında saklıdır; bazıları geçici önbellek yollarına bağlıdır ve doğrudan çalıştırılmadan önce yolları gözden geçirilmelidir.

Gözlerdeki beyazlaşma ve büyük çift kulak görüntüsü önceki sürüme göre belirgin azaldı. Buna rağmen bütün kafa için fotogerçekçilik tamamlandı iddiası yoktur: saç/kafa arkası ve boyunda doku dikişleri, kulak çevresinde yerel doku gerilmesi veya yaklaşık alanlar kalabilir. Kullanıcı son çıktıyı henüz onaylamadı. Burun geometrisinde kanıtsız bir estetik şekil değişikliği yapılmadı; anatomiyi keyfi değiştirmekten kaçınıldı.

Son browser kontrolünde standart profil seçimiyle ekrandaki poz arasında zaman zaman uyuşmazlık görüldü. Model yüklemesinde seçili düğme ve animasyon temizliği düzeltildi; gerçek OrbitControls birim denemesi geçti. Ancak son temiz oturumda profil görüntüsü/tıklama davranışı için kapsamlı son görsel doğrulama tamamlanmadan kullanıcı kayıt istedi. Yeniden devam edilirse ilk iş bu durumu yeniden üretmek, animasyon veya kullanıcı etkileşimi etkisini ayırmak ve iki son modeli farklı açılarda tekrar incelemektir. Körlemesine yeni kamera veya geometri sabitleri eklenmemelidir.

Son in-app browser sekmesi 1, browser `iab`; URL ikinci model bağlantısıydı. Browser REPL hareketsizlikten sıfırlanabilir. Gerekirse dokümantasyonu yeniden alıp mevcut sekmeye bağlanılmalıdır. Test edilen upload yolunda dosya seçicisini görünür etiketin AX tıklamasıyla açmak ve sonra `filechooser.setFiles` kullanmak çalıştı. Erken bir uzun zaman aşımı başarısız denemesi de vardı.

## Kontrol noktası içeriği

`source_snapshot.tar.gz` uygulama kaynaklarını, arayüzü/Three.js dosyalarını, araçları, ilgili lisansları ve README'yi içerir. Sanal ortam ve büyük model ağırlıkları bu arşivde tekrar paketlenmedi; proje içindeki `.venv` ve `assets` yerlerinde korunur. `models` son iki tam oturumu, kökteki JPEG önizlemeler son modellerin altı açıdan görüntülerini, `.log` dosyaları güncel kontrolleri, `experiments` ise deneme geçmişini içerir. Bu bir işletim sistemi veya bağımlılık ortamı imajı değildir.

Kontrol noktası: `/Users/bartudonmez/Desktop/3dsimilasyon/burun3D/checkpoints/20261206_013701`
