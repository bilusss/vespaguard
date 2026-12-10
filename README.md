# VespaGuard

Wykrywa szerszenie przy ulu. XIAO ESP32-S3 z mikrofonem rozpoznaje brzęczenie małym modelem (TinyML) i wysyła alarm przez LoRa do węzła domowego, a ten przekazuje go po Wi-Fi do backendu i aplikacji.

Pełna dokumentacja (budowa od zera, działanie kodu, testy, odrzucone rozwiązania, wkład zespołu) jest w [DOKUMENTACJA.md](DOKUMENTACJA.md).

## 1. Kod

| Katalog / plik | Zawartość |
|---|---|
| `vespaguard_ul_szerszen/` | węzeł przy ulu: detektor, LoRa, zapis na SD |
| `vespaguard_dom_demo/` | węzeł domowy: bramka LoRa → backend |
| `app/worker/` | backend (Cloudflare Workers + D1), [opis API](app/worker/API.md) |
| `app/mobile/` | aplikacja (Expo) |
| `ml/hornet/`, `pc_test/`, `tools/` | trening modelu, test na PC, zgodność C z Pythonem |
| `monitor.py`, `pobierz_sd.py` | podgląd obu płytek, pobieranie plików z karty przez USB |
| `obudowa/` | obudowy A i B do druku 3D (STL, 3MF) i [ustawienia druku](obudowa/README.md) |
| `vespaguard_ul_demo/`, `vespaguard_ul_tinyml/` | wersja zapasowa (próg głośności) i test na modelu „klaśnięcie” |
| `dzwieki_testowe/` | syntetyczne dźwięki i skrypt `playtest.py` |
| `historia.txt` | pierwszy przewodnik montażu (piny mikrofonu są tam nieaktualne) |

## 2. Jak odpalić

Sprzęt: 2× XIAO ESP32-S3 z Wio-SX1262 (antena 868 MHz), mikrofon ICS-43434 i moduł microSD.

```
Mikrofon:       3V->3V3, GND->GND, BCLK->D5, LRCL(WS)->D6, DOUT->D4, SEL->GND
microSD:        3V3->3V3, GND->GND, CLK->D8, MISO->D9, MOSI->D10, CS->D3
LoRa (B2B):     NSS=GPIO41, DIO1=39, RST=42, BUSY=40, RF-SW=38 (SPI wspólne z SD)
Przycisk:       na płytce Wio-SX1262, GPIO21
```

1. Skopiuj `vespaguard_dom_demo/secrets.example.h` jako `secrets.h` i wpisz Wi-Fi (2,4 GHz, na iPhonie włącz „Maksymalna zgodność”) oraz `BACKEND_URL`.
2. Zainstaluj pakiet płytek esp32 3.3.12 i biblioteki. RadioLib musi być 7.x, bo 8.0 się nie kompiluje.
3. Wgraj oba węzły:

```
arduino-cli lib install RadioLib@7.8.1 ArduinoJson@7.4.3
arduino-cli compile --fqbn esp32:esp32:XIAO_ESP32S3:PSRAM=opi vespaguard_ul_szerszen
arduino-cli upload -p <port> --fqbn esp32:esp32:XIAO_ESP32S3:PSRAM=opi vespaguard_ul_szerszen
```

To samo dla `vespaguard_dom_demo`. Serial działa na 115200. `NODE_ID` węzła przy ulu (domyślnie 1) wyznacza ID w backendzie: 1 to `VG-0001`. Dla narzędzi na PC wpisz MAC płytek w `plytki.json` (wzór: `plytki.example.json`).

Trening nie jest potrzebny, wagi są już w `hornet_model.h`. Jak douczyć model: [ml/hornet/README.md](ml/hornet/README.md).

## 3. Źródła

- Seeed Wiki: XIAO ESP32S3 i kit z Wio-SX1262
- [RadioLib](https://github.com/jgromes/RadioLib)
- Adafruit ICS-43434 (opis pinów)
- [nagrania szerszenia z projektu DAFA](https://github.com/Barrois/Detecteur-ESP32-Cam-Blob-Detector)
- [scikit-learn](https://scikit-learn.org) (`MLPClassifier`)

Pozostałe źródła są w [docs/](docs/).

## 4. Co odpadło

- LLM na płytce: za duży, a do dźwięku wystarcza mały MLP.
- Próg głośności: reaguje na każde klaśnięcie i stuknięcie.
- Wi-Fi przy ulu: węzeł ma tylko LoRa, łącznością z internetem zajmuje się dom.
- Zasilanie modułu SD z 5 V: moduł jest na 3,3 V.
- Pierwsza karta SD (8 GB) nie odpowiadała w układzie, prawdopodobnie przez zarysowany styk. Działa karta 2 GB.

Weryfikacji certyfikatu HTTPS jeszcze nie ma (`setInsecure()`).

## 5. Co działa

- Model MLP 40-64-32-3 ocenia dźwięk co 1 s (ok. 13 ms obliczeń). Alarm: p ≥ 0,70 w 3 z 5 ostatnich sekund, szerszeń słyszalny w bieżącej i co najmniej 10 s od poprzedniego alarmu. Szczegóły: [docs/model_ml.md](docs/model_ml.md).
- LoRa 868,1 MHz z potwierdzeniem: ACK po ok. 80 ms, do 3 prób.
- Karta SD: wynik co sekundę w `/szerszen.csv` i 12 s nagrania WAV przy wykryciu.
- Backend: rejestracja ula, heartbeat co 5 min, `alert:true` po wykryciu i `alert:false` po 10 min ciszy.
- Przycisk na płytce i komenda `alarm` wywołują alarm ręcznie.
- Pobór prądu, akumulator i panel: [docs/bilans_energii.md](docs/bilans_energii.md).

### Aplikacja mobilna

<img src="docs/img/aplikacja_mobilna.png" alt="Ekran aplikacji: alarm o szerszeniu, mapa uli i lista uli" width="300">

### Test wodoszczelności

10 minut pod prysznicem. Ręczniki papierowe włożone do obu obudów ważyły po teście tyle samo co przed nim (4 g).

<img src="docs/img/test_wody_zestaw.jpg" alt="Obie obudowy połączone przewodem, polewane wodą" width="400"> <img src="docs/img/test_wody_strumien.jpg" alt="Strumień z prysznica na obudowie" width="400">
