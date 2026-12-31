# Görev 1 – Rota ve Karar Kuralları

**Grup:** Çift
**Başlangıç:** Giriş (G)
**Hedef:** Kütüphane (K)
**Kapalı bağlantı:** D – K

## 1. Kampüs haritası

| Nokta | Doğrudan bağlı olduğu noktalar |
|---|---|
| G (Giriş) | D, A |
| D (Danışma) | G, K, O |
| A (Asansör) | G, L, O |
| K (Kütüphane) | D, L |
| L (Laboratuvar) | A, K |
| O (Öğrenci İşleri) | D, A |

Bağlantılar çift yönlüdür ve her birinin maliyeti 1 adımdır.

## 2. En kısa rotalar

| Durum | En kısa rota | Adım sayısı |
|---|---|---|
| Tüm bağlantılar açık | G → D → K | **2** |
| D – K kapalı | G → A → L → K | **3** |

**Tüm bağlantılar açıkken:** G ile K arasında doğrudan bağlantı yoktur, bu yüzden 1 adımda ulaşılamaz. G → D → K rotası 2 adımdır ve en kısa rotadır.

**D – K kapalıyken:** K'ye yalnızca D ve L üzerinden girilebilir. D – K kapalı olduğu için tek giriş L'dir. L'ye de K dışında yalnızca A'dan ulaşılır. G → A → L 2 adım, L → K 1 adım olduğundan toplam 3 adımdır.

Kapalı bağlantı rotayı 3 − 2 = **1 adım** uzatmıştır.

## 3. BFS ve DFS karşılaştırması

| Özellik | BFS (Genişlik öncelikli) | DFS (Derinlik öncelikli) |
|---|---|---|
| Arama şekli | Önce yakın noktaları, katman katman gezer | Bir yolu sonuna kadar izler, sonra geri döner |
| Veri yapısı | Kuyruk (FIFO) | Yığın (LIFO) veya özyineleme |
| En kısa yol garantisi | Adım maliyetleri eşitse **var** | **Yok** |
| Bellek kullanımı | Genellikle daha fazla | Genellikle daha az |

### BFS'nin bu haritada çalışması

| Katman | Tüm bağlantılar açık | D – K kapalı |
|---|---|---|
| 0 | G | G |
| 1 | D, A | D, A |
| 2 | **K**, O, L | O, L |
| 3 | – | **K** |

### DFS'nin bu haritada çalışması

DFS'nin bulduğu yol, komşuların hangi sırayla gezildiğine bağlıdır. Tüm bağlantılar açıkken komşular alfabetik sırayla gezilirse DFS önce A'ya, oradan L'ye, oradan K'ye gider ve G → A → L → K yolunu (3 adım) bulur. Oysa en kısa yol 2 adımdır.

### Sonuç

Bu problem için **BFS daha uygundur**. Bütün bağlantıların maliyeti eşit (1 adım) olduğu için BFS'nin hedefe ilk ulaştığı yol en kısa yoldur. Harita yalnızca 6 noktadan oluştuğu için BFS'nin fazla bellek kullanması da sorun olmaz.

## 4. IF–THEN karar kuralları

**Kural 1 – Bağlantının kapalı olması**

```text
IF rota üzerindeki bir bağlantı kapalıysa
THEN o bağlantıyı haritadan çıkar, kalan bağlantılarla en kısa rotayı yeniden hesapla
     ve kullanıcıya yolun kapalı olduğunu bildirerek yeni rotayı öner.
```

**Kural 2 – Hedefin belirtilmemesi**

```text
IF kullanıcı hedefini belirtmemişse
THEN rota önerme; "Nereye gitmek istiyorsunuz?" diye sor
     ve haritadaki noktaları seçenek olarak göster.
```

## 5. Kuralların senaryomda çalışması

**Kural 1:** Kullanıcı girişten kütüphaneye gitmek ister. Sistem önce G → D → K rotasını bulur. D – K kapalı olduğu için kural devreye girer, bu bağlantı haritadan çıkarılır ve rota yeniden hesaplanır. Kullanıcıya "Danışma – Kütüphane bağlantısı kapalı. Giriş → Asansör → Laboratuvar → Kütüphane rotasını kullanın (3 adım)." yanıtı verilir.

**Kural 2:** Kullanıcı "Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum." der. Hedef belli olmadığı için sistem tahminde bulunmaz, hedefi sorar. Kullanıcı "Kütüphane" yanıtını verirse hedef K olur. Ardından Kural 1 kontrol edilir ve kapalı bağlantı nedeniyle 3 adımlık rota önerilir.
