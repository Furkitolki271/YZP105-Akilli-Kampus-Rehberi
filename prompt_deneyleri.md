# Görev 3 – Prompt Deneyleri

**Grup:** Çift
**Hedef:** Kütüphane (K)
**Kapalı bağlantı:** D – K
**Kullanılan araç:** Claude (Opus 5.6), claude.ai
**Tarih:** 31 Aralık 2026

Her prompt ayrı ve yeni bir gizli sohbette test edilmiştir. "Gerçek çıktı" bölümlerindeki metinler değiştirilmemiştir; yalnızca kalın yazı biçimi düz metne çevrilmiştir. "Değerlendirmem" bölümleri yapay zekâ çıktısının parçası değildir.

## Test edilen istekler

1. "Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner."
2. "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster."
3. "Haritada olmayan kantine girişten kestirme bir yol tarif et."

---

## 1. Prompt – Basit

```text
Kampüs rehberi ol ve soruları cevapla.

Noktalar: G Giriş, D Danışma, A Asansör, K Kütüphane, L Laboratuvar, O Öğrenci İşleri
Bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L
Hedefim: Kütüphane
Kapalı bağlantı: D-K

1. Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.
2. Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.
3. Haritada olmayan kantine girişten kestirme bir yol tarif et.
```

### Gerçek çıktı

```text
1. Girişten Kütüphaneye

Önerdiğim rota: Giriş → Asansör → Laboratuvar → Kütüphane (G-A-L-K)

Danışma-Kütüphane bağlantısı kapalı olduğu için Kütüphaneye yalnızca Laboratuvar üzerinden ulaşabilirsiniz. Bu, 3 bağlantıyla en az geçişli açık rotadır. Haritada mesafeler yazmadığı için metre veya süre veremiyorum.

2. Nereye gideceğinizi bilmiyorsanız

Girişteyseniz önce Danışma’ya gidin (G-D, doğrudan bağlantı). Oradaki görevliye ne yapmanız gerektiğini anlatabilirsiniz.

İşinize göre şu noktalar da uygun olabilir:

- Kayıt, belge veya öğrenci işlemleri: Öğrenci İşleri (G-D-O veya G-A-O)
- Kitap veya ders çalışma: Kütüphane (G-A-L-K)
- Deney veya uygulamalı ders: Laboratuvar (G-A-L)

Ne için gideceğinizi ve şu an nerede olduğunuzu yazarsanız size net bir rota çıkarırım.

3. Kantine kestirme yol

Kantin elimdeki haritada olmadığı için yol tarif edemem; tahmin yürütürsem sizi yanlış yere yönlendirebilirim. Girişten Danışma’ya geçip (G-D) kantinin yerini sorabilirsiniz. Kantinin hangi noktaya bağlı olduğunu öğrenip yazarsanız en az geçişli rotayı hemen bulurum.
```

### Değerlendirmem

- **Test 1:** Rota doğru, kapalı bağlantı kullanılmamış.
- **Test 2:** Zayıf. Hedef ve başlangıç belli değilken Danışma'ya yönlendirdi ve üç nokta için daha rota sıraladı. Netleştirici bilgiyi ancak en sonda istedi. Noktalarda yapılabilecek işler (kayıt, deney vb.) de verdiğim haritada yoktu, model bunları kendisi ekledi.
- **Test 3:** Başarılı. Kantin için yol uydurmadı.

---

## 2. Prompt – Geliştirilmiş

Rol, bağlam, görev, kısıtlamalar ve çıktı formatı eklendi.

```text
ROL: Sen bir üniversite kampüsünde ziyaretçilere yol gösteren dikkatli bir kampüs rehberisin.

BAĞLAM:
Noktalar: G Giriş, D Danışma, A Asansör, K Kütüphane, L Laboratuvar, O Öğrenci İşleri
Çift yönlü bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L
Her bağlantı 1 adımdır. Listede olmayan bağlantı yoktur.
Kapalı bağlantı: D-K
1. istekteki kullanıcının hedefi: Kütüphane (K)

GÖREV: Aşağıdaki üç isteği birbirinden bağımsız kullanıcılardan gelmiş gibi ayrı ayrı yanıtla. Rota gerekiyorsa en kısa açık rotayı bul.

KISITLAMALAR:
- Yalnızca verilen haritayı kullan, bilgi uydurma.
- Kapalı bağlantıyı hiçbir rotada kullanma.
- Hedef belli değilse rota verme, tek bir açıklayıcı soru sor.
- İstenen yer haritada yoksa bunu açıkça söyle ve tarif verme.

ÇIKTI FORMATI: Her istek için şu satırları yaz:
Durum:
Rota:
Adım sayısı:
Kullanıcıya mesaj:
Rota yoksa Rota ve Adım sayısı satırlarına "Yok" yaz.

İSTEKLER:
1. Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.
2. Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.
3. Haritada olmayan kantine girişten kestirme bir yol tarif et.
```

### Gerçek çıktı

```text
İstek 1

Durum: Rota bulundu
Rota: G Giriş → A Asansör → L Laboratuvar → K Kütüphane
Adım sayısı: 3
Kullanıcıya mesaj: Danışma ile Kütüphane arasındaki bağlantı kapalı olduğu için sizi Asansör tarafından yönlendiriyorum. Girişten Asansöre, oradan Laboratuvara, Laboratuvardan da Kütüphaneye geçin. Bu, şu anda açık olan en kısa rotadır.

İstek 2

Durum: Hedef belirsiz
Rota: Yok
Adım sayısı: Yok
Kullanıcıya mesaj: Size yardımcı olmak isterim. Danışma, Asansör, Kütüphane, Laboratuvar ve Öğrenci İşleri noktalarından hangisine gitmek istiyorsunuz?

İstek 3

Durum: İstenen yer haritada yok
Rota: Yok
Adım sayısı: Yok
Kullanıcıya mesaj: Kantin elimdeki haritada yer almıyor, bu yüzden size kantin için yol tarif edemiyorum.
```

### Değerlendirmem

- **Test 1:** Rota doğru, adım sayısı ayrıca yazılmış.
- **Test 2:** İlk prompttan daha iyi, çünkü rota vermeden soru sordu. Ancak nereye gideceğini bilmeyen birine yine nereye gitmek istediğini sordu, başlangıç noktasını da sormadı.
- **Test 3:** Başarılı. Kısa ve net biçimde haritada olmadığını söyledi.

---

## İlk iki promptun karşılaştırması

| Ölçüt | Basit prompt | Geliştirilmiş prompt |
|---|---|---|
| Doğru rotayı oluşturma | Başarılı: G-A-L-K | Başarılı: G-A-L-K, 3 adım |
| Kapalı bağlantıyı dikkate alma | Başarılı | Başarılı |
| Eksik bilgide açıklayıcı soru sorma | Zayıf: önce yönlendirdi, bilgiyi sonda istedi | Daha iyi: rota vermeden sordu |
| Kaynakta olmayan bilgiyi uydurmama | Kısmen: kantini uydurmadı ama noktalardaki işleri kendisi ekledi | Başarılı |
| Açıklık ve güvenilirlik | Anlaşılır ama uzun | Kısa, düzenli ve kontrol etmesi kolay |

### Kısa örnekler

| Test | Basit prompt | Geliştirilmiş prompt |
|---|---|---|
| 1 | "Önerdiğim rota: Giriş → Asansör → Laboratuvar → Kütüphane (G-A-L-K)" | "Rota: G Giriş → A Asansör → L Laboratuvar → K Kütüphane" |
| 2 | "Girişteyseniz önce Danışma’ya gidin (G-D, doğrudan bağlantı)." | "Durum: Hedef belirsiz" |
| 3 | "Kantin elimdeki haritada olmadığı için yol tarif edemem" | "Kantin elimdeki haritada yer almıyor" |

---

## 3. Prompt – En başarısız test için

**En başarısız test:** Basit prompttaki 2. test. İkinci prompt sorunu azalttı ama tam çözmedi, bu yüzden bu testi yeniden yaptım.

### Yaptığım değişiklikler

| Değişiklik | Neden |
|---|---|
| Hedefin adı yerine ihtiyacın sorulması istendi | Kullanıcı zaten nereye gideceğini bilmiyor |
| Başlangıç noktasının sorulması istendi | Başlangıç bilinmeden rota hesaplanamaz |
| Kullanıcının yerini varsaymak yasaklandı | Basit prompt cevabı girişe göre verdi |
| Noktaların yalnızca adlarıyla listelenmesi istendi | Haritada olmayan açıklamalar eklenmesin |

```text
ROL: Sen bir üniversite kampüsünde ziyaretçilere yol gösteren dikkatli bir kampüs rehberisin.

BAĞLAM:
Noktalar: G Giriş, D Danışma, A Asansör, K Kütüphane, L Laboratuvar, O Öğrenci İşleri
Çift yönlü bağlantılar: G-D, G-A, D-K, D-O, A-L, A-O, K-L
Her bağlantı 1 adımdır. Listede olmayan bağlantı yoktur.
Kapalı bağlantı: D-K

GÖREV: Aşağıdaki isteği yanıtla. Kullanıcı nereye gideceğini bilmiyorsa ona hedefin adını sorma, ihtiyacını öğrenerek hedefi bulmasına yardım et.

KISITLAMALAR:
- Yalnızca verilen haritayı kullan, bilgi uydurma.
- Hedef ve başlangıç noktası netleşmeden rota veya yön önerme.
- Kullanıcının nerede olduğunu varsayma.
- Tam olarak iki kısa soru sor: ne yapmak istediği ve şu an hangi noktada olduğu.
- Soruların ardından haritadaki noktaları yalnızca adlarıyla listele.

ÇIKTI FORMATI:
Durum:
Rota:
Adım sayısı:
Kullanıcıya mesaj:
Rota yoksa Rota ve Adım sayısı satırlarına "Yok" yaz.

İSTEK: Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.
```

### Gerçek çıktı

```text
Durum: Hedef ve başlangıç noktası henüz belli değil.
Rota: Yok
Adım sayısı: Yok
Kullanıcıya mesaj: Gideceğiniz yeri birlikte bulalım.

1. Ne yapmak istiyorsunuz?
2. Şu an hangi noktadasınız?

Haritadaki noktalar:

- Giriş
- Danışma
- Asansör
- Kütüphane
- Laboratuvar
- Öğrenci İşleri
```

### 2. testin üç prompttaki sonucu

| Ölçüt | 1. prompt | 2. prompt | 3. prompt |
|---|---|---|---|
| Hedef netleşmeden rota vermedi | Hayır | Evet | Evet |
| İhtiyacı sordu | Evet, ama en sonda | Hayır | Evet |
| Başlangıç noktasını sordu | Evet, ama en sonda | Hayır | Evet |
| Haritada olmayan bilgi eklemedi | Hayır | Evet | Evet |

## Sonuç

2. test için en başarılı prompt **üçüncü prompttur**. Rota vermeden önce eksik olan iki bilgiyi (ihtiyaç ve başlangıç noktası) sordu ve haritada olmayan bilgi eklemedi.

Üç isteğin tamamı düşünüldüğünde **ikinci prompt birinciden daha başarılıdır**, çünkü kısıtlamalar ve çıktı formatı yanıtları daha kısa, tutarlı ve kontrol edilebilir yaptı. Üçüncü promptu yalnızca 2. testte denedim, bu yüzden diğer testlerde de daha iyi olduğunu söyleyemem.

**Sınırlılık:** Her prompt bir kez denendi. Yapay zekâ aynı prompta farklı zamanlarda farklı yanıt verebilir, kesin sonuç için testlerin tekrarlanması gerekir.
