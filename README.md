# 🛸 Custom 85mm Brushless Micro-Whoop (Ewolucja Projektu Mobula8)

Mój autorski projekt budowy i konfiguracji drona typu micro-whoop o rozmiarze ramy 85mm. To repozytorium dokumentuje nie tylko ostateczną specyfikację techniczną i konfigurację Betaflight/Bluejay, ale przede wszystkim moją **ścieżkę nauki – od zera, przez spaloną elektronikę i naukę lutowania, aż do w pełni stabilnego lotu**.

[![Betaflight Version](https://img.shields.io/badge/Betaflight-4.3.2-orange.svg)](https://betaflight.com/)
[![ESC Firmware](https://img.shields.io/badge/Bluejay-DShot300-blue.svg)](https://github.com/mathiasvr/bluejay)
[![Receiver](https://img.shields.io/badge/Receiver-ExpressLRS-red.svg)](https://www.expresslrs.org/)

---

## 📈 Ewolucja Projektu: Droga przez Błędy do Sukcesu

Budowa tego drona była dla mnie chrztem bojowym w świecie mikrolutowania i systemów wbudowanych. Projekt przeszedł dwie kluczowe fazy:

### ❌ Faza 1: Pierwsze Podejście i Lekcja Pokory (Spalony Kontroler)
W pierwszym podejściu jako serce drona miała posłużyć płytka **BetaFPV F4 2-3S 20A AIO**. Silniki wymagały bezpośredniego przylutowania przewodów do padów na płycie kontrolera. 
*   **Problem:** Jako początkujący, nie mając wcześniejszego doświadczenia w tak precyzyjnym lutowaniu, przegrzałem pady lutownicze i doprowadziłem do mikro-zwarcia.
*   **Efekt:** Płytka kontrolera uległa trwałemu uszkodzeniu (spaleniu) przy pierwszej próbie uruchomienia.
*   **Wnioski:** Zrozumiałem, jak kluczowa w mechatronice jest kontrola temperatury grota, odpowiednie przygotowanie powierzchni (topnik!) oraz bezwzględne sprawdzanie obwodów multimetrem przed podpięciem zasilania.

### 🛠️ Faza 2: Odbudowa, Trening Lutowania i Nowy Setup (Aktualna wersja)
Po wyciągnięciu wniosków i intensywnym treningu lutowania na płytkach testowych, zakupiłem nowy kontroler i z sukcesem zlutowałem cały układ, tworząc sprawną hybrydę:

| Komponent | Faza 1 (Pierwotna) | Faza 2 (Aktualna i Sprawna) |
| :--- | :--- | :--- |
| **Kontroler (FC/ESC)** | BetaFPV F4 2-3S 20A AIO | **HappyModel CrazyF405HD AIO** |
| **Silniki** | 4x Happymodel EX1103 11000KV | **3x Happymodel EX1103 11000KV + 1x BetaFPV 1103** *(zamiennik)* |
| **Rama** | Mobula8 (85mm Whoop) | **Mobula8 (85mm Whoop)** |
| **Śmigła** | Gemfan 2023 Tri-Blade | **Gemfan 2023 Tri-Blade (Układ Props-Out)** |
| **Kamera FPV** | BetaFPV C02 | **BetaFPV C02** |

---

## ⚙️ Konfiguracja Oprogramowania (Software Tuning)

Dzięki głębokiej analizie telemetrii i pętli sprzężenia zwrotnego w Betaflight oraz Bluejay, dron został zoptymalizowany pod kątem stabilności i czasu reakcji:

### 1. Parametry ESC i Silników (Bluejay Configurator)
*   **Protokół komunikacji:** DSHOT300 – optymalny balans dla procesora STM32F405.
*   **Kierunek obrotów:** **Props-Out (Reversed)**. Śmigła rozrzucają powietrze na zewnątrz, co zapobiega brudzeniu kamery i poprawia sterowność w zakrętach.
*   **Dwukierunkowy DShot (Bidirectional):** Włączony, aby przesyłać rzeczywiste obroty silnika (RPM) do filtrów procesora w czasie rzeczywistym.
*   **Parametry fizyczne:** Bieguny silnika ustawione na `12` (zgodnie z liczbą magnesów w dzwonkach 1103). Bieg jałowy ustawiony na stabilne `4%`.

### 2. Kalibracja Aparatury i Drążków (Betaflight)
*   **Mapowanie kanałów:** Standard `AETR1234` kompatybilny z odbiornikiem ExpressLRS.
*   **Strefa Nieczułości (Deadband):** Wprowadziłem martwą strefę **RC Deadband** oraz **Yaw Deadband** na poziomie `15`. Skompensowało to minimalne niedokładności gimbale w aparaturze (które zamiast idealnego `1500us` w spoczynku słały szum), zapobiegając samoczynnemu uciekaniu i wariowaniu silników po uzbrojeniu drona.
*   **Tryb Żółwia (Flip Over After Crash):** Przypisany pod kanał `AUX 3`, co pozwala zdalnie postawić drona z pleców na koła po upadku.

---

## 🧠 Czego mnie nauczył ten projekt?

Ten build był dla mnie niesamowitą, praktyczną lekcją inżynierii:
1.  **Technologia lutowania:** Opanowałem poprawne cynowanie przewodów silnikowych, pracę z topnikiem i precyzyjne łączenie elementów na płytach typu AIO bez przegrzewania delikatnych laminatów.
2.  **Teoria sterowania i pętla PID:** Zrozumiałem, jak działa żyroskop w połączeniu z pętlą regulatora i dlaczego tzw. "efekt stołu" (I-Term Windup) potrafi doprowadzić do szału silniki drona, gdy ten stoi unieruchomiony na płaskiej powierzchni z aktywnym trybem *Airmode*.
3.  **Aerodynamika mikro-napędów:** Poznałem znaczenie profilu łopatek (odróżnianie śmigieł CW od CCW oraz znaczenie montowania ich napisami do sufitu) w generowaniu poprawnego wektora ciągu.

---

## 📄 Licencja

Projekt i pliki konfiguracyjne są darmowe i udostępnione na licencji [MIT](LICENSE).

---

## 👤 Autor

*   **Michał Antkowiak** – [Profil GitHub](https://github.com/M-Antkowiak)
