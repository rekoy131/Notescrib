# Polityka Prywatności aplikacji mobilnej „Notescrib”

Administrator danych: Stanisław Targański • Kontakt: stanislawtarganski131@gmail.com • Data wejścia w życie: 22 grudnia 2026 r. • Wersja aplikacji: 0.33.0 i nowsze

## § 1. Administrator danych i podstawowe zasady przetwarzania
1. Administratorem danych osobowych przetwarzanych w związku z działaniem aplikacji mobilnej „Notescrib” (dalej: „Aplikacja”) oraz serwera pośredniczącego Notescrib API jest Stanisław Targański, kontakt e-mail: stanislawtarganski131@gmail.com (dalej: „Administrator”).
2. Aplikacja przetwarza nagrania głosowe wyłącznie lokalnie na urządzeniu Użytkownika (offline). Pliki audio nie są przesyłane na serwery Administratora ani do podmiotów trzecich.
3. Serwer pośredniczący Notescrib API (uruchomiony w infrastrukturze Cloudflare Workers i bazie D1) służy wyłącznie do weryfikacji tożsamości konta Google, obsługi dziennych limitów generowań, weryfikacji statusu subskrypcji, egzekwowania zasady jednego aktywnego urządzenia oraz przekazywania zapytań tekstowych do Google Gemini API. Serwer nie zapisuje ani nie archiwizuje treści transkrypcji ani wygenerowanych notatek.
4. Aplikacja nie korzysta z zewnętrznych narzędzi analitycznych ani reklamowych (brak Google Analytics, Firebase, Meta SDK, kodów śledzących oraz dostępu do identyfikatora reklamowego IDFA).

## § 2. Dane przechowywane lokalnie na urządzeniu Użytkownika
Treści edukacyjne Użytkownika przechowywane są wyłącznie w pamięci jego iPhone'a, o ile Użytkownik samodzielnie nie uruchomi opcjonalnej synchronizacji z Dyskiem Google lub zapisu w wybranym folderze aplikacji Pliki / iCloud Drive:

- **Nagrania audio (.m4a, mono 16 kHz):** katalog `Application Support/Recordings/`, chroniony szyfrowaniem sprzętowym iOS (`completeUntilFirstUserAuthentication`). Plik audio jest automatycznie i trwale usuwany niezwłocznie po zakończeniu transkrypcji, również w razie wystąpienia błędu.
- **Notatki Markdown, surowe transkrypcje, oceny dokładności AI, wykryte terminy, prace domowe, przedmioty i plan lekcji:** lokalna baza SwiftData (SQLite w sandboxie aplikacji), chroniona szyfrowaniem systemowym iOS. Przechowywane do czasu ręcznego usunięcia przez Użytkownika lub odinstalowania Aplikacji.
- **Token odświeżania Google OAuth, opcjonalny token GitHub oraz losowy identyfikator instalacji (`notescrib_device_id`):** sprzętowy pęk kluczy iOS Keychain (`ThisDeviceOnly`), bez synchronizacji między urządzeniami. Przechowywane do czasu wylogowania, usunięcia klucza lub odinstalowania Aplikacji.
- **Lokalny model rozpoznawania mowy (WhisperKit / CoreML):** katalog `Application Support/WhisperModels/`, pobierany jednorazowo do pracy offline. Przechowywany do czasu usunięcia w Ustawieniach lub odinstalowania Aplikacji.
- **Ustawienia, lokalny cache stanu limitu i planu, techniczne liczniki tokenów, wyświetlany w ustawieniach adres e-mail konta Google oraz zakładki URL serwisu Skul.pl:** lokalna pamięć `UserDefaults` w sandboxie iOS. Przechowywane do wyzerowania ustawień, wylogowania lub odinstalowania Aplikacji.
- **Opcjonalna kopia lokalna notatek (.md):** folder wskazany przez Użytkownika w aplikacji Pliki lub iCloud Drive, zarządzany bezpośrednio przez Użytkownika.

## § 3. Dane przetwarzane przez serwer Notescrib API
W związku z korzystaniem z Aplikacji serwer Notescrib API przetwarza wyłącznie minimalny zakres danych technicznych i rozliczeniowych:

1. **Uwierzytelnienie konta Google:** przy każdym żądaniu do API serwer weryfikuje kryptograficznie token tożsamości Google (`id_token`), odczytując z niego niepowtarzalny identyfikator konta (`sub`) oraz — wyłącznie przy inicjowaniu płatności Stripe — adres e-mail konta. Podstawą przetwarzania jest wykonanie umowy (art. 6 ust. 1 lit. b RODO).
2. **Dzienne limity generowań AI:** w bazie D1 zapisywany jest wyłącznie identyfikator `sub`, bieżąca data w strefie czasowej `Europe/Warsaw`, liczba wykorzystanych w danym dniu generowań oraz znacznik czasu aktualizacji. Podstawą jest wykonanie umowy oraz prawnie uzasadniony interes Administratora polegający na ochronie infrastruktury przed nadużyciami (art. 6 ust. 1 lit. b i f RODO). Wpisy liczników dziennych przechowywane są nie dłużej niż 90 dni.
3. **Obsługa subskrypcji Notescrib Pro:** w przypadku zakupu lub zarządzania subskrypcją w bazie D1 zapisywany jest identyfikator `sub`, nazwa aktywnego planu (`free` albo `pro`), status subskrypcji, techniczne identyfikatory nadane przez Stripe (`stripe_customer_id`, `stripe_subscription_id`), data zakończenia bieżącego okresu rozliczeniowego oraz data aktualizacji. Podstawą jest wykonanie umowy oraz wypełnienie obowiązków prawnych związanych z rozliczeniami (art. 6 ust. 1 lit. b i c RODO). Dane te przechowywane są przez okres trwania subskrypcji, a po jej zakończeniu — przez czas wymagany przepisami podatkowymi oraz do upływu terminu przedawnienia ewentualnych roszczeń.
4. **Przypisanie konta do jednego urządzenia:** w bazie D1 zapisywany jest identyfikator `sub`, losowy identyfikator instalacji (`device_id` generowany w iOS Keychain), oznaczenie modelu urządzenia (np. „iPhone 15 Pro”, bez indywidualnej nazwy nadanej telefonowi przez Użytkownika), czas ostatniej aktywności oraz miesięczny licznik przełączeń urządzenia. Podstawą jest wykonanie umowy i prawnie uzasadniony interes Administratora w postaci przeciwdziałania współdzieleniu kont (art. 6 ust. 1 lit. b i f RODO). Dane przechowywane są przez okres aktywności konta w Aplikacji.
5. **Przetwarzanie tekstu w pamięci operacyjnej:** tekst transkrypcji lub wybranych notatek, nazwa przedmiotu oraz data lekcji przesyłane do generowania notatek przetwarzane są wyłącznie tymczasowo w pamięci operacyjnej (RAM) serwera na czas wykonania zapytania do Google Gemini API. Treści te nie są zapisywane w bazie D1 ani w logach serwera.

## § 4. Odbiorcy danych i podmioty trzecie
Cała komunikacja sieciowa Aplikacji odbywa się przez szyfrowane połączenie HTTPS (TLS). Korzystanie z usług dostawców mających siedzibę w Stanach Zjednoczonych (Cloudflare, Google, Stripe, GitHub, Hugging Face) wiąże się z przekazywaniem danych poza Europejski Obszar Gospodarczy (EOG), realizowanym na podstawie decyzji stwierdzającej odpowiedni stopień ochrony (EU–US Data Privacy Framework) lub standardowych klauzul umownych (SCC).

1. **Cloudflare, Inc. (hosting Notescrib API i baza D1):** podmiot przetwarzający, zapewniający infrastrukturę techniczną serwera pośredniczącego i bazy liczników.
2. **Google LLC — Gemini API (generowanie, rozszerzanie i łączenie notatek):** serwer Notescrib API przekazuje do Google Gemini API tekst transkrypcji lub wybranych notatek, datę lekcji oraz nazwę przedmiotu. Zasady przetwarzania danych przez Google zależą od aktualnego poziomu rozliczeniowego API (szczegóły: https://ai.google.dev/gemini-api/terms): w płatnych planach API (Paid Tier) Google deklaruje brak wykorzystywania przesyłanych danych do trenowania modeli AI, natomiast w okresach korzystania z bezpłatnej puli Google AI Studio (Free Tier) Google zastrzega możliwość wykorzystania przesyłanych treści do ulepszania swoich usług i modeli. Z tego względu Użytkownik nie powinien zamieszczać w transkrypcjach ani notatkach przesyłanych do AI danych wrażliwych (szczególnych kategorii) ani danych osobowych osób trzecich.
3. **Stripe Payments Europe, Ltd. / Stripe, Inc. (płatności i subskrypcje):** operator płatności obsługujący plan Notescrib Pro (Stripe Checkout oraz Stripe Customer Portal). Przy rozpoczęciu płatności serwer przekazuje do Stripe identyfikator `sub` oraz adres e-mail konta Google w celu powiązania płatności z kontem i wystawienia potwierdzenia. Dane instrumentów płatniczych (karta, BLIK, Apple Pay) wprowadzane są bezpośrednio u operatora Stripe i nie są udostępniane Administratorowi.
4. **Google LLC — logowanie i opcjonalne usługi chmurowe (OAuth 2.0 + PKCE):**
- zakres podstawowy (`openid`, `email`) jest wymagany do zalogowania w Aplikacji, uzyskania zweryfikowanego `id_token` oraz wyświetlenia adresu e-mail lokalnie w Ustawieniach;
- zakresy chmurowe są w pełni dobrowolne i wymagają osobnej zgody Użytkownika: Dysk Google (`drive.file` — dostęp wyłącznie do plików utworzonych przez Aplikację w folderach `notescrib/<Przedmiot>` oraz `notescrib/Usunięte`, z automatycznym usuwaniem plików z kosza po 30 dniach), Kalendarz Google (`calendar.events` — zapis wykrytych sprawdzianów na polecenie Użytkownika oraz jednorazowy odczyt wydarzeń przy imporcie planu lekcji) i Google Tasks (`tasks` — zapis prac domowych na polecenie Użytkownika).
5. **Hugging Face, Inc. (pobranie modelu transkrypcji):** przy pierwszym uruchomieniu lokalnej transkrypcji Aplikacja pobiera statyczne pliki modelu CoreML z publicznego repozytorium `argmaxinc/whisperkit-coreml`, bez przesyłania danych osobowych ani nagrań.
6. **Apple Inc. — EventKit (opcjonalne):** zapis sprawdzianów w Kalendarzu Apple, import planu lekcji oraz zapis prac domowych w Przypomnieniach odbywają się lokalnie poprzez systemowe API iOS.
7. **Skul.pl (opcjonalne zakładki):** wbudowana przeglądarka (`WKWebView`) zapisuje lokalnie na urządzeniu wyłącznie adresy URL stron podręczników i zadań otwartych ręcznie przez Użytkownika.
8. **GitHub, Inc. oraz źródło aktualizacji SideStore / AltStore Classic (opcjonalne):** sprawdzanie dostępności nowej wersji Aplikacji odbywa się bez przekazywania danych osobowych i może zostać wyłączone w Ustawieniach.
9. **Korespondencja e-mailowa i reklamacje:** w razie kontaktu na adres stanislawtarganski131@gmail.com Administrator przetwarza adres e-mail i treść wiadomości w celu udzielenia odpowiedzi lub rozpatrzenia reklamacji (art. 6 ust. 1 lit. b, c lub f RODO) przez okres do 12 miesięcy po zakończeniu sprawy, chyba że dłuższe przechowywanie wynika z przepisów prawa.

## § 5. Zgodność z Google API Services User Data Policy (Limited Use)
Wykorzystywanie przez Aplikację danych uzyskanych za pośrednictwem interfejsów Google API oraz ich ewentualne przekazywanie do innych aplikacji podlega w pełni zasadom Google API Services User Data Policy, w tym wymogom ograniczonego użycia (Limited Use requirements). Dane uzyskane z Google API służą wyłącznie realizacji widocznych dla Użytkownika funkcji Aplikacji i nie są sprzedawane, wykorzystywane w celach reklamowych ani przekazywane do trenowania uogólnionych modeli sztucznej inteligencji.

**Google API Limited Use Disclosure:**
Notescrib's use and transfer to any other app of information received from Google APIs will adhere to the Google API Services User Data Policy (https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## § 6. Prywatność osób małoletnich
Aplikacja przeznaczona jest do samodzielnego korzystania przez osoby, które ukończyły 16. rok życia. Osoby młodsze mogą korzystać z Aplikacji wyłącznie za zgodą i pod nadzorem rodzica lub opiekuna prawnego (art. 8 RODO).

## § 7. Kontrola nad danymi i prawa Użytkownika
1. Użytkownik może w każdej chwili samodzielnie: usunąć wybrane notatki lub wylogować się w Aplikacji; cofnąć dostęp Aplikacji do konta Google pod adresem https://myaccount.google.com/permissions; cofnąć uprawnienia do mikrofonu, Kalendarza i Przypomnień w Ustawieniach systemu iOS; zarządzać subskrypcją w Stripe Customer Portal; usunąć wszystkie dane lokalne poprzez odinstalowanie Aplikacji.
2. W odniesieniu do danych przetwarzanych przez Administratora Użytkownikowi przysługuje prawo dostępu do danych, ich sprostowania, usunięcia, ograniczenia przetwarzania, przenoszenia danych (w zakresie przetwarzania na podstawie umowy), wniesienia sprzeciwu wobec przetwarzania opartego na prawnie uzasadnionym interesie oraz wniesienia skargi do Prezesa Urzędu Ochrony Danych Osobowych (UODO).
3. Wnioski dotyczące realizacji praw z RODO (w tym żądanie usunięcia danych powiązanych z identyfikatorem `sub` w bazie serwera) należy kierować na adres: stanislawtarganski131@gmail.com.

## § 8. Logi diagnostyczne i brak telemetrii
Aplikacja nie przesyła automatycznie żadnych raportów awarii ani danych telemetrycznych. Funkcja „Eksportuj anonimowe logi sesji” generuje lokalny plik tekstowy wyłącznie na żądanie Użytkownika, automatycznie usuwając z niego tokeny, klucze, adresy e-mail, ścieżki systemowe oraz nie zawierając treści notatek ani transkrypcji.

## § 9. Zmiany Polityki Prywatności
Administrator może aktualizować niniejszą Politykę Prywatności w razie zmian technicznych w Aplikacji, zmian dostawców usług lub zmian przepisów prawa. O istotnych zmianach Użytkownik zostanie poinformowany bezpośrednio w Aplikacji.

Administrator danych: Stanisław Targański • Kontakt: stanislawtarganski131@gmail.com
