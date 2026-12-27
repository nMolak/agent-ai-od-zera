# Agent AI od zera: faktury

Kod z filmu **„Agent AI od zera - WSZYSTKO, co musisz wiedzieć”**.

Mały agent w jednym pliku Pythona. Czyta faktury w PDF, wyciąga z nich dane, sam dobiera kategorię i dopisuje wiersz do tabeli CSV. Model działa lokalnie przez [Ollamę](https://ollama.com), więc faktury nie wychodzą z Twojego komputera.

## Uruchomienie

1. Zainstaluj [Ollamę](https://ollama.com/download) i Pythona 3.
2. Pobierz model (ok. 6,6 GB):

   ```
   ollama pull qwen3.5:9b
   ```

3. Pobierz to repozytorium (**Code → Download ZIP**) i w jego folderze zainstaluj biblioteki:

   ```
   pip install -r requirements.txt
   ```

4. Obok `agent.py` utwórz folder `do_ogarniecia` i wrzuć do niego faktury w PDF.
5. Uruchom:

   ```
   python agent.py
   ```

Wynik trafi do pliku `tabela.csv`, a w terminalu zobaczysz listę faktur, których agent nie zapisał i którymi musi zająć się człowiek.

## Jak to działa

| Element | W kodzie | Co robi |
|---|---|---|
| Narzędzia | `lista_plikow`, `czytaj_fakture`, `dopisz_wiersz` | Zwykłe funkcje. Model nie widzi ich kodu, tylko nazwę, parametry i opis. |
| Pętla | `agent()` | Model prosi o narzędzie, program je wykonuje, wynik wraca do modelu. Najwyżej 10 kroków. |
| Polecenie | `POLECENIE` | Mówi, co zrobić, i ustala zasady: kwota brutto, data wystawienia, nie zgaduj. |
| Kontrola | `uruchom()` | Każda faktura dostaje nową, czystą rozmowę. Na końcu program sprawdza, czy wiersz naprawdę jest w tabeli. |

`tabela.csv` nie ma nagłówka. Kolumny po kolei: plik, dostawca, numer, data, kwota brutto, kategoria.

## Warto wiedzieć

- **Drugie uruchomienie dopisze te same faktury jeszcze raz.** Przed ponownym startem usuń `tabela.csv` albo wyjmij z folderu gotowe pliki.
- **Skany nie zadziałają.** Program czyta tekst zapisany w PDF, nie rozpoznaje go ze zdjęcia.
- **Sprawdzaj wyniki.** Program pilnuje, czy wiersz powstał, a nie czy kwota i data są poprawne. Model może się pomylić.
- **Nie wrzucaj do publicznego repo** swoich faktur ani `tabela.csv`.

## Zmień pod siebie

Model, folder i nazwę tabeli ustawisz na górze `agent.py`. Kategorie są w opisie funkcji `dopisz_wiersz`.
