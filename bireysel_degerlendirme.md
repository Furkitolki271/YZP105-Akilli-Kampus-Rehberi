# Görev 4 – Bireysel Değerlendirme

**Grup:** Çift (hedef: Kütüphane, kapalı bağlantı: D – K)

## 1. Tabela tanıma işlemi için hangi makine öğrenmesi türü kullanılabilir?

**Denetimli öğrenme** kullanılabilir. Model, üzerinde doğru etiketi bulunan tabela fotoğraflarıyla eğitilir (örneğin "bu fotoğraf K"). Çıktı K, L, O gibi belirli sınıflardan biri olduğu için problem bir **çok sınıflı sınıflandırma** problemidir.

## 2. CNN ve aktarımlı öğrenme bu sistemde nasıl kullanılabilir?

**CNN**, görüntüdeki kenar, şekil ve harf gibi özellikleri katman katman öğrenir. Ziyaretçinin çektiği tabela fotoğrafı CNN'e verilir, model her sınıf için bir skor üretir.

**Aktarımlı öğrenmede** sıfırdan model eğitmek yerine, büyük bir görüntü veri setinde önceden eğitilmiş bir CNN (örneğin ResNet veya MobileNet) alınır. Son katmanı kampüsteki tabela sınıflarına göre değiştirilir ve az sayıda kampüs fotoğrafıyla yeniden eğitilir. Kampüste binlerce tabela fotoğrafı toplamak zor olduğu için bu yöntem veri ve zaman kazandırır.

## 3. ELIZA ile günümüzdeki büyük dil modelleri arasındaki temel fark nedir?

ELIZA (1966), kullanıcının cümlesinde anahtar kelime arayan ve elle yazılmış kalıplarla cevap veren **kural tabanlı** bir programdır. Veriden öğrenmez. Büyük dil modelleri ise çok büyük metin verilerinden **öğrenir** ve cevabı bağlama göre üretir.

Kampüs rehberinde ELIZA yalnızca önceden yazılmış kalıplara uyan sorulara cevap verebilirdi. Büyük dil modeli farklı şekilde sorulan soruları da yanıtlayabilir, fakat kaynakta olmayan bir bilgiyi uydurma riski vardır.

## 4. Kampüs rehberinde hangi durumlarda kural tabanlı sistemler tercih edilebilir?

Kuralın net olduğu ve hatanın kabul edilemeyeceği durumlarda tercih edilebilir:

- D – K gibi kapalı bir bağlantının rotadan çıkarılması
- Hedef belirtilmediğinde kullanıcıya soru sorulması
- Haritada olmayan bir yer istendiğinde "haritada yok" denmesi
- Güven skoru %80'in altındaki tahminlerin insana gönderilmesi
- Acil durumlarda sabit yönlendirme yapılması

En kısa rota da dil modeline bırakılmadan BFS ile kesin olarak hesaplanabilir.

## 5. Yapay zekânın yanlış yönlendirme yapması nasıl önlenebilir?

- Rota, dil modeli yerine güncel harita üzerinde BFS ile hesaplanmalıdır.
- Önerilen her adımın haritada gerçekten bulunduğu ve açık olduğu kontrol edilmelidir.
- Prompta "yalnızca verilen haritayı kullan" kısıtı eklenmelidir.
- Bilgi eksikse sistem tahmin yürütmemeli, soru sormalıdır.
- Düşük güvenli tahminler insana gönderilmeli, yüksek güvenli olanlar da ara sıra kontrol edilmelidir. Görev 2'deki Örnek 2, %84 güvene rağmen yanlıştır.
- Kapalı yollar düzenli güncellenmeli ve kullanıcıların hata bildirebileceği bir yol bulunmalıdır.

## 6. Kullanıcıların kişisel verilerini korumak için hangi önlemler alınmalıdır?

- Yalnızca gerekli veri alınmalıdır. Rota için başlangıç ve hedef yeterlidir; isim veya öğrenci numarası istenmemelidir.
- Kullanıcıya hangi verinin neden işlendiği açıklanmalı, gereken durumlarda açık rızası alınmalıdır (KVKK).
- Tabela fotoğraflarındaki yüzler ve plakalar bulanıklaştırılmalı, fotoğraflar işlem bitince silinmelidir.
- Konum geçmişi gereksiz yere saklanmamalıdır.
- Veriler şifrelenmeli ve yalnızca yetkili kişiler erişebilmelidir.
- Dışarıdan bir yapay zekâ hizmeti kullanılıyorsa kişisel veriler bu hizmete gönderilmemelidir.

## 7. Gerçekleştirdiğim deneylerde karşılaştığım en önemli hata nedir?

En önemli hata, basit promptun 2. testinde görüldü. Kullanıcı nereye gideceğini bilmediğini söylediği hâlde yapay zekâ, soru sormadan önce "Girişteyseniz önce Danışma’ya gidin" diyerek yönlendirme yaptı ve üç farklı nokta için daha rota sıraladı. Gerekli bilgileri ancak yanıtın sonunda istedi.

Gerçek kampüste bu durum ziyaretçinin gereksiz yere yanlış noktaya gitmesine neden olabilir. İkinci prompt rota vermeyi engelledi ama yalnızca hedefin adını sordu. Üçüncü promptta kullanıcının ne yapmak istediği ve nerede olduğu soruldu, böylece sorun giderildi. Bundan, eksik bilgi durumunda ne yapılacağının prompta açıkça yazılması gerektiğini öğrendim.

## 8. Sistem hangi durumlarda insan kontrolüne ihtiyaç duyar?

- Tabela tahmininin güven skoru %80'in altındaysa (Görev 2'de Örnek 4 ve Örnek 6)
- Tabela tahmini, haritayla veya kullanıcının bulunduğu yerle çelişiyorsa
- Kullanıcı birkaç soruya rağmen hedefini netleştiremiyorsa
- Hedef haritada yoksa veya kapalı yollar yüzünden hedefe hiç rota kalmamışsa
- Acil durum, sağlık sorunu veya erişilebilirlik ihtiyacı varsa
- Kullanıcılar aynı rota için hata bildiriyorsa

Bu durumlarda kullanıcı Danışma'daki bir görevliye yönlendirilmelidir.
