# Szlakiem Imprez — aplikacja Android (testowa)

Prosta aplikacja-otoczka (WebView) na stronę internetową **Szlakiem Imprez**.
Powstała do testów na własny użytek.

- Aplikacja ładuje stronę:
  https://muse.ai/s/szlakiem-imprez-cxi6texvxbzxtxau/Vxw1GjrmnTyZcYspJl53MfJLhnP3K34_o6woEmCCdtw
- Linki zewnętrzne (Facebook, YouTube, TikTok, Instagram i inne strony)
  otwierają się w przeglądarce systemowej.
- Przycisk „wstecz” cofa w historii strony w aplikacji.

## Budowanie

APK buduje się automatycznie w **GitHub Actions** przy każdym pushu na
gałąź `main` (workflow `.github/workflows/build.yml`). Gotowy plik APK
znajdziesz w zakładce **Actions** → dany przebieg → **Artifacts** →
`SzlakiemImprez-APK`.

Uwaga: to build testowy (debug). Klucz podpisu generuje się na nowo na
maszynie budującej, więc instalacja kolejnej wersji może wymagać
wcześniejszego odinstalowania poprzedniej.
