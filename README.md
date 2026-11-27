# CarOS Pro — veri paketleri

Bu depo **yalnız veri** içerir; CarOS Pro uygulaması bu paketleri ilk kurulumda indirir.
Dosyalar **Releases** altındadır; uygulama `katalog` sürümündeki `katalog.json`'u okur, her dosyanın SHA-256'sını doğrular.

## Lisanslar ve atıf
- **Harita verisi** (`maps/routing-graph.bin`, `speed-limits.bin`, `road-features.bin`, `poi.db`): © OpenStreetMap katkıcıları, **ODbL 1.0** — https://www.openstreetmap.org/copyright
- **Yükseklik** (`maps/elevation.bin`): AWS Terrain Tiles (Mapzen; SRTM, ETOPO1 ve diğer kaynaklar) türevi — https://registry.opendata.aws/terrain-tiles/
- **Türkçe ses modeli** (`vosk-model-tr/`): Vosk / Alpha Cephei, **Apache-2.0** — https://alphacephei.com/vosk/models
