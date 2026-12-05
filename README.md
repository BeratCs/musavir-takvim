# musavir-takvim

Mali müşavir takip programının **merkezi vergi takvimi güncellemesi**.

Program her gün `v1/calendar.json` dosyasını buradan çeker. Dosyada beyanname son günleri, sirkülerle gelen süre uzatmaları ve resmi tatiller vardır.

- Dosya **Ed25519 ile imzalıdır**. Program yalnız kendi içinde tanımlı açık anahtarla doğrulanan dosyayı kabul eder. İmzasız, değiştirilmiş ya da yayımdakinden eski sürümlü dosya reddedilir. Güven imzadan gelir, bu depodan değil.
- İmza yalnız geliştiricinin bilgisayarında atılır. Özel anahtar bu depoda, CI'da ya da başka bir sunucuda bulunmaz.
- Bu depoda mükellef verisi ya da gizli bilgi yoktur. Takvim verisi GİB'in yayımladığı vergi takviminden ve sirkülerlerden derlenir.

Dosya biçimi: `{ format, keyId, payload, signature }`. `payload` alanı, imzalanan JSON yükünün base64 hâlidir.
