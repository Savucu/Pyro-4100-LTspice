# Pyro 4100 | LTspice

Dört kablolu soğuk ürün sensörü için LTspice devresi. Sensörün beyaz çıkışı 3 V’tan 1,5 V’a düştüğünde kart, PLC girişine yaklaşık 24 V verir. Potansiyometre, 2,5 V’luk yeşil referanstan elde edilen karşılaştırma eşiğini ayarlar.

**[LTspice paketini indir](https://github.com/Savucu/Pyro-4100-LTspice/raw/refs/heads/main/Pyro_4100_LTspice.zip)** · [Ana şema](Pyro_4100.asc) · [Kısa darbe testi](Pyro_Darbe.asc)

## Çalıştırma

1. ZIP dosyasını bir klasöre çıkar. Her `.asc` dosyasının yanında aynı adlı `.plt` dosyası kalsın.
2. LTspice’ta `Pyro_4100.asc` dosyasını aç ve **Run** düğmesine bas. Ana şema tek başına da çalışır. Grafiklerin otomatik açılmasını `.plt` dosyası sağlar.
3. Şemadaki **05 AYAR** bölümünde `.param POT=5k` satırına sağ tıkla. Örneğin 7,5 kΩ için `POT=7.5k` yaz. Simülasyonu yeniden çalıştır.
4. İki testin 11 farklı ayarını karşılaştırmak için indirdiğin `Sonuclar.html` dosyasını tarayıcıda aç. Kayıtları incelemek için internet bağlantısı gerekmez.

LTspice 26.2.1 ile test edildi. Özel sembol veya ek model kütüphanesi gerekmez.

## Bağlantılar

| Pin | Kablo veya işlev | Gerilim |
| --- | --- | --- |
| J2-1 | Kırmızı · sensör beslemesi | 11,3 V |
| J2-2 | Beyaz · ham ölçüm | Normalde 3 V, soğukta 1,5 V |
| J2-3 | Yeşil · referans | 2,5 V |
| J2-4 | Siyah · ortak GND | 0 V |
| J1-4 | Kart beslemesi | 24 V |
| J1-3 | PLC çıkışı · `Cold_Signal` | Pasifken yaklaşık 0 V, aktifken yaklaşık 24 V |
| J1-5 | Ortak GND | 0 V |

## İki simülasyon

**Soğuk ürün** — `Pyro_4100.asc` içinde beyaz hat 50 ms’de düşmeye, 170 ms’de tekrar yükselmeye başlar. Her geçiş 1 ms sürer. 5 kΩ RV1 ve 10 kΩ yükle TP1 açılma eşiği 2,238 V, kapanma eşiği 2,324 V’tur. J1-3 yaklaşık 0 V → 23,68 V → 0 V geçişi yapar.

**Kısa darbeler** — `Pyro_Darbe.asc` beyaz hatta 2, 5, 7, 10 ve 15 ms süren düşüşler uygular. Başlangıç ayarında yalnızca 10 ve 15 ms’lik darbeler çıkışı etkinleştirir. 7 ms’lik denemede filtrelenmiş gerilim eşikten yalnızca yaklaşık 1 mV yukarıda kalır. Gerçek kartta bileşen toleransları bu sonucu değiştirebilir.

| Parametre | İşlev |
| --- | --- |
| `SW1=1` | RV1 seçili. `POT` etkin direnci 0–10 kΩ arasında ayarlar. |
| `SW1=0` | Sabit R10 seçili, 7,87 kΩ. |
| `Cf=1u` | C8 filtre kondansatörü, 1 µF. |
| `RL=10k` | PLC girişini temsil eden 10 kΩ test yükü. |
| `RB=1k` | R6 baz direnci, 1 kΩ. |

## Model sınırları

Sensör, regülatör ve LM358 için yaklaşık modeller kullanıldı. Simülasyon kararlı beslemeden başlar. Darbe testi, gerçek kompresör duruşundaki yanlış tetiklemenin nedenini belirlemez. Başlangıç ayarında R6 üzerindeki güç yaklaşık 0,52 W’tır. Gerçek kartta direncin güç ve sıcaklık sınırlarını kontrol et.

[Şemanın düz metin kopyası](Pyro_4100_sema.txt) da kullanılabilir. İçeriği `Pyro_4100.asc` adıyla UTF-8 biçiminde kaydet. Bu kopyada açıklamalar için yalnızca ASCII karakterleri kullanılır.
