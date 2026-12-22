<div align="center">

<img src="icon.png" alt="Notescrib icon" width="128" height="128" style="border-radius: 28px;" />

# Notescrib

**Prywatny asystent nauki na iPhone'a. Zamienia wykłady, korepetycje i notatki głosowe w czytelne notatki Markdown, z lokalną transkrypcją na telefonie i AI bez własnych kluczy API.**

[![Dodaj do SideStore](https://img.shields.io/badge/Dodaj%20do-SideStore-2563EB?style=for-the-badge)](https://rekoy131.github.io/Notescrib/?app=sidestore)
[![Dodaj do AltStore Classic](https://img.shields.io/badge/Dodaj%20do-AltStore%20Classic-6366F1?style=for-the-badge)](https://rekoy131.github.io/Notescrib/?app=altstore)<br>
<sub>Wymaga <b>SideStore</b> lub <b>AltStore Classic</b> (nie działa w unijnym AltStore PAL)</sub><br><br>
![iOS 17+](https://img.shields.io/badge/iOS-17%2B-000000?style=flat-square&logo=apple)
![Privacy by Design](https://img.shields.io/badge/Transkrypcja-100%25%20lokalnie-22C55E?style=flat-square)
![Zero Trackers](https://img.shields.io/badge/Trackery%20i%20reklamy-0-10B981?style=flat-square)
![Version](https://img.shields.io/badge/Wersja-0.33.0-6366F1?style=flat-square)

</div>

---

**Notescrib** to aplikacja na iPhone'a (iOS 17+), która pomaga studentom, uczniom (również osobom mającym trudność z jednoczesnym słuchaniem i szybkim notowaniem), uczestnikom korepetycji i osobom uczącym się samodzielnie zamieniać wykłady, własne notatki głosowe oraz lekcje (nagrywane za zgodą prowadzącego) w przejrzyste materiały do nauki.

### Jak Notescrib dba o prywatność?
- **Głos nie opuszcza telefonu:** transkrypcja odbywa się lokalnie na iPhonie (WhisperKit / CoreML). Plik audio jest od razu i trwale usuwany po zakończeniu transkrypcji (również w razie błędu), więc w aplikacji zostaje tylko tekstowa notatka.
- **Bez własnych kluczy API i bez zapisywania treści na serwerze:** nie musisz zakładać konta deweloperskiego ani tworzyć kluczy Gemini. Wystarczy zalogować się kontem Google. Gotowa transkrypcja tekstowa przechodzi przez Notescrib API (oparte na Google Gemini) tylko na czas wygenerowania notatki i nigdy nie jest zapisywana na serwerze.
- **Pełna kontrola nad chmurą:** opcjonalna kopia na Dysku Google obejmuje wyłącznie pliki utworzone przez aplikację, a integracja z Kalendarzem i Zadaniami (Apple oraz Google) działa tylko wtedy, gdy ją włączysz.

---

## Jak zacząć w 3 minuty

1. **Zainstaluj aplikację na iPhonie (iOS 17+):**
   - **Przez źródło (zalecane):** kliknij **Dodaj do SideStore** lub **Dodaj do AltStore Classic** na górze strony (albo wklej ręcznie link `https://raw.githubusercontent.com/rekoy131/Notescrib/main/source.json` w zakładce *Sources → +*).
   - **Ręcznie przez plik `.ipa`:** pobierz najnowszą wersję z zakładki **Releases** i zainstaluj ją przez **SideStore** lub **AltStore Classic** (w *Ustawienia → Aktualizacje* możesz wybrać pobieranie z GitHuba lub automatyczne źródło SideStore / AltStore Classic).
   - *Uwaga dla użytkowników z UE:* aplikacja nie działa w **AltStore PAL**. Jeśli masz na telefonie AltStore PAL, przycisk AltStore może otworzyć złą wersję sklepu. Wtedy skorzystaj z **SideStore** albo skopiuj link ręcznie do **AltStore Classic**.
2. **Zaakceptuj dokumenty przy pierwszym uruchomieniu:** zapoznaj się z [**Regulaminem**](Regulamin.md) oraz [**Polityką Prywatności**](PolitykaPrywatnosci.md). Osoby poniżej 16. roku życia mogą korzystać z aplikacji wyłącznie za wiedzą i zgodą rodzica lub opiekuna prawnego.
3. **Skonfiguruj AI (w Ustawienia → AI i limity):**
   - **Zaloguj się kontem Google:** nie potrzebujesz własnego klucza Gemini API. Logowanie służy do autoryzacji konta oraz obsługi planu i dziennego limitu generowań (reset o północy czasu polskiego).
   - **Pobierz lokalny model Whisper:** jednorazowo wybierz lekki `base` (~145 MB), zalecany `small` (~450 MB) albo `large-v3` (~626 MB). Od tego momentu transkrypcja mowy działa w 100% offline na telefonie.
4. **Nagraj pierwszą lekcję lub podyktuj notatkę:** pamiętaj, aby przed nagrywaniem zajęć uzyskać zgodę nauczyciela lub wykładowcy. W zakładce *Nagrywaj* znajdziesz gotową kartę **„Informacja dla nauczyciela / wykładowcy”**, którą możesz pokazać prowadzącemu.

---

## Co potrafi Notescrib?

| Obszar | Jak pomaga w nauce |
| :--- | :--- |
| **Nagrywanie i transkrypcja** | Działa w tle i przy zablokowanym ekranie, pilnuje bloków **45 min (±1 min)**, wznawia się po rozmowach telefonicznych, transkrybuje offline na iPhonie z paskiem postępu `%` i trwale usuwa audio po transkrypcji |
| **AI bez własnych kluczy** | Generowanie notatek przez Notescrib API (Google Gemini) z planem **Free** (3 generowania dziennie) oraz **Notescrib Pro** (20 generowań dziennie, mocniejszy model, rozszerzanie notatek, eksport PDF A4 i pigułki do 12 lekcji) |
| **Skrót i rozszerzanie AI** | Pierwsza notatka to zwięzły skrót ze wzorami, terminami, zadaniami i oceną dokładności. W planie Pro opcja **„Rozszerz notatkę (AI)”** w menu **`•••`** rozwija wybrane sekcje: *Teorię*, *Wzory i schematy* oraz *Pytania kontrolne* |
| **Nauka przed sprawdzianem** | Czytnik ze wzorami LaTeX, klikalnymi zadaniami domowymi (`[ ]` → `[x]`), **Pigułką przed sprawdzianem** łączącą kilka lekcji oraz eksportem do **MD / TXT** (i **PDF A4** w Pro) |
| **Kalendarz i zadania** | Wykryte sprawdziany i prace domowe dodasz jednym kliknięciem do **Kalendarza i Przypomnień Apple** lub **Kalendarza Google i Google Tasks** |
| **Plan lekcji** | Tygodniowy plan z przypomnieniami minutę przed lekcją oraz jednorazowy import zajęć z **Kalendarza Apple** lub **Kalendarza Google** |
| **Kopie w chmurze** | Opcjonalna synchronizacja z **Dyskiem Google** (folder `notescrib/<Przedmiot>` oraz **30-dniowy kosz**) i kopia lokalna w aplikacji **Pliki / iCloud Drive** |
| **Zakładki (Skul.pl)** | Wbudowana przeglądarka do zapisywania własnych zakładek do podręcznika, działu i odwiedzonych zadań bez opuszczania notatki |

---

## Najważniejsze funkcje w szczegółach

### 1. Wygodne nagrywanie i lokalna transkrypcja
> **Uwaga prawna:** Aplikacja jest neutralnym narzędziem technicznym (podobnie jak dyktafon). Nagrywaj lekcje i wykłady wyłącznie za zgodą prowadzącego, zgodnie z regulaminem szkoły lub uczelni oraz na własny użytek edukacyjny.

- **Karta „Informacja dla nauczyciela / wykładowcy”:** dostępna jednym stuknięciem na ekranie *Nagrywaj*. W 3 czytelnych punktach wyjaśnia prowadzącemu, że głos nie opuszcza telefonu, nagranie jest usuwane od razu po transkrypcji, a notatki służą wyłącznie prywatnej nauce.
- **Lokalna transkrypcja offline (WhisperKit):** do wyboru 3 modele (`base`, `small`, `large-v3`), podgląd postępu w `%` na żywo, ochrona przed wygaszeniem ekranu i sprawdzanie wolnego miejsca w pamięci.
- **Trwałe usuwanie nagrania:** plik audio `.m4a` jest od razu i trwale kasowany po zakończeniu transkrypcji (także w razie błędu), więc nagrania głosu nie są przechowywane w aplikacji.
- **Timer lekcyjny 45 min (±1 min) i bloki 2×45 min:** po zakończeniu 45-minutowej lekcji aplikacja zapisuje pierwszą część, wyłącza mikrofon na czas przerwy i pyta powiadomieniem, czy rozpocząć kolejną część do tej samej notatki.
- **Odporność na telefony i brak zasięgu:** przychodzące połączenie (nawet na zablokowanym ekranie) wstrzymuje nagranie i wznawia je po rozłączeniu. Kolejka offline wznawia przetwarzanie automatycznie po powrocie do aplikacji lub odzyskaniu sieci.
- **Skróty iOS / Przycisk czynności:** uruchomienie nagrywania bieżącej lekcji z planu jednym naciśnięciem przycisku.

### 2. Przejrzyste notatki, AI i powtórki
- **Notescrib API bez konfiguracji kluczy:** aplikacja łączy się z serwerem pośredniczącym (Cloudflare Workers → Google Gemini API). W planie **Free** masz 3 generowania dziennie (reset o północy czasu polskiego), a w **Notescrib Pro** 20 generowań dziennie, mocniejszy model AI, rozszerzanie notatek, pigułki do 12 lekcji oraz eksport PDF A4.
- **Zwięzły skrót i rozszerzanie w menu `•••`:** każda lekcja generuje się najpierw jako konkretny skrót z korektą terminów szkolnych z kontekstu. W planie Pro opcja **„Rozszerz notatkę (AI)”** w menu **`•••`** pozwala rozwinąć całość w jednym użyciu z limitu (*Teoria*, *Wzory i schematy*, *Pytania kontrolne*) albo wybrać pojedynczą sekcję.
- **Czytelne wzory matematyczne i fizyczne:** równania oraz obliczenia wyświetlają się w przejrzystych blokach matematycznych LaTeX zamiast zwykłego tekstu.
- **Pigułka przed sprawdzianem:** zaznacz kilka lekcji z jednego przedmiotu (do 3 w planie Free, do 12 w Pro), a AI połączy je w jedną notatkę powtórkową z najważniejszymi definicjami, wzorami i checklistą.
- **Edytor, klikalne zadania i przejrzystość AI:** w czytniku odhaczasz prace domowe jednym stuknięciem, w edytorze dopisujesz własne uwagi z podglądem na żywo, a pod każdą notatką widzisz przypomnienie o sprawdzeniu treści z podręcznikiem.

### 3. Plan lekcji, Apple, Google i wsparcie
- **Wybór należy do Ciebie:** jeśli nie chcesz łączyć dodatkowych usług Google, wszystkie sprawdziany i prace domowe zapiszesz natywnie w **Kalendarzu Apple** i **Przypomnieniach Apple** na swoim iPhonie.
- **Środowisko Google (opcjonalne):** po nadaniu dodatkowych uprawnień zyskujesz automatyczny zapis notatek na **Dysku Google** (z 30-dniowym koszem do przywracania usuniętych lekcji), dodawanie terminów do **Kalendarza Google** i zadań do **Google Tasks**.
- **Zakładki do podręcznika (Skul.pl):** w ustawieniach przedmiotu możesz otworzyć swój podręcznik we wbudowanej przeglądarce i zapisać jego adres. Gdy AI rozpozna w lekcji numery zadań, otworzysz je bezpośrednio z notatki (aplikacja zapisuje wyłącznie Twoje zakładki URL, bez automatycznego pobierania treści w tle).
- **Zgłaszanie błędów z zachowaniem prywatności:** w ekranie *O aplikacji* znajdziesz przycisk **„Eksportuj anonimowe logi sesji”**, który tworzy lokalny plik `.txt` bez treści notatek, tokenów, adresów e-mail i ścieżek użytkownika.

---

## Prywatność, bezpieczeństwo i informacje prawne

- **Prywatność i brak zapisywania treści na serwerze:** transkrypcja mowy odbywa się lokalnie na iPhonie (WhisperKit / CoreML), a nagrania audio są szyfrowane sprzętowo i trwale kasowane po transkrypcji. Serwer pośredniczący Notescrib API (Cloudflare Workers) przetwarza wyłącznie tekst w pamięci RAM i zapisuje jedynie anonimowy licznik dziennego limitu oraz status planu dla identyfikatora konta Google (`sub`). Zero trackerów i SDK reklamowych.
- **Bezpieczne przechowywanie na urządzeniu:** token Google OAuth trafia wyłącznie do **iOS Keychain** (`ThisDeviceOnly`).
- **Legalność nagrywania i dozwolony użytek:** przed rozpoczęciem nagrywania lekcji lub wykładu użytkownik zobowiązany jest uzyskać wymagane zgody (w szczególności prowadzącego) i przestrzegać statutu szkoły lub regulaminu uczelni. Notatki mogą być wykorzystywane wyłącznie na własne potrzeby edukacyjne.
- **Zastrzeżenie AI (AI Disclaimer):** transkrypcja mowy, notatki, wzory, oceny dokładności, terminy sprawdzianów i prace domowe są generowane przez modele AI, które mogą popełniać błędy. Zawsze sprawdzaj je z podręcznikiem i materiałami z lekcji.
- **Plany i limity:** generowanie AI podlega dziennemu limitowi na konto Google (reset o północy czasu polskiego) oraz limitowi jednego aktywnego urządzenia jednocześnie. Twórca zastrzega sobie prawo do zmiany limitów i oferty planów.
- **Wiek użytkownika:** samodzielne korzystanie jest przeznaczone dla osób od 16. roku życia. Osoby młodsze mogą korzystać z aplikacji wyłącznie za wiedzą, zgodą i pod nadzorem rodzica lub opiekuna prawnego.
- **Google API Limited Use Disclosure:** *Notescrib's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.*
- **Brak powiązania (Non-affiliation Disclaimer):** Notescrib jest niezależnym projektem i nie jest w żaden sposób powiązany, wspierany, sponsorowany ani autoryzowany przez Apple Inc., Google LLC, Cloudflare Inc., Stripe Inc., GitHub Inc., Hugging Face Inc., Argmax Inc. (WhisperKit) ani właściciela serwisu Skul.pl. Wszelkie znaki towarowe należą do ich prawowitych właścicieli.
- **Licencja i wyłączenie gwarancji:** aplikacja udostępniana jest w stanie „takim, w jakim jest” (*as is*) do osobistego, niekomercyjnego użytku edukacyjnego. Twórca nie odpowiada za przerwy w działaniu ani zmiany cenników zewnętrznych dostawców (Google, Apple, Cloudflare, Stripe, GitHub, Hugging Face).
- **Pełne dokumenty prawne i kontakt:** [Regulamin](Regulamin.md) • [Polityka Prywatności](PolitykaPrywatnosci.md) • Kontakt: [stanislawtarganski131@gmail.com](mailto:stanislawtarganski131@gmail.com) (Stanisław Targański)

## Feedback: https://forms.gle/ECpa2JawRMq6Xufy5

Copyright (c) 2026 Stanisław Targański. Wszelkie prawa zastrzeżone.

LICENCJA UŻYTKOWNIKA KOŃCOWEGO (NOTESCRIB)

1. Własność projektu
Aplikacja Notescrib, jej pliki instalacyjne, grafika, ikona, układ, teksty oraz powiązane pliki w tym repozytorium stanowią wyłączną własność autora (Stanisław Targański) i są chronione prawem autorskim.

2. Na co ta licencja pozwala
Autor udziela bezpłatnej, niewyłącznej zgody wyłącznie na pobieranie, instalowanie i korzystanie z aplikacji Notescrib na własny, prywatny i niekomercyjny użytek edukacyjny.

3. Czego NIE wolno robić bez pisemnej zgody autora
- Kopiować, modyfikować ani tworzyć przeróbek aplikacji lub plików z tego repozytorium.
- Rozbierać aplikacji na części ani próbować odtwarzać jej wewnętrznego kodu.
- Sprzedawać aplikacji, pobierać za nią opłat ani wykorzystywać jej w celach komercyjnych.
- Udostępniać plików aplikacji na innych stronach, serwerach lub w innych sklepach z aplikacjami (dozwolone jest wyłącznie linkowanie do oficjalnego repozytorium projektu).
- Używać nazwy „Notescrib” ani jej ikony do oznaczania własnych projektów lub produktów.

4. Brak gwarancji
Aplikacja udostępniana jest w stanie „takim, w jakim jest”, bez jakichkolwiek gwarancji. Korzystanie z niej podlega dodatkowo dokumentom Regulamin.md oraz PolitykaPrywatnosci.md.

---

English summary:
Copyright (c) 2026 Stanisław Targański. All rights reserved.
Notescrib is proprietary freeware for personal, non-commercial educational use only. Copying, modifying, reverse engineering, redistributing, selling, or using the app name and branding without explicit written permission from the author is strictly prohibited.
