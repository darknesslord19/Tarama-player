# PuuStream IPTV Motoru — Güncelleme Raporu

**Tarih:** 18-12-2026 16:02 (TSİ) · **Test bölgesi:** github · **Süre:** 7 dk 12 sn

✅ **Yayınlandı.** Koruma: kontroller geçti

## Özet

| | |
|---|---|
| Sağlam kanal (en az 1 çalışan kaynak) | **761** |
| Yedek kaynağı olan kanal (≥2 sağlam) | 265 |
| tr.m3u otomatik bölüm kaydı | 1026 |
| Test edilen adres | 2844 (derin/FFprobe: 500) |
| Sonuç | ✅ 2491 sağlam · ⚠️ 56 kararsız · 🚫 236 engelli · ❌ 61 ölü |
| Karantinada (bu tur atlandı) | 1024 |
| Kaynak listesi | 209/232 indirildi |
| Aday (hafızadan geri çağrılan) | 3868 (1549) |
| Resmî site çözücüleri · JSON veritabanı · kardeş sunucu | 10 · 169 · 145 aday |
| Türk listesi sayılan kaynak | 256 |
| Yabancı olduğu için indirilmeyen dosya | 3686 |
| Elenen | paid: 753, banned: 1656, credential: 36, foreign: 4027 |

## Zırhlı kanallar

- Kimlik: **0** kanal (0 kayıt)
- Sağlam: **0** · Çalışmayan: **0**
- Kendi adresi bozuk ama otomatik yedekle kurtarılan: **0**

## Gruplara göre sağlam kanallar

- **TR-YEREL:** 217
- **TR-DİĞER:** 184
- **TR-ULUSAL:** 78
- **TR-HABER:** 78
- **TR-MÜZİK:** 76
- **TR-ÇOCUK:** 44
- **TR-SPOR:** 41
- **TR-BELGESEL:** 22
- **TR-DİNİ:** 17
- **TR-SİNEMA:** 4

## En iyi 20 kanal (puan)

| Kanal | Puan | Sağlam kaynak | Çözünürlük | Açılış |
|---|---|---|---|---|
| TRT 1 | 100 | 6 | 1080p | 526 ms |
| Kanal D | 100 | 6 | 1080p | 398 ms |
| Show TV | 100 | 6 | 1080p | 189 ms |
| Star TV | 100 | 6 | 1080p | 419 ms |
| NOW | 100 | 6 | 1080p | 30 ms |
| TV8 | 100 | 6 | 1080p | 203 ms |
| Kanal 7 | 100 | 6 | 1080p | 51 ms |
| Beyaz TV | 100 | 6 | 1080p | 508 ms |
| 360 | 100 | 6 | 1080p | 283 ms |
| Teve2 | 100 | 6 | 1080p | 92 ms |
| TV8,5 | 100 | 6 | 1080p | 520 ms |
| TV4 | 100 | 6 | 1080p | 270 ms |
| TRT Türk | 100 | 6 | 1080p | 701 ms |
| TRT Avaz | 100 | 6 | 1440p | 65 ms |
| TRT Kurdî | 100 | 6 | 1080p | 547 ms |
| TRT Arabi | 100 | 6 | 1080p | 422 ms |
| Show Türk | 100 | 6 | 1080p | 264 ms |
| Kanal 7 Avrupa | 100 | 6 | 1080p | 560 ms |
| tabii TV | 100 | 4 | 1080p | 537 ms |
| TV 24 | 100 | 5 | 1080p | 235 ms |

## En verimli kaynaklar

- 255 sağlam · `https://raw.githubusercontent.com/YosemiteSam6/turkiye-iptv-m3u-m3u8/main/kanallar.m3u`
- 131 sağlam · `https://raw.githubusercontent.com/omerdenizhan/IPTV-M3U/main/m3u/turkiye-iptv-org.m3u`
- 129 sağlam · `https://raw.githubusercontent.com/LaurenceBarness/turkce-iptv-listesi-2/main/242319.m3u`
- 107 sağlam · `https://raw.githubusercontent.com/iptvmate/iptvchannels/HEAD/iptvmate.net_206.m3u8`
- 93 sağlam · `https://raw.githubusercontent.com/buharkentli009/turkije-iptv/main/Turkey-gecategoriseerd.m3u`
- 87 sağlam · `https://raw.githubusercontent.com/iptvmate/iptvchannels/HEAD/iptvmate.net_81.m3u8`
- 79 sağlam · `https://raw.githubusercontent.com/iptvmate/iptvchannels/HEAD/iptvmate.net_79.m3u8`
- 73 sağlam · `https://raw.githubusercontent.com/raalbatros/iptv/HEAD/176.m3u`
- 73 sağlam · `https://raw.githubusercontent.com/iptvmate/iptvchannels/HEAD/iptvmate.net_144.m3u8`
- 69 sağlam · `https://raw.githubusercontent.com/kodlama155-ctrl/tv/main/discovered.m3u`
- 68 sağlam · `https://raw.githubusercontent.com/iptvmate/iptvchannels/HEAD/iptvmate.net_107.m3u8`
- 66 sağlam · `https://raw.githubusercontent.com/iptvmate/iptvchannels/HEAD/iptvmate.net_515.m3u8`
- 63 sağlam · `https://raw.githubusercontent.com/iptvmate/iptvchannels/HEAD/iptvmate.net_243.m3u8`
- 59 sağlam · `https://raw.githubusercontent.com/hussobaba/tbrt_medya/HEAD/Huseyin_cvk_tv.m3u8`
- 55 sağlam · `https://raw.githubusercontent.com/kodlama155-ctrl/tv/main/tr.m3u`

## Ölü/engelli nedenleri

- http 403: 232
- http 404: 20
- timeout: 19
- http 502: 8
- ffprobe: 5
- segment http 404: 4
- http 429: 3
- segment http 401: 2
- empty playlist: 1
- variant http 403: 1
- segment http 403: 1
- segment not media: 1

_iptv-org ile zenginleştirilen kanal: 98_
