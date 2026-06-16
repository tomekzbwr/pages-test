# DTP FlowForge — dokumentacja techniczna

> Fikcyjny projekt: platforma do automatyzacji składu DTP, walidacji publikacji i generowania paczek produkcyjnych.

## Spis treści
- [1. Opis projektu](#1-opis-projektu)
- [2. Cele biznesowe](#2-cele-biznesowe)
- [3. Zakres funkcjonalny](#3-zakres-funkcjonalny)
- [4. Architektura systemu](#4-architektura-systemu)
- [5. Moduły aplikacji](#5-moduły-aplikacji)
- [6. Przepływ danych](#6-przepływ-danych)
- [7. Format projektu](#7-format-projektu)
- [8. Silnik reguł typograficznych](#8-silnik-reguł-typograficznych)
- [9. Integracje](#9-integracje)
- [10. Instalacja](#10-instalacja)
- [11. Konfiguracja](#11-konfiguracja)
- [12. CLI](#12-cli)
- [13. API](#13-api)
- [14. Przykłady użycia](#14-przykłady-użycia)
- [15. Testowanie](#15-testowanie)
- [16. Bezpieczeństwo](#16-bezpieczeństwo)
- [17. Deployment](#17-deployment)
- [18. Monitoring](#18-monitoring)
- [19. Rozwiązywanie problemów](#19-rozwiązywanie-problemów)
- [20. Roadmapa](#20-roadmapa)

## Opis projektu

DTP FlowForge to fikcyjna platforma automatyzująca proces składu publikacji drukowanych i cyfrowych.

System przyjmuje treści źródłowe, szablony, zasoby graficzne oraz reguły typograficzne.

Na wyjściu generuje pliki PDF, pakiety produkcyjne, raporty błędów i manifesty wydawnicze.

Projekt zakłada pracę zespołową redaktorów, grafików, korektorów, operatorów DTP i administratorów.

Najważniejszym celem jest ograniczenie ręcznych, powtarzalnych czynności podczas przygotowania publikacji.

Dokumentacja opisuje przykładową implementację, strukturę katalogów, API, CLI oraz proces wdrożenia.

Projekt nie jest rzeczywistym produktem i służy jako przykładowa dokumentacja w formacie Markdown.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Cele biznesowe

Skrócenie czasu przygotowania materiałów do druku o minimum 40%.

Automatyczna walidacja spójności stylów akapitowych, odstępów, marginesów i siatek bazowych.

Zmniejszenie liczby błędów produkcyjnych wynikających z brakujących fontów lub obrazów.

Standaryzacja paczek przekazywanych do drukarni i archiwum wydawniczego.

Ułatwienie pracy na wielu wersjach językowych tej samej publikacji.

Zapewnienie powtarzalnego procesu generowania PDF/X, PDF/A oraz podglądów webowych.

Zwiększenie przejrzystości akceptacji poprzez raporty różnic między wersjami.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Zakres funkcjonalny

Import treści z Markdown, DOCX, XML, JSON, CSV oraz systemów CMS.

Mapowanie treści na szablony stron, ramek tekstowych i stylów DTP.

Walidacja zasobów takich jak fonty, obrazy, profile ICC i definicje kolorów.

Automatyczne składanie publikacji zgodnie z profilem projektu.

Generowanie podglądów niskiej rozdzielczości dla recenzentów.

Generowanie finalnych plików produkcyjnych dla drukarni.

Raportowanie problemów typograficznych, technicznych i redakcyjnych.

Obsługa kolejek zadań i harmonogramu publikacji.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Architektura systemu

System składa się z warstwy aplikacyjnej, silnika składu, modułu walidacji i warstwy integracji.

Warstwa aplikacyjna udostępnia interfejs webowy, API REST oraz narzędzia CLI.

Silnik składu odpowiada za interpretację szablonów i rozmieszczanie elementów na stronach.

Moduł walidacji sprawdza zgodność projektu z profilem technicznym.

Warstwa integracji komunikuje się z CMS, repozytoriami plików, systemami DAM oraz kolejkami zadań.

System używa magazynu obiektowego do przechowywania zasobów binarnych.

Metadane projektów są przechowywane w relacyjnej bazie danych.

Dzienniki zadań i telemetryka trafiają do osobnego systemu obserwowalności.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Moduły aplikacji

`ingest-service` odpowiada za import danych źródłowych.

`template-service` zarządza szablonami stron i wariantami publikacji.

`composition-engine` wykonuje właściwy skład DTP.

`preflight-service` wykonuje walidację przedprodukcyjną.

`export-service` generuje pliki PDF, paczki ZIP i manifesty.

`review-service` obsługuje komentarze, akceptacje i porównania wersji.

`asset-service` indeksuje obrazy, fonty, profile ICC oraz pliki pomocnicze.

`scheduler-service` uruchamia zadania cykliczne i obsługuje kolejkę renderowania.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Przepływ danych

Użytkownik tworzy projekt publikacji i wskazuje źródła treści.

System importuje treść do wewnętrznego modelu dokumentu.

Reguły mapowania przypisują elementom treści role semantyczne.

Silnik dobiera szablony, style i układy stron.

Walidator sprawdza, czy brakuje zasobów lub metadanych.

Kompozytor generuje makietę, a następnie pliki wynikowe.

Raporty trafiają do panelu projektu oraz do archiwum.

Operator DTP może pobrać paczkę produkcyjną albo uruchomić ponowne składanie.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Format projektu

Projekt jest opisywany plikiem `dtpflow.yaml` umieszczonym w katalogu głównym.

Plik zawiera nazwę publikacji, profil techniczny, listę źródeł i zestaw reguł.

Każdy projekt ma unikalny identyfikator `project_id`.

Zasoby są przechowywane w katalogach `content`, `assets`, `templates`, `profiles` i `exports`.

Konfiguracja może być dziedziczona z profilu organizacji.

Parametry lokalne nadpisują parametry globalne.

Manifest publikacji jest generowany automatycznie po każdym eksporcie.

Pliki tymczasowe są zapisywane w katalogu `.dtpflow/cache`.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Silnik reguł typograficznych

Reguły typograficzne są definiowane deklaratywnie w formacie YAML.

Każda reguła ma nazwę, zakres, warunek i akcję naprawczą.

Silnik może wykrywać bękarty, wdowy, sieroty i nieprawidłowe dzielenie wyrazów.

Reguły mogą wymuszać minimalną liczbę wierszy akapitu na stronie.

System obsługuje profile językowe dla polskiego, angielskiego i niemieckiego.

Reguły są wykonywane deterministycznie w kolejności priorytetów.

Każda automatyczna poprawka jest zapisywana w raporcie zmian.

Operator może oznaczyć regułę jako ostrzeżenie, błąd lub blokadę eksportu.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Integracje

Integracja z CMS umożliwia pobieranie artykułów, metadanych i wersji językowych.

Integracja z DAM zapewnia dostęp do zatwierdzonych zdjęć i grafik.

Integracja z repozytorium fontów pozwala sprawdzić licencje i dostępność krojów.

Integracja z systemem druku umożliwia automatyczne przekazywanie paczek produkcyjnych.

Webhooki informują zewnętrzne systemy o zakończonych eksportach.

API może być zabezpieczone tokenami technicznymi lub OAuth 2.0.

System może zapisywać audyt operacji do zewnętrznego SIEM.

Moduły integracji są opcjonalne i mogą być wdrażane niezależnie.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Instalacja

Projekt można uruchomić lokalnie przy użyciu kontenerów Docker.

Wymagany jest Docker, Docker Compose, Node.js, Python oraz dostęp do bazy PostgreSQL.

Repozytorium zawiera przykładowy plik `compose.yaml`.

Pierwsze uruchomienie tworzy bazę, konto administratora i przykładowy projekt.

Instalacja produkcyjna powinna korzystać z oddzielnego magazynu obiektowego.

Sekrety należy przechowywać poza repozytorium kodu.

Silnik składu wymaga dostępu do katalogu z licencjonowanymi fontami.

Po instalacji należy uruchomić testowy eksport kontrolny.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Konfiguracja

Konfiguracja globalna znajduje się w pliku `config/default.yaml`.

Konfiguracja środowiskowa jest ładowana z `config/{env}.yaml`.

Zmienne środowiskowe mają najwyższy priorytet.

Profile eksportu określają format PDF, spady, przestrzeń barwną i profil ICC.

Profile walidacji określają wymagania techniczne dla konkretnej drukarni.

Administrator może definiować limity zadań i równoległości renderowania.

Konfiguracja jest walidowana przy starcie aplikacji.

Błędna konfiguracja blokuje start procesu i zapisuje szczegółowy komunikat.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## CLI

Narzędzie `dtpflow` służy do obsługi projektów z terminala.

Komenda `dtpflow init` tworzy strukturę nowego projektu.

Komenda `dtpflow validate` uruchamia walidację zasobów i konfiguracji.

Komenda `dtpflow compose` uruchamia skład dokumentu.

Komenda `dtpflow export pdf` generuje finalny plik PDF.

Komenda `dtpflow diff` porównuje dwa eksporty.

Komenda `dtpflow package` tworzy paczkę produkcyjną ZIP.

Komenda `dtpflow report` generuje raport HTML lub JSON.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## API

API REST umożliwia automatyzację procesów wydawniczych z zewnętrznych systemów.

Endpoint `POST /projects` tworzy nowy projekt.

Endpoint `GET /projects/{id}` zwraca metadane projektu.

Endpoint `POST /projects/{id}/jobs` uruchamia zadanie składu lub eksportu.

Endpoint `GET /jobs/{id}` zwraca status zadania.

Endpoint `GET /exports/{id}/download` pozwala pobrać wynik eksportu.

Endpoint `POST /webhooks` rejestruje adres powiadomień.

Wszystkie odpowiedzi API zawierają `request_id` ułatwiający debugowanie.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Przykłady użycia

Redaktor importuje artykuły z CMS i uruchamia podgląd publikacji.

Operator DTP koryguje ręcznie strony, które nie spełniają reguł łamania.

Korektor pobiera raport ostrzeżeń i komentuje konkretne fragmenty.

System nocą generuje paczki produkcyjne dla zaakceptowanych wydań.

Administrator aktualizuje profil drukarni po zmianie wymagań technicznych.

Zespół marketingu generuje wersję webową katalogu z tego samego źródła treści.

Wydawnictwo tworzy warianty językowe na podstawie wspólnego szablonu.

Automatyczna integracja wysyła finalny PDF do archiwum cyfrowego.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Testowanie

Testy jednostkowe sprawdzają parsery, walidatory i reguły typograficzne.

Testy integracyjne uruchamiają pełny przepływ od importu do eksportu.

Testy regresji porównują wygenerowane pliki z referencyjnymi wynikami.

Testy wydajności mierzą czas składu dla publikacji o różnych rozmiarach.

Testy snapshot sprawdzają stabilność metadanych eksportu.

Walidacja PDF jest wykonywana przy użyciu fikcyjnego narzędzia `pdf-lens`.

Każda zmiana szablonu wymaga wygenerowania przykładowego dokumentu.

Pipeline CI blokuje scalanie zmian, jeśli raport preflight zawiera błędy krytyczne.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Bezpieczeństwo

Dostęp do projektów jest kontrolowany przez role i uprawnienia.

Role obejmują administratora, redaktora, operatora DTP, korektora i obserwatora.

Tokeny API mogą mieć ograniczony zakres oraz datę ważności.

Zasoby binarne są skanowane przed zapisaniem w magazynie.

System zapisuje audyt logowania, eksportu, usunięcia i zmiany konfiguracji.

Sekrety są pobierane z menedżera sekretów podczas startu usług.

Pliki produkcyjne mogą być szyfrowane przed wysłaniem do drukarni.

Dostęp do fontów jest ograniczony zgodnie z licencją organizacji.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Deployment

Rekomendowanym środowiskiem produkcyjnym jest klaster Kubernetes.

Każda usługa jest pakowana jako osobny obraz kontenerowy.

Zadania składu działają jako procesy robocze skalowane niezależnie.

Baza danych wymaga regularnych kopii zapasowych.

Magazyn obiektowy powinien mieć włączone wersjonowanie.

Wdrożenia są wykonywane strategią rolling update.

Migracje bazy danych są uruchamiane przed startem nowej wersji aplikacji.

Rollback powinien odtwarzać poprzednią wersję obrazów i konfiguracji.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Monitoring

System eksportuje metryki czasu składu, liczby błędów i zużycia zasobów.

Dashboard operacyjny pokazuje kolejkę zadań i status usług.

Alerty są wysyłane przy wzroście błędów eksportu lub braku wolnych workerów.

Logi aplikacyjne zawierają `request_id`, `project_id` i `job_id`.

Ślady rozproszone ułatwiają analizę długich zadań renderowania.

Metryki biznesowe pokazują liczbę publikacji wygenerowanych automatycznie.

Raport dzienny może być wysyłany do kanału zespołu produkcyjnego.

Próbki błędnych eksportów są przechowywane przez ograniczony czas.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Rozwiązywanie problemów

Brak fontu zwykle oznacza niepoprawną ścieżkę w profilu projektu.

Nieprawidłowe kolory mogą wynikać z braku profilu ICC.

Przekroczony czas eksportu może oznaczać zbyt duże obrazy wejściowe.

Puste strony zwykle wskazują na błąd mapowania treści do szablonu.

Rozjazd siatki bazowej należy sprawdzić w regułach akapitu i interlinii.

Błąd walidacji PDF/X wymaga sprawdzenia profilu eksportu.

Nieudany webhook powinien być ponowiony przez kolejkę zdarzeń.

W przypadku problemów należy zebrać logi, manifest, raport preflight i plik konfiguracji.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Roadmapa

Wersja 0.2 zakłada edytor wizualny reguł typograficznych.

Wersja 0.3 dodaje automatyczne rekomendacje łamania stron.

Wersja 0.4 rozszerza obsługę wersji językowych i wariantów regionalnych.

Wersja 0.5 wprowadza porównywanie renderów z wykorzystaniem analizy obrazów.

Wersja 0.6 dodaje panel kosztów składu i estymację czasu produkcji.

Wersja 1.0 stabilizuje API oraz format projektu.

Po wersji 1.0 planowana jest biblioteka gotowych profili drukarni.

Projekt pozostaje fikcyjny, a roadmapa ma charakter przykładowy.

> Uwaga: poniższe przykłady są fikcyjne i służą do zilustrowania dokumentacji projektu.

## Przykładowy plik `dtpflow.yaml`

```yaml
project_id: katalog-wiosna-2026
name: Katalog Wiosna 2026
language: pl-PL
input:
  source: content/catalog.md
  format: markdown
templates:
  main: templates/catalog-grid.dtpl
  cover: templates/cover.dtpl
assets:
  images: assets/images
  fonts: assets/fonts
profiles:
  export: profiles/pdfx-4.yaml
  preflight: profiles/drukarnia-alpha.yaml
rules:
  - rules/polish-typography.yaml
  - rules/catalog-layout.yaml
export:
  output: exports/katalog-wiosna-2026.pdf
  package: exports/katalog-wiosna-2026.zip
```

## Przykładowe komendy

```bash
dtpflow init katalog-wiosna-2026
dtpflow validate --profile profiles/drukarnia-alpha.yaml
dtpflow compose --input content/catalog.md --template templates/catalog-grid.dtpl
dtpflow export pdf --profile profiles/pdfx-4.yaml
dtpflow package --include-fonts --include-report
dtpflow report --format html --output exports/report.html
```

## Słownik pojęć

| Pojęcie | Znaczenie |
|---|---|
| Preflight | Kontrola techniczna pliku przed eksportem lub drukiem. |
| Profil eksportu | Zestaw parametrów określających finalny format pliku. |
| Siatka bazowa | Układ linii pomocniczych stabilizujący rytm tekstu. |
| Wdowa | Krótki końcowy wiersz akapitu pozostawiony na początku strony. |
| Sierota | Pierwszy wiersz akapitu pozostawiony samotnie na końcu strony. |
| Spad | Obszar poza formatem netto przeznaczony do docięcia. |
| Manifest | Plik opisujący wersję, zasoby, parametry i wyniki eksportu. |
| Szablon DTP | Definicja układu strony, ramek, stylów i reguł kompozycji. |
| Worker | Proces wykonujący zadanie składu lub eksportu w tle. |
| Render | Wynik przetworzenia dokumentu do postaci wizualnej. |

## Przykłady API

### Tworzenie projektu

`POST /projects`

```json
{"name":"Katalog Wiosna 2026","language":"pl-PL","profile":"catalog-print"}
```

### Uruchomienie walidacji

`POST /projects/{id}/jobs`

```json
{"type":"preflight","strict":true}
```

### Uruchomienie eksportu

`POST /projects/{id}/jobs`

```json
{"type":"export","format":"pdfx4","package":true}
```

### Pobranie statusu zadania

`GET /jobs/{id}`

```json
{"status":"running","progress":62,"stage":"compose"}
```

## Katalog referencyjny reguł

### Reguła TYPO-001

- **Kategoria:** typografia
- **Opis:** Reguła TYPO-001 sprawdza spójność akapitu, interlinii i dzielenia wyrazów.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule TYPO-001`

### Reguła GRID-002

- **Kategoria:** siatka
- **Opis:** Reguła GRID-002 kontroluje pozycję elementów względem siatki bazowej.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule GRID-002`

### Reguła ASSET-003

- **Kategoria:** zasoby
- **Opis:** Reguła ASSET-003 weryfikuje obecność obrazów, fontów i profili kolorów.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule ASSET-003`

### Reguła EXPORT-004

- **Kategoria:** eksport
- **Opis:** Reguła EXPORT-004 sprawdza parametry finalnego PDF i paczki produkcyjnej.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule EXPORT-004`

### Reguła CMS-005

- **Kategoria:** import
- **Opis:** Reguła CMS-005 kontroluje kompletność metadanych pobranych z systemu źródłowego.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule CMS-005`

### Reguła LANG-006

- **Kategoria:** język
- **Opis:** Reguła LANG-006 stosuje reguły zależne od języka publikacji.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule LANG-006`

### Reguła COLOR-007

- **Kategoria:** kolor
- **Opis:** Reguła COLOR-007 weryfikuje przestrzeń barwną, profile ICC i definicje próbek.
- **Poziom:** błąd krytyczny
- **Akcja domyślna:** zablokuj eksport
- **Przykład:** `dtpflow validate --rule COLOR-007`

### Reguła PAGE-008

- **Kategoria:** strona
- **Opis:** Reguła PAGE-008 sprawdza numerację, marginesy, spady i obszary bezpieczeństwa.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule PAGE-008`

### Reguła TABLE-009

- **Kategoria:** tabela
- **Opis:** Reguła TABLE-009 kontroluje łamanie tabel oraz minimalną szerokość kolumn.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule TABLE-009`

### Reguła IMAGE-010

- **Kategoria:** obraz
- **Opis:** Reguła IMAGE-010 sprawdza rozdzielczość, kadrowanie i linkowanie plików graficznych.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule IMAGE-010`

### Reguła TYPO-011

- **Kategoria:** typografia
- **Opis:** Reguła TYPO-011 sprawdza spójność akapitu, interlinii i dzielenia wyrazów.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule TYPO-011`

### Reguła GRID-012

- **Kategoria:** siatka
- **Opis:** Reguła GRID-012 kontroluje pozycję elementów względem siatki bazowej.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule GRID-012`

### Reguła ASSET-013

- **Kategoria:** zasoby
- **Opis:** Reguła ASSET-013 weryfikuje obecność obrazów, fontów i profili kolorów.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule ASSET-013`

### Reguła EXPORT-014

- **Kategoria:** eksport
- **Opis:** Reguła EXPORT-014 sprawdza parametry finalnego PDF i paczki produkcyjnej.
- **Poziom:** błąd krytyczny
- **Akcja domyślna:** zablokuj eksport
- **Przykład:** `dtpflow validate --rule EXPORT-014`

### Reguła CMS-015

- **Kategoria:** import
- **Opis:** Reguła CMS-015 kontroluje kompletność metadanych pobranych z systemu źródłowego.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule CMS-015`

### Reguła LANG-016

- **Kategoria:** język
- **Opis:** Reguła LANG-016 stosuje reguły zależne od języka publikacji.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule LANG-016`

### Reguła COLOR-017

- **Kategoria:** kolor
- **Opis:** Reguła COLOR-017 weryfikuje przestrzeń barwną, profile ICC i definicje próbek.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule COLOR-017`

### Reguła PAGE-018

- **Kategoria:** strona
- **Opis:** Reguła PAGE-018 sprawdza numerację, marginesy, spady i obszary bezpieczeństwa.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule PAGE-018`

### Reguła TABLE-019

- **Kategoria:** tabela
- **Opis:** Reguła TABLE-019 kontroluje łamanie tabel oraz minimalną szerokość kolumn.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule TABLE-019`

### Reguła IMAGE-020

- **Kategoria:** obraz
- **Opis:** Reguła IMAGE-020 sprawdza rozdzielczość, kadrowanie i linkowanie plików graficznych.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule IMAGE-020`

### Reguła TYPO-021

- **Kategoria:** typografia
- **Opis:** Reguła TYPO-021 sprawdza spójność akapitu, interlinii i dzielenia wyrazów.
- **Poziom:** błąd krytyczny
- **Akcja domyślna:** zablokuj eksport
- **Przykład:** `dtpflow validate --rule TYPO-021`

### Reguła GRID-022

- **Kategoria:** siatka
- **Opis:** Reguła GRID-022 kontroluje pozycję elementów względem siatki bazowej.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule GRID-022`

### Reguła ASSET-023

- **Kategoria:** zasoby
- **Opis:** Reguła ASSET-023 weryfikuje obecność obrazów, fontów i profili kolorów.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule ASSET-023`

### Reguła EXPORT-024

- **Kategoria:** eksport
- **Opis:** Reguła EXPORT-024 sprawdza parametry finalnego PDF i paczki produkcyjnej.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule EXPORT-024`

### Reguła CMS-025

- **Kategoria:** import
- **Opis:** Reguła CMS-025 kontroluje kompletność metadanych pobranych z systemu źródłowego.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule CMS-025`

### Reguła LANG-026

- **Kategoria:** język
- **Opis:** Reguła LANG-026 stosuje reguły zależne od języka publikacji.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule LANG-026`

### Reguła COLOR-027

- **Kategoria:** kolor
- **Opis:** Reguła COLOR-027 weryfikuje przestrzeń barwną, profile ICC i definicje próbek.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule COLOR-027`

### Reguła PAGE-028

- **Kategoria:** strona
- **Opis:** Reguła PAGE-028 sprawdza numerację, marginesy, spady i obszary bezpieczeństwa.
- **Poziom:** błąd krytyczny
- **Akcja domyślna:** zablokuj eksport
- **Przykład:** `dtpflow validate --rule PAGE-028`

### Reguła TABLE-029

- **Kategoria:** tabela
- **Opis:** Reguła TABLE-029 kontroluje łamanie tabel oraz minimalną szerokość kolumn.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule TABLE-029`

### Reguła IMAGE-030

- **Kategoria:** obraz
- **Opis:** Reguła IMAGE-030 sprawdza rozdzielczość, kadrowanie i linkowanie plików graficznych.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule IMAGE-030`

### Reguła TYPO-031

- **Kategoria:** typografia
- **Opis:** Reguła TYPO-031 sprawdza spójność akapitu, interlinii i dzielenia wyrazów.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule TYPO-031`

### Reguła GRID-032

- **Kategoria:** siatka
- **Opis:** Reguła GRID-032 kontroluje pozycję elementów względem siatki bazowej.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule GRID-032`

### Reguła ASSET-033

- **Kategoria:** zasoby
- **Opis:** Reguła ASSET-033 weryfikuje obecność obrazów, fontów i profili kolorów.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule ASSET-033`

### Reguła EXPORT-034

- **Kategoria:** eksport
- **Opis:** Reguła EXPORT-034 sprawdza parametry finalnego PDF i paczki produkcyjnej.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule EXPORT-034`

### Reguła CMS-035

- **Kategoria:** import
- **Opis:** Reguła CMS-035 kontroluje kompletność metadanych pobranych z systemu źródłowego.
- **Poziom:** błąd krytyczny
- **Akcja domyślna:** zablokuj eksport
- **Przykład:** `dtpflow validate --rule CMS-035`

### Reguła LANG-036

- **Kategoria:** język
- **Opis:** Reguła LANG-036 stosuje reguły zależne od języka publikacji.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule LANG-036`

### Reguła COLOR-037

- **Kategoria:** kolor
- **Opis:** Reguła COLOR-037 weryfikuje przestrzeń barwną, profile ICC i definicje próbek.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule COLOR-037`

### Reguła PAGE-038

- **Kategoria:** strona
- **Opis:** Reguła PAGE-038 sprawdza numerację, marginesy, spady i obszary bezpieczeństwa.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule PAGE-038`

### Reguła TABLE-039

- **Kategoria:** tabela
- **Opis:** Reguła TABLE-039 kontroluje łamanie tabel oraz minimalną szerokość kolumn.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule TABLE-039`

### Reguła IMAGE-040

- **Kategoria:** obraz
- **Opis:** Reguła IMAGE-040 sprawdza rozdzielczość, kadrowanie i linkowanie plików graficznych.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule IMAGE-040`

### Reguła TYPO-041

- **Kategoria:** typografia
- **Opis:** Reguła TYPO-041 sprawdza spójność akapitu, interlinii i dzielenia wyrazów.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule TYPO-041`

### Reguła GRID-042

- **Kategoria:** siatka
- **Opis:** Reguła GRID-042 kontroluje pozycję elementów względem siatki bazowej.
- **Poziom:** błąd krytyczny
- **Akcja domyślna:** zablokuj eksport
- **Przykład:** `dtpflow validate --rule GRID-042`

### Reguła ASSET-043

- **Kategoria:** zasoby
- **Opis:** Reguła ASSET-043 weryfikuje obecność obrazów, fontów i profili kolorów.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule ASSET-043`

### Reguła EXPORT-044

- **Kategoria:** eksport
- **Opis:** Reguła EXPORT-044 sprawdza parametry finalnego PDF i paczki produkcyjnej.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule EXPORT-044`

### Reguła CMS-045

- **Kategoria:** import
- **Opis:** Reguła CMS-045 kontroluje kompletność metadanych pobranych z systemu źródłowego.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule CMS-045`

### Reguła LANG-046

- **Kategoria:** język
- **Opis:** Reguła LANG-046 stosuje reguły zależne od języka publikacji.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule LANG-046`

### Reguła COLOR-047

- **Kategoria:** kolor
- **Opis:** Reguła COLOR-047 weryfikuje przestrzeń barwną, profile ICC i definicje próbek.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule COLOR-047`

### Reguła PAGE-048

- **Kategoria:** strona
- **Opis:** Reguła PAGE-048 sprawdza numerację, marginesy, spady i obszary bezpieczeństwa.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule PAGE-048`

### Reguła TABLE-049

- **Kategoria:** tabela
- **Opis:** Reguła TABLE-049 kontroluje łamanie tabel oraz minimalną szerokość kolumn.
- **Poziom:** błąd krytyczny
- **Akcja domyślna:** zablokuj eksport
- **Przykład:** `dtpflow validate --rule TABLE-049`

### Reguła IMAGE-050

- **Kategoria:** obraz
- **Opis:** Reguła IMAGE-050 sprawdza rozdzielczość, kadrowanie i linkowanie plików graficznych.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule IMAGE-050`

### Reguła TYPO-051

- **Kategoria:** typografia
- **Opis:** Reguła TYPO-051 sprawdza spójność akapitu, interlinii i dzielenia wyrazów.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule TYPO-051`

### Reguła GRID-052

- **Kategoria:** siatka
- **Opis:** Reguła GRID-052 kontroluje pozycję elementów względem siatki bazowej.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule GRID-052`

### Reguła ASSET-053

- **Kategoria:** zasoby
- **Opis:** Reguła ASSET-053 weryfikuje obecność obrazów, fontów i profili kolorów.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule ASSET-053`

### Reguła EXPORT-054

- **Kategoria:** eksport
- **Opis:** Reguła EXPORT-054 sprawdza parametry finalnego PDF i paczki produkcyjnej.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule EXPORT-054`

### Reguła CMS-055

- **Kategoria:** import
- **Opis:** Reguła CMS-055 kontroluje kompletność metadanych pobranych z systemu źródłowego.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule CMS-055`

### Reguła LANG-056

- **Kategoria:** język
- **Opis:** Reguła LANG-056 stosuje reguły zależne od języka publikacji.
- **Poziom:** błąd krytyczny
- **Akcja domyślna:** zablokuj eksport
- **Przykład:** `dtpflow validate --rule LANG-056`

### Reguła COLOR-057

- **Kategoria:** kolor
- **Opis:** Reguła COLOR-057 weryfikuje przestrzeń barwną, profile ICC i definicje próbek.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule COLOR-057`

### Reguła PAGE-058

- **Kategoria:** strona
- **Opis:** Reguła PAGE-058 sprawdza numerację, marginesy, spady i obszary bezpieczeństwa.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule PAGE-058`

### Reguła TABLE-059

- **Kategoria:** tabela
- **Opis:** Reguła TABLE-059 kontroluje łamanie tabel oraz minimalną szerokość kolumn.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule TABLE-059`

### Reguła IMAGE-060

- **Kategoria:** obraz
- **Opis:** Reguła IMAGE-060 sprawdza rozdzielczość, kadrowanie i linkowanie plików graficznych.
- **Poziom:** ostrzeżenie
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule IMAGE-060`

### Reguła TYPO-061

- **Kategoria:** typografia
- **Opis:** Reguła TYPO-061 sprawdza spójność akapitu, interlinii i dzielenia wyrazów.
- **Poziom:** informacja
- **Akcja domyślna:** zapisz w raporcie i kontynuuj
- **Przykład:** `dtpflow validate --rule TYPO-061`

## Koniec dokumentacji
To jest fikcyjna dokumentacja projektu DTP FlowForge przygotowana w formacie Markdown.
