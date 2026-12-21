<div align="center">

<img src="icon.png" alt="Notescrib icon" width="128" height="128" style="border-radius: 28px;" />

# Notescrib

**Prywatny asystent nauki na iPhone'a: zamienia wykłady, korepetycje i notatki głosowe w uporządkowane notatki Markdown — z transkrypcją 100% na telefonie i bez własnego serwera.**

[![Dodaj do SideStore](https://img.shields.io/badge/Dodaj%20do-SideStore-2563EB?style=for-the-badge)](https://rekoy131.github.io/Notescrib/?app=sidestore)
[![Dodaj do AltStore Classic](https://img.shields.io/badge/Dodaj%20do-AltStore%20Classic-6366F1?style=for-the-badge)](https://rekoy131.github.io/Notescrib/?app=altstore)<br>
<sub>Wymaga <b>SideStore</b> lub <b>AltStore Classic</b> (nie działa w unijnym AltStore PAL)</sub><br><br>
![iOS 17+](https://img.shields.io/badge/iOS-17%2B-000000?style=flat-square&logo=apple)
![Privacy by Design](https://img.shields.io/badge/Prywatno%C5%9B%C4%87-100%25%20lokalnie-22C55E?style=flat-square)
![Zero Trackers](https://img.shields.io/badge/Trackery%20i%20reklamy-0-10B981?style=flat-square)
![Version](https://img.shields.io/badge/Wersja-0.32.22-6366F1?style=flat-square)

</div>

---

**Notescrib** to natywna aplikacja na iPhone'a (iOS 17+), zaprojektowana z myślą o prywatności (*Privacy by Design*). Pomaga studentom, uczniom (w tym osobom mającym trudność z jednoczesnym słuchaniem i szybkim notowaniem), uczestnikom korepetycji oraz osobom uczącym się samodzielnie zamieniać wykłady, własne podsumowania głosowe i lekcje (nagrywane za zgodą prowadzącego) w przejrzyste notatki do nauki.

### Dlaczego Notescrib szanuje Twoją prywatność?
- **Głos nigdy nie opuszcza telefonu:** transkrypcja odbywa się w **100% lokalnie na iPhonie (WhisperKit / CoreML)**, a plik audio jest trwale usuwany dopiero po pomyślnym zapisaniu pełnowartościowej transkrypcji — w aplikacji zostaje wyłącznie czysta notatka tekstowa.
- **Zero własnych serwerów i zero trackerów:** aplikacja działa lokalnie na Twoim iPhonie w modelu **BYOK** (*Bring Your Own Key* — potrzebujesz wyłącznie **1 klucza Google Gemini**). Twórca nie zbiera, nie widzi i nie przechowuje Twoich nagrań, notatek ani kluczy API.
- **Pełna kontrola nad chmurą:** opcjonalna kopia na Dysku Google obejmuje wyłącznie pliki utworzone przez samą aplikację, a integracja z Kalendarzem i Zadaniami (Apple oraz Google) działa tylko wtedy, gdy ją włączysz.

---

## Jak zacząć w 3 minuty

1. **Zainstaluj aplikację na iPhonie (iOS 17+):**
   - **Przez źródło (zalecane):** kliknij **Dodaj do SideStore** lub **Dodaj do AltStore Classic** na górze strony (albo wklej ręcznie link `https://raw.githubusercontent.com/rekoy131/Notescrib/main/source.json` w zakładce *Sources → +*).
   - **Ręcznie przez plik `.ipa`:** pobierz najnowszą wersję z zakładki **Releases** i zainstaluj ją przez **SideStore** lub **AltStore Classic** (w *Ustawienia → Aktualizacje* możesz wybrać pobieranie z GitHuba lub automatyczne źródło SideStore / AltStore Classic).
   - *Uwaga dla użytkowników z UE:* aplikacja nie działa w **AltStore PAL**. Jeśli masz na telefonie AltStore PAL, przycisk AltStore może otworzyć złą wersję sklepu — skorzystaj wtedy z **SideStore** albo skopiuj link ręcznie do **AltStore Classic**.
2. **Zaakceptuj dokumenty przy pierwszym uruchomieniu:** zapoznaj się z [**Regulaminem**](Regulamin.md) oraz [**Polityką Prywatności**](PolitykaPrywatnosci.md) (osoby poniżej 16. roku życia mogą korzystać z aplikacji wyłącznie za wiedzą i zgodą rodzica lub opiekuna prawnego).
3. **Skonfiguruj AI (w Ustawienia → AI i klucze API):**
   - **Pobierz lokalny model Whisper** (jednorazowo, do wyboru: lekki `base` ~145 MB, zalecany `small` ~450 MB lub `large-v3-turbo` ~632 MB) — od tej pory transkrypcja mowy działa w 100% offline na telefonie, bez żadnych zewnętrznych kont ani kluczy do transkrypcji.
   - **Dodaj 1 klucz — Gemini API Key** ([aistudio.google.com](https://aistudio.google.com)) do tworzenia i rozszerzania notatek.
   - *Ważne:* klucz zapisuje się wyłącznie w bezpiecznym pęku **iOS Keychain** na Twoim telefonie. Jeśli korzystasz z darmowego planu **Gemini Free Tier**, pamiętaj, że Google może używać przesyłanych tekstów do ulepszania swoich modeli — nie przesyłaj wtedy danych osobowych ani wrażliwych.
4. **Nagraj pierwszą lekcję lub dyktuj notatkę:** pamiętaj, aby przed nagrywaniem zajęć uzyskać zgodę nauczyciela lub wykładowcy (w zakładce *Nagrywaj* znajdziesz gotową kartę **„Informacja dla nauczyciela / wykładowcy”**, którą możesz pokazać prowadzącemu).

---

## Co potrafi Notescrib?

| Obszar | Jak pomaga w nauce |
| :--- | :--- |
| **Nagrywanie i transkrypcja** | Działa w tle i przy zablokowanym ekranie, pilnuje bloków **45 min (±1 min)**, wznawia się po telefonach, transkrybuje 100% offline na iPhonie z paskiem postępu `%` i zachowuje audio aż do pełnego sukcesu |
| **Inteligentne AI (Free Tier)** | Automatyczny selektor dobiera najoszczędniejszy model Google (Gemini 3.5/3.1/2.5 Flash-Lite, 3.6/3.8 Flash, Gemma 4) z płynnym przełączaniem awaryjnym przy przeciążeniach i limitach oraz wyborem ręcznym w Ustawieniach |
| **Skrót i rozszerzanie AI** | Pierwsza notatka to oszczędny skrót ze wszystkimi funkcjami (wzory, terminy, zadania, dokładność), a w menu **`•••`** opcja **„Rozszerz notatkę (AI)”** rozwija wybrane etapy: *Teorię*, *Wzory i schematy* lub *Pytania kontrolne* |
| **Nauka przed sprawdzianem** | Natywny czytnik ze wzorami LaTeX, klikalnymi zadaniami domowymi (`[ ]` → `[x]`), **Pigułką przed sprawdzianem** łączącą kilka lekcji oraz eksportem do **PDF / MD / TXT** |
| **Kalendarz i zadania** | Wykryte sprawdziany i prace domowe dodasz 1 kliknięciem do **Kalendarza i Przypomnień Apple** lub **Kalendarza Google i Google Tasks** |
| **Plan lekcji** | Tygodniowy plan z przypomnieniami 1 min przed lekcją oraz jednorazowy import zajęć z **Kalendarza Apple** lub **Kalendarza Google** |
| **Kopie w chmurze** | Opcjonalna synchronizacja z **Dyskiem Google** (folder `notescrib/<Przedmiot>` + **30-dniowy kosz**) oraz kopia lokalna w aplikacji **Pliki / iCloud Drive** |
| **Zakładki (Skul.pl)** | Wbudowana przeglądarka do zapisywania własnych zakładek do podręcznika, działu i odwiedzonych zadań bez opuszczania notatki |

---

## Najważniejsze funkcje w szczegółach

### 1. Bezstresowe nagrywanie i transkrypcja na telefonie
> **Uwaga prawna:** Aplikacja jest neutralnym narzędziem technicznym (analogicznym do dyktafonu). Nagrywaj lekcje i wykłady wyłącznie za zgodą prowadzącego, zgodnie z regulaminem szkoły lub uczelni oraz na własny użytek edukacyjny.

- **Karta „Informacja dla nauczyciela / wykładowcy”:** dostępna jednym stuknięciem na ekranie *Nagrywaj* — w 3 dużych, czytelnych punktach wyjaśnia prowadzącemu, że głos nigdy nie opuszcza telefonu, jest natychmiast kasowany po transkrypcji, a notatki służą wyłącznie prywatnej nauce.
- **Lokalna transkrypcja offline (WhisperKit):** wybór spośród 3 modeli (`base`, `small`, `large-v3-turbo`), podgląd postępu w `%` na żywo podczas transkrypcji i generowania notatki, ochrona przed wygaszeniem ekranu oraz sprawdzanie wolnego miejsca na urządzeniu.
- **Bezpieczeństwo nagrania i ponawianie:** plik audio `.m4a` jest usuwany dopiero po zapisaniu kompletnej, czytelnej transkrypcji — w razie przerwania lub błędu nagranie zostaje na telefonie i możesz w każdej chwili wybrać **„Ponów transkrypcję”** w notatce.
- **Timer lekcyjny 45 min (±1 min) i bloki 2×45 min:** po zakończeniu 45-minutowej lekcji aplikacja automatycznie zapisuje część 1, wyłącza mikrofon na czas przerwy i pyta powiadomieniem, czy wznowić kolejną część do tej samej notatki.
- **Odporność na telefony i brak zasięgu:** przychodzące połączenie (nawet na zablokowanym ekranie) bezpiecznie wstrzymuje nagranie i wznawia je po rozłączeniu, a kolejka offline wznawia przetwarzanie automatycznie po powrocie do aplikacji lub odzyskaniu sieci.
- **Skróty iOS / Przycisk czynności:** uruchomienie nagrywania bieżącej lekcji z planu jednym naciśnięciem przycisku.

### 2. Przejrzyste notatki, inteligentny selektor AI i powtórki
- **Automatyczny selektor modeli Google Free Tier:** w trybie automatycznym aplikacja zaczyna od najoszczędniejszego modelu (`Gemini 3.5 Flash-Lite`), a w razie przeciążenia (`503`) lub wyczerpania limitu (`429`) automatycznie przełącza się na kolejny zdrowy model z własną pulą zapytań (`Gemini 3.1 Flash-Lite`, `3.6 Flash`, `2.5 Flash-Lite`, `3.8 Flash`, `Gemma 4`). W *Ustawienia → AI i klucze API → Zaawansowane AI* możesz przełączyć się na ręczny wybór modelu.
- **Oszczędny skrót + etapowe rozszerzanie w menu `•••`:** każda lekcja najpierw generuje się jako maksymalnie konkretny skrót (z korektą fonetyczną terminów szkolnych z kontekstu i wszystkimi funkcjami), a opcja **„Rozszerz notatkę (AI)”** w menu **`•••`** pozwala rozwinąć *Teorię i definicje*, *Wzory, przykłady i schematy* oraz *Pytania kontrolne*.
- **Czytelne wzory matematyczne i fizyczne:** równania oraz obliczenia wyświetlane są w estetycznych blokach matematycznych LaTeX zamiast nieczytelnego tekstu.
- **Pigułka przed sprawdzianem:** zaznacz kilka lekcji z jednego przedmiotu, a AI połączy je w jedną spójną notatkę powtórkową z najważniejszymi definicjami, wzorami i checklistą.
- **Edytor, klikalne zadania i pełna przejrzystość AI:** w czytniku odhaczasz prace domowe jednym stuknięciem, w edytorze dopisujesz własne uwagi z podglądem na żywo, a na dole każdej notatki widzisz użyty model AI, zużycie tokenów oraz informację o konieczności weryfikacji treści z podręcznikiem.

### 3. Plan lekcji, Apple, Google i wsparcie użytkowników
- **Wybór należy do Ciebie:** jeśli nie chcesz logować się kontem Google, wszystkie sprawdziany i prace domowe zapiszesz natywnie w **Kalendarzu Apple** i **Przypomnieniach Apple** na swoim iPhonie.
- **Środowisko Google (opcjonalne):** po jednorazowym połączeniu konta Google zyskujesz automatyczny zapis notatek na **Dysku Google** (z 30-dniowym koszem do przywracania usuniętych lekcji), dodawanie terminów do **Kalendarza Google** i zadań do **Google Tasks**.
- **Zakładki do podręcznika (Skul.pl):** w ustawieniach przedmiotu możesz otworzyć swój podręcznik w wbudowanej przeglądarce i zapisać jego adres. Gdy AI rozpozna w lekcji numery zadań, otworzysz je bezpośrednio z notatki (aplikacja zapisuje wyłącznie Twoje zakładki URL, bez automatycznego pobierania treści w tle).
- **Wygodne zgłaszanie błędów z zachowaniem prywatności:** w ekranie *O aplikacji* dostępny jest przycisk **„Eksportuj anonimowe logi sesji”**, który generuje lokalny plik `.txt` bez treści notatek, kluczy API, adresów e-mail i ścieżek użytkownika.

---

## Prywatność, bezpieczeństwo i informacje prawne

- **100% architektura lokalna (BYOK, brak serwera):** twórca aplikacji nie utrzymuje własnego serwera backendowego i nie zbiera żadnych danych osobowych, nagrań, transkrypcji, notatek ani telemetrii (zero zewnętrznych SDK analitycznych i reklamowych).
- **Bezpieczne przechowywanie na urządzeniu:** klucz Gemini API i token Google OAuth trafiają wyłącznie do **iOS Keychain** (`ThisDeviceOnly`). Transkrypcja mowy odbywa się w 100% lokalnie na iPhonie (WhisperKit / CoreML), a nagrania audio są szyfrowane sprzętowo i trwale kasowane natychmiast po pomyślnym zapisaniu transkrypcji.
- **Legalność nagrywania i dozwolony użytek:** przed rozpoczęciem nagrywania lekcji lub wykładu użytkownik zobowiązany jest uzyskać wymagane zgody (w szczególności prowadzącego) i przestrzegać statutu szkoły lub regulaminu uczelni; notatki mogą być wykorzystywane wyłącznie na własne potrzeby edukacyjne.
- **Zastrzeżenie AI (AI Disclaimer):** transkrypcja mowy, notatki, wzory, oceny dokładności, terminy sprawdzianów i prace domowe są generowane przez modele AI, które mogą popełniać błędy — należy je każdorazowo weryfikować z podręcznikiem i materiałami z lekcji.
- **Uwaga dot. Google Gemini Free Tier:** w darmowym planie Google AI Studio firma Google zastrzega sobie prawo do wykorzystywania przesyłanych promptów do ulepszania swoich modeli. Korzystając z planu darmowego, nie należy przesyłać danych osobowych ani wrażliwych.
- **Wiek użytkownika:** samodzielne korzystanie jest przeznaczone dla osób od 16. roku życia; osoby młodsze mogą korzystać z aplikacji wyłącznie za wiedzą, zgodą i pod nadzorem rodzica lub opiekuna prawnego.
- **Google API Limited Use Disclosure:** *Notescrib's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.*
- **Brak powiązania (Non-affiliation Disclaimer):** Notescrib jest niezależnym projektem i nie jest w żaden sposób powiązana, wspierana, sponsorowana ani autoryzowana przez Apple Inc., Google LLC, GitHub Inc., Hugging Face Inc., Argmax Inc. (WhisperKit) ani właściciela serwisu Skul.pl. Wszelkie znaki towarowe należą do ich prawowitych właścicieli.
- **Licencja i wyłączenie gwarancji:** aplikacja udostępniana jest w stanie „takim, w jakim jest” (*as is*) do osobistego, niekomercyjnego użytku edukacyjnego. Twórca nie odpowiada za przerwy w działaniu ani zmiany cenników zewnętrznych dostawców (Google, Apple, GitHub, Hugging Face).
- **Pełne dokumenty prawne i kontakt:** [Regulamin](Regulamin.md) • [Polityka Prywatności](PolitykaPrywatnosci.md) • Kontakt: [stanislawtarganski131@gmail.com](mailto:stanislawtarganski131@gmail.com) (Stanisław Targański)

## Feedback --> https://forms.gle/ECpa2JawRMq6Xufy5

Copyright (c) 2026 Stanisław Targański. Wszelkie prawa zastrzeżone.

LICENCJA UŻYTKOWNIKA KOŃCOWEGO — NOTESCRIB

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
