# Medyum Kavgası

90'lar Türk özel televizyonu havasında, tarayıcıda çalışan komik bir tokat oyunu. Medyum geleceği görürken sen doğru anı kolla.

Karakterlerin ve kanalın hepsi uydurmadır.

## Çalıştırma

`index.html` dosyasını tarayıcıda aç. Kurulum ya da derleme yok; grafikler, sesler ve fontlar tek dosyanın içinde.

## Nasıl oynanır?

| Hareket | Telefon | Klavye |
| --- | --- | --- |
| Tokat at ("HİSSEDİYORUM!" deyince) | Sağa ya da sola kaydır | ← → |
| Kombo (kafası sallanırken) | Ters yöne kaydır | ← → |
| Tepsiyle engelle ("AURANA TOKAT!" deyince) | Yukarı kaydır | ↑ |
| Eğil | Aşağı kaydır | ↓ |

## Teknik

- Görüntü: Canvas 2D
- Ses ve müzik: Web Audio API ile anlık sentezleniyor, ses dosyası yok
- Rekor ve intro bilgisi tarayıcının `localStorage` alanında tutulur

## Fontlar

Baloo 2 ve Archivo, SIL Open Font License ile kullanılıyor. Lisans metinleri `licenses/` klasöründe.
