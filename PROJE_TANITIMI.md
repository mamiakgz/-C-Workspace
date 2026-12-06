# [C] Workspace — Proje Tanıtımı

C dilinde (`.cpp` uzantılı dosyalarda, `stdio.h` tabanlı C stiliyle) yazılmış küçük algoritma ve programlama alıştırmalarından oluşan bir çalışma alanıdır. Her dosya tek başına derlenip çalıştırılabilen, tek amaçlı bir programdır. Değişken ve çıktı metinleri Türkçedir.

Konular: sayı teorisi (asal, OBEB, palindrom), diziler ve matrisler, sıralama, string işlemleri, özyineleme, olasılık ve basit bir otomasyon programı.

## Çalıştırma

```bash
g++ DosyaAdi.cpp -o program && ./program
```

> Not: `conio.h` kullanan dosyalar (`getch()`) Windows/Turbo C ortamı için yazılmıştır. Linux/macOS'ta derlemek için bu başlığı ve `getch()` çağrısını kaldırmak gerekir. `gets()` kullanan dosyalar modern derleyicilerde uyarı verir veya derlenmez.

## Çözülen Algoritmalar

### Sayı teorisi ve matematik

| Dosya | Algoritma |
|---|---|
| `AsalSayılar.cpp` | Girilen sayı kadar ilk asal sayıyı sırayla yazdırır |
| `AralıklıAsal.cpp` | İki sayı arasındaki asal sayıları listeler |
| `EnBüyükAsal.cpp` | Girilen sayıdan küçük en büyük asal sayıyı bulur |
| `OBEBBulma.cpp` | Öklid algoritmasıyla OBEB (en büyük ortak bölen) hesaplar |
| `Palindom.cpp` | Sayıyı basamak basamak ters çevirerek palindrom kontrolü yapar |
| `OrganizeSayilar.cpp` | Rakamların faktöriyelleri toplamı sayıya eşit mi diye bakar (3 basamaklı) |
| `CarpımDirenci.cpp` | 10–99 arası sayıların çarpım direncini (rakamları çarpa çarpa tek basamağa inme adımı) hesaplar |
| `UykucuSayi.cpp` | "Uykucu kesir" bulur: iki basamaklı a/b kesirlerinde ortak rakamı silince değer değişmeyen çiftler |
| `DecimalTOBinary.cpp` | Onluk sayıyı ikilik tabana çevirir, basamak değerlerini ve toplamı gösterir |
| `Logaritma.cpp` | 2 tabanında tamsayı logaritma (hangi iki üs arasında olduğunu) bulur |
| `ArtGeoHarmOrtalamai.cpp` | Aritmetik, geometrik ve harmonik ortalama hesaplar |
| `YaşlarAynıOlmaİhtimali.cpp` | Doğum günü paradoksu: n kişide en az iki kişinin doğum gününün aynı olma olasılığı |
| `RecursiveFib.cpp` | Özyinelemeli (recursive) Fibonacci |

### Diziler ve sıralama

| Dosya | Algoritma |
|---|---|
| `BobbleSort.cpp` | Kabarcık sıralaması (bubble sort) |
| `DiziToplam.cpp` | Dizi elemanları toplamı |
| `Toplamları20.cpp` | 20 elemanlı dizide toplamı 20 olan eleman çiftlerini bulur |
| `3311256_183311027.cpp` | Diziyi yerinde tersine çevirir (baştan-sondan eleman takası, pointer ile) |

### Matrisler

| Dosya | Algoritma |
|---|---|
| `CBDiziler.cpp` | Matriste en büyük elemanı ve konumunu (satır, sütun) bulur |
| `EsasKöşToplamı.cpp` | Kare matrisin esas köşegen toplamı |
| `MatrisTranspoze.cpp` | Kare matrisin transpozunu alır |
| `MatrisSimetriği.cpp` | Kare matrisin simetrik olup olmadığını kontrol eder |

### String işlemleri

| Dosya | Algoritma |
|---|---|
| `KelimeTersi.cpp` | Kelimeyi tersten yazar |
| `AlfabetikSıralı.cpp` | Kelimedeki harfleri alfabetik sıraya dizer |

### Diğer programlar

| Dosya | Açıklama |
|---|---|
| `OtoparkOtomasyonu.cpp` | Menü tabanlı otopark ücretlendirme: araç tipine (motosiklet, otomobil, minibüs, otobüs) ve kalış süresine göre ücret hesaplar, günlük kazanç ve araç sayılarını raporlar |
| `ZamanHesaplama.cpp` | `struct` ile iki zaman değerini (saat:dk:sn) toplar |
| `yıldızlandın.cpp` | Girilen n kadar satırlık ortalanmış yıldız üçgeni (piramit) çizer |
| `EksiGirileneKadar.cpp` | Negatif sayı girilene kadar döngüde sayı okur |

## Bilinen Eksikler

Bu bir öğrenme deposu olduğu için bazı dosyalarda bilinen hatalar vardır; örneğin:

- `OrganizeSayilar.cpp`: `tumToplam=...;N` satırında yazım hatası var, derlenmez.
- `ArtGeoHarmOrtalamai.cpp`: tamsayı bölme (`toplam/n`, `1/n`) ve başlangıç değerleri (`toplam=1`, `harmort=1.0`) yüzünden sonuçlar hatalı çıkar.
- `yıldızlandın.cpp`: `bos=n-1` ifadesi `n` okunmadan önce hesaplanır.
- `EksiGirileneKadar.cpp`: `entered` değişkeni başlatılmadan kullanılır.
- `ZamanHesaplama.cpp`: saniye taşması 60 yerine 100 üzerinden hesaplanır.
