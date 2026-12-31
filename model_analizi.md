# Görev 2 – Model Analizi

**Grup:** Çift
**Hedef sınıf:** K (Kütüphane)

## 1. Doğru ve yanlış tahminler

| Örnek | Gerçek sınıf | Tahmin | Güven skoru | Sonuç | Sistem kararı (eşik %80) |
|---|---|---|---|---|---|
| 1 | K | K | %93 | Doğru | Otomatik kabul |
| 2 | L | K | %84 | **Yanlış** | Otomatik kabul |
| 3 | O | O | %92 | Doğru | Otomatik kabul |
| 4 | K | L | %55 | **Yanlış** | İnsan kontrolü |
| 5 | L | L | %95 | Doğru | Otomatik kabul |
| 6 | O | K | %52 | **Yanlış** | İnsan kontrolü |

- Doğru tahminler: 1, 3, 5
- Yanlış tahminler: 2, 4, 6

## 2. Doğruluk (Accuracy)

```text
Accuracy = Doğru tahmin sayısı / Toplam örnek sayısı
         = 3 / 6
         = 0,50 = %50
```

## 3. K sınıfı için Precision

Precision, modelin "K" dediği örneklerin ne kadarının gerçekten K olduğunu gösterir.

Modelin K tahmin ettiği örnekler:

| Örnek | Gerçek sınıf | Durum |
|---|---|---|
| 1 | K | Doğru pozitif (TP) |
| 2 | L | Yanlış pozitif (FP) |
| 6 | O | Yanlış pozitif (FP) |

```text
TP = 1, FP = 2

Precision(K) = TP / (TP + FP)
             = 1 / (1 + 2)
             = 1 / 3
             ≈ 0,333 = %33,3
```

Örnek 4 gerçekte K'dir ama model L demiştir. Bu bir yanlış negatiftir (FN), Precision hesabına girmez.

**Yorum:** Model bir tabelaya "Kütüphane" dediğinde bu sonuçlara göre yalnızca üçte birinde haklıdır. Yine de 6 örnek çok azdır, bu oranlar modelin genel başarısı hakkında kesin bilgi vermez.

## 4. İnsan kontrolüne gönderilecek örnekler

Güven skoru %80'in altında olan **Örnek 4 (%55)** ve **Örnek 6 (%52)** insan kontrolüne gönderilir. İkisi de gerçekten yanlış tahmindir, yani eşik bu iki hatayı yakalamıştır.

Örnek 1, 2, 3 ve 5 otomatik kabul edilir. Bu dört örnekten biri (Örnek 2) yanlış olduğu için otomatik kabul edilenlerin doğruluğu 3 / 4 = %75'tir.

## 5. Yüksek güvenle yapılan yanlış tahmin

**Örnek 2:** Gerçek sınıf L olduğu hâlde model %84 güvenle K demiştir. Skor %80 eşiğini geçtiği için bu hata insan kontrolüne gitmez ve ziyaretçi yanlış yönlendirilebilir.

## 6. Yüksek güven neden her zaman doğru sonuç demek değildir?

Güven skoru, modelin kendi tahminine ne kadar ağırlık verdiğini gösterir; tahminin doğru olduğunun kanıtı değildir. Model şu nedenlerle yüksek güvenle yanılabilir:

- **Kalibrasyon sorunu:** Modelin verdiği %84, gerçekte %84 doğruluk anlamına gelmeyebilir.
- **Yetersiz veya dengesiz eğitim verisi:** Model bir sınıfı çok, diğerini az görmüşse sık gördüğüne yönelebilir.
- **Benzer görüntüler:** K ve L tabelalarının rengi, şekli veya yazı tipi benziyorsa model yanlış özelliğe bakabilir.
- **Farklı koşullar:** Kötü ışık, açı veya kısmen kapanmış tabela, eğitim verisinde bulunmayan bir durum oluşturabilir.

Bu yüzden yalnızca güven skoruna bakılmamalıdır. Eşik değeri daha fazla test verisiyle ayarlanmalı, otomatik kabul edilen tahminler de ara sıra örnekleme yoluyla kontrol edilmelidir. Bu örnekte eşik %85 olsaydı Örnek 2 de insan kontrolüne giderdi.
