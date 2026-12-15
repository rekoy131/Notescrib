# Polityka Prywatności aplikacji mobilnej „Notescrib”

Twórca / Administrator kontaktu: Stanisław Targański • Kontakt: stanislawtarganski131@gmail.com • Data wejścia w życie: 15 grudnia 2026 r. • Wersja aplikacji: 0.32.11 i nowsze

## § 1. Zasada naczelna: brak własnego serwera i brak zbierania danych
1. Twórcą aplikacji mobilnej Notescrib (dalej: „Aplikacja”) jest Stanisław Targański, kontakt e-mail: stanislawtarganski131@gmail.com (dalej: „Twórca”).
2. Aplikacja została zaprojektowana w duchu Privacy by Design w architekturze w 100% lokalnej (client-side / model BYOK). Twórca nie utrzymuje żadnego własnego serwera backendowego i nie zbiera, nie przechowuje, nie odczytuje ani nie sprzedaje żadnych nagrań audio, transkrypcji, notatek, planów lekcji, kluczy API ani danych osobowych Użytkowników.
3. Aplikacja ma zero zewnętrznych zależności analitycznych i reklamowych: nie zawiera Google Analytics, Firebase, Meta SDK, żadnych trackerów ani nie odczytuje identyfikatora reklamowego IDFA.
4. W odniesieniu do danych przechowywanych lokalnie na urządzeniu Użytkownika oraz przesyłanych bezpośrednio do wybranych przez niego dostawców (Google) Twórca nie pełni roli administratora danych osobowych ani podmiotu przetwarzającego w rozumieniu RODO.
5. Twórca staje się administratorem danych osobowych wyłącznie w przypadku dobrowolnego kontaktu e-mailowego Użytkownika (np. zgłoszenie błędu lub reklamacja). Podstawą przetwarzania adresu e-mail i treści wiadomości jest wówczas prawnie uzasadniony interes Twórcy polegający na obsłudze korespondencji (art. 6 ust. 1 lit. f RODO). Dane te są usuwane po zakończeniu sprawy (nie później niż po 12 miesiącach, chyba że dłuższy okres wynika z przepisów prawa).

## § 2. Dane przechowywane wyłącznie lokalnie na urządzeniu
Wszystkie dane tworzone w Aplikacji pozostają wyłącznie w pamięci iPhone'a, chyba że Użytkownik sam włączy opcjonalną kopię na Dysku Google lub zapis w wybranym folderze iCloud Drive:

- **Nagrania audio (.m4a, mono 16 kHz):** `Application Support/Recordings/` — szyfrowanie sprzętowe iOS (`completeUntilFirstUserAuthentication`). Retencja: tymczasowo — automatyczne i trwałe usunięcie natychmiast po zapisaniu niepustej transkrypcji w bazie lokalnej.
- **Notatki Markdown, transkrypcje, oceny AI, terminy, prace domowe, plan lekcji:** lokalna baza SwiftData (SQLite w sandboxie) — szyfrowanie systemowe iOS. Retencja: do czasu ręcznego usunięcia przez Użytkownika lub odinstalowania Aplikacji.
- **Klucz Gemini API, token Google OAuth, opcjonalny token GitHub:** iOS Keychain (`ThisDeviceOnly`) — sprzętowy pęk kluczy iOS (nie opuszcza urządzenia). Retencja: do czasu wylogowania, usunięcia klucza w Aplikacji lub odinstalowania Aplikacji.
- **Lokalny model transkrypcji (WhisperKit / CoreML):** `Application Support/WhisperModels/` — pliki modelu pobrane jednorazowo do pracy w 100% offline na urządzeniu. Retencja: do czasu usunięcia w Ustawieniach lub odinstalowania Aplikacji.
- **Ustawienia, liczniki tokenów AI, zakładki URL Skul.pl:** UserDefaults (lokalnie) — sandbox systemowy iOS. Retencja: do wyzerowania ustawień lub odinstalowania Aplikacji.
- **Opcjonalna kopia lokalna (.md):** folder wybrany przez Użytkownika (Pliki / iCloud Drive) — zarządzane przez Użytkownika / iCloud. Retencja: aktualizowane przy edycji, usuwane z folderu przy usunięciu notatki.

## § 3. Przepływ danych do podmiotów trzecich (zewnętrzne API)
Transkrypcja mowy odbywa się **w 100% lokalnie na iPhonie** (WhisperKit / CoreML) — pliki audio **nigdy nie są wysyłane do internetu**. Pozostała komunikacja sieciowa odbywa się bezpośrednio z urządzenia Użytkownika do serwerów zewnętrznych dostawców przez szyfrowane połączenie HTTPS (TLS). Ponieważ Google LLC ma siedzibę w USA, korzystanie z jego usług wiąże się z przekazywaniem tekstu poza Europejski Obszar Gospodarczy (EOG) na zasadach określonych przez Google.

1. **Transkrypcja lokalna (WhisperKit / Hugging Face — jednorazowe pobranie modelu):** Nagrania głosu są przetwarzane wyłącznie na procesorze/Neural Engine iPhone'a (offline). Do pierwszego pobrania wybranego modelu CoreML Aplikacja pobiera statyczne pliki z repozytorium `argmaxinc/whisperkit-coreml` (Hugging Face) — nie wysyła przy tym żadnych danych osobowych ani nagrań Użytkownika.
2. **Google LLC — Gemini API (generowanie notatek i pigułek):** Aplikacja wysyła tekst transkrypcji (lub wybranych notatek), datę lekcji, nazwę przedmiotu oraz klucz API Użytkownika pod adres `generativelanguage.googleapis.com`. **Ważne (Free Tier vs Paid Tier):** w darmowym planie Google AI Studio Google zastrzega sobie prawo do wykorzystywania przesyłanych promptów i odpowiedzi do ulepszania swoich modeli (w tym przeglądu przez recenzentów ludzkich). W planach płatnych (Tier 1+) dane nie są wykorzystywane do trenowania modeli. Korzystając z planu darmowego, nie przesyłaj danych osobowych ani wrażliwych (warunki: https://ai.google.dev/gemini-api/terms).
3. **Google LLC — integracja z kontem Google (OAuth 2.0 + PKCE, w 100% opcjonalna):** Logowanie jest dobrowolne. Aplikacja prosi wyłącznie o 3 zakresy uprawnień: (a) Dysk Google (`drive.file`) — dostęp wyłącznie do plików utworzonych przez samą Aplikację (`notescrib/<Przedmiot>/...` oraz `notescrib/Usunięte/...`, gdzie usunięte notatki są automatycznie kasowane po 30 dniach), (b) Kalendarz Google (`calendar.events`) — zapis wykrytych sprawdzianów na kliknięcie oraz odczyt wydarzeń czasowych na żądanie przy imporcie planu lekcji (wydarzenia całodniowe są pomijane), (c) Google Tasks (`tasks`) — zapis prac domowych na domyślnej liście zadań na kliknięcie.
4. **Apple Inc. — EventKit (Kalendarz Apple i Przypomnienia Apple, opcjonalne):** Przetwarzanie odbywa się lokalnie przez systemowe API iOS (zapis sprawdzianów write-only, odczyt wydarzeń wyłącznie na żądanie przy imporcie planu lekcji, zapis prac domowych w Przypomnieniach). Dane trafiają wyłącznie do lokalnych aplikacji Użytkownika (oraz jego iCloud).
5. **Skul.pl (opcjonalne zakładki):** Aplikacja działa jak standardowa przeglądarka (`WKWebView`) i zapisuje lokalnie na urządzeniu wyłącznie adresy URL stron podręczników i zadań otwartych ręcznie przez Użytkownika. Nie wykonuje automatycznego scrapingu ani crawlowania.
6. **GitHub Inc. (opcjonalne sprawdzanie aktualizacji):** Aplikacja może sprawdzać dostępność nowych wersji (`api.github.com`) raz na 6 godzin lub ręcznie. Nie wysyła żadnych danych osobowych Użytkownika (jedynie standardowe zapytanie HTTPS i opcjonalny token odczytu). Funkcję można wyłączyć w Ustawieniach.

## § 4. Zgodność z Google API Services User Data Policy (Limited Use)
Korzystanie przez aplikację Notescrib z informacji otrzymanych z interfejsów Google API oraz ich przekazywanie do innych aplikacji jest w pełni zgodne z polityką Google API Services User Data Policy, w tym z wymogami ograniczonego użycia (Limited Use requirements). Dane z Google API służą wyłącznie do świadczenia funkcji widocznych dla Użytkownika na jego urządzeniu i nigdy nie są sprzedawane, wykorzystywane w celach reklamowych ani przekazywane do trenowania uogólnionych modeli sztucznej inteligencji.

**Google API Limited Use Disclosure (wymagane przez Google OAuth Verification):**
Notescrib's use and transfer to any other app of information received from Google APIs will adhere to the Google API Services User Data Policy (https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## § 5. Prywatność osób małoletnich
Aplikacja nie zbiera danych osobowych na rzecz Twórcy. Ze względu na korzystanie z zewnętrznych usług AI i chmury, osoby poniżej 16. roku życia mogą korzystać z Aplikacji wyłącznie za wiedzą i zgodą rodzica lub opiekuna prawnego.

## § 6. Kontrola nad danymi i prawa Użytkownika
1. Ponieważ wszystkie dane są przechowywane wyłącznie pod kontrolą Użytkownika, w każdej chwili możesz: usunąć pojedyncze notatki, klucze API lub wyzerować ustawienia bezpośrednio w Aplikacji; cofnąć uprawnienia Aplikacji do konta Google w panelu https://myaccount.google.com/permissions; cofnąć dostęp do mikrofonu, Kalendarza Apple i Przypomnień w Ustawieniach systemu iOS; trwale usunąć wszystkie lokalne dane poprzez odinstalowanie Aplikacji.
2. W odniesieniu do danych przetwarzanych przez Google LLC swoje prawa wynikające z RODO realizujesz bezpośrednio wobec tego podmiotu.
3. W zakresie ewentualnej korespondencji e-mailowej kierowanej do Twórcy przysługuje Ci prawo dostępu do danych, ich sprostowania, usunięcia, ograniczenia przetwarzania, wniesienia sprzeciwu oraz prawo wniesienia skargi do Prezesa Urzędu Ochrony Danych Osobowych (UODO, ul. Stawki 2, 00-193 Warszawa).

## § 7. Przyszły rozwój i brak telemetrii
W obecnej wersji Aplikacja nie zbiera żadnych danych diagnostycznych ani analitycznych (zgodnie z deklaracją App Store: Data Not Collected). Jeśli w przyszłych wersjach Twórca wprowadzi anonimowe raporty awarii (bez treści notatek i kluczy API), opcjonalną telemetrię produktową (wymagającą odrębnej zgody opt-in w Ustawieniach) lub płatny plan subskrypcyjny z własnym serwerem, niniejsza Polityka Prywatności zostanie zaktualizowana przed uruchomieniem tych funkcji, a Użytkownik zostanie o tym wyraźnie poinformowany.

## § 8. Zmiany Polityki Prywatności
Twórca może aktualizować niniejszą Politykę w przypadku zmian technicznych w Aplikacji lub zmian przepisów prawa. Aktualna wersja Polityki Prywatności jest zawsze dostępna w Aplikacji (ekran „O aplikacji”) oraz na oficjalnej stronie internetowej projektu Notescrib.

Twórca aplikacji Notescrib: Stanisław Targański • Kontakt: stanislawtarganski131@gmail.com
