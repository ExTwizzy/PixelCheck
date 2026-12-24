<div align="center">

# 🖥️ PixelCheck

**Diagnostyka monitora i test martwych pikseli**

[🇬🇧 English](README.md) · 🇵🇱 Polski

[![Downloads](https://img.shields.io/github/downloads/TWOJ-LOGIN/pixelcheck/total?style=for-the-badge&label=Pobrania&color=2563eb&logo=github)](https://github.com/TWOJ-LOGIN/pixelcheck/releases)
[![Stars](https://img.shields.io/github/stars/TWOJ-LOGIN/pixelcheck?style=for-the-badge&label=Gwiazdki&color=f59e0b&logo=github)](https://github.com/TWOJ-LOGIN/pixelcheck/stargazers)
[![Release](https://img.shields.io/github/v/release/TWOJ-LOGIN/pixelcheck?style=for-the-badge&label=Wersja&color=10b981)](https://github.com/TWOJ-LOGIN/pixelcheck/releases/latest)
[![License](https://img.shields.io/badge/Licencja-MIT-6b7280?style=for-the-badge)](LICENSE)

<a href="https://github.com/TWOJ-LOGIN/pixelcheck/releases/latest/download/PixelCheck.exe">
  <img src="https://img.shields.io/badge/⬇_POBIERZ_TERAZ-Windows_x64-2563eb?style=for-the-badge&logo=windows&logoColor=white" alt="Pobierz teraz" height="48">
</a>

</div>

PixelCheck wyświetla na pełnym ekranie wzorce testowe do oceny monitora. **To Ty oceniasz obraz i zapisujesz zauważone usterki.** Program nie potrafi sam wykryć fizycznie uszkodzonych pikseli.

## ✨ Testy

| Test | Co sprawdza |
|---|---|
| ⬛ **Martwe piksele** | 9 kolorów, własny HEX, pojedynczy piksel |
| 🌈 **Gradienty** | RGB i skala szarości, pasmowanie |
| 🎨 **Kolory** | Pasy barw, przejście tonalne, palety |
| 🌓 **Kontrast** | Stopnie bliskie czerni i bieli, szachownica |
| 📐 **Siatka** | Geometria, cienkie linie, przekątne |
| 🏃 **Ruch** | Smużenie i rozmycie, regulacja prędkości, rozmiaru i kierunku |

Ponadto: raporty diagnostyczne, eksport JSON, PDF przez okno druku, historia z porównaniem, motyw ciemny i jasny, interfejs po polsku i angielsku.

## 🚀 Szybki start

1. Pobierz `PixelCheck.exe` przyciskiem powyżej.
2. Uruchom plik. Instalacja nie jest potrzebna.
3. Plik nie jest podpisany. Jeśli pojawi się SmartScreen, wybierz **Więcej informacji → Uruchom mimo to**.

## ⌨️ Skróty klawiszowe

| Klawisz | Działanie |
|---|---|
| `←` `→` | Poprzedni / następny wzór |
| `Spacja` | Następny wzór |
| `H` lub kliknięcie | Pokazanie / ukrycie panelu |
| `Esc` | Wyjście z testu |

## 📋 Raporty

Po teście oceń każdy moduł, wpisz liczbę martwych i zablokowanych pikseli, dodaj uwagi i zapisz. W **Historii** otworzysz do dwóch raportów do porównania, wyeksportujesz JSON, wydrukujesz PDF lub usuniesz wpisy. Dane zostają na Twoim komputerze.

## 🛠️ Budowanie ze źródeł

Wymagany Node.js 18+.

```bash
git clone https://github.com/TWOJ-LOGIN/pixelcheck.git
cd pixelcheck
npm install
npm run dev         # tryb deweloperski w przeglądarce
npm run desktop     # okno Electron
npm run build:exe   # release/PixelCheck.exe
```

**Technologie:** React, TypeScript, Vite, Tailwind CSS, Framer Motion, Lucide, Electron.

## 📄 Licencja

[MIT](LICENSE) © Ex$twizzy
