# Regulamin korzystania z aplikacji mobilnej „Notescrib”

Usługodawca: Stanisław Targański • Kontakt: stanislawtarganski131@gmail.com • Data wejścia w życie: 22 grudnia 2026 r. • Wersja aplikacji: 0.33.0 i nowsze

## § 1. Postanowienia ogólne i definicje
1. Niniejszy Regulamin określa zasady i warunki korzystania z aplikacji mobilnej „Notescrib” dla systemu iOS (dalej: „Aplikacja”), w tym świadczenia usług drogą elektroniczną przez Stanisława Targańskiego, kontakt e-mail: stanislawtarganski131@gmail.com (dalej: „Usługodawca”).
2. Aplikacja jest narzędziem technicznym wspomagającym naukę. Umożliwia nagrywanie dźwięku, lokalną zamianę mowy na tekst na urządzeniu Użytkownika (transkrypcja offline) oraz opracowywanie, rozszerzanie i łączenie notatek w formacie Markdown z wykorzystaniem modeli sztucznej inteligencji.
3. Transkrypcja dźwięku odbywa się wyłącznie lokalnie na urządzeniu Użytkownika. Generowanie notatek, ich rozszerzanie oraz tworzenie zestawień powtórkowych („Pigułka przed sprawdzianem”) realizowane jest za pośrednictwem serwera pośredniczącego Usługodawcy (Notescrib API), współpracującego z usługą Google Gemini API. Serwer pośredniczący nie utrwala ani nie przechowuje treści transkrypcji ani wygenerowanych notatek.
4. Przez Użytkownika rozumie się osobę fizyczną korzystającą z Aplikacji. Rozpoczęcie korzystania z Aplikacji i zalogowanie się do niej wymaga zapoznania się z Regulaminem oraz Polityką Prywatności i ich akceptacji.

## § 2. Wymagania techniczne, logowanie i wiek Użytkowników
1. Do prawidłowego działania Aplikacji niezbędne jest urządzenie iPhone z systemem iOS w wersji 17 lub nowszej, aktywne połączenie z siecią Internet oraz konto Google.
2. Zalogowanie się kontem Google jest warunkiem korzystania z Aplikacji i służy do uwierzytelnienia Użytkownika, weryfikacji aktywnego planu, rozliczania dziennego limitu generowań oraz obsługi przypisania konta do urządzenia.
3. Korzystanie z lokalnej transkrypcji mowy wymaga jednorazowego pobrania na urządzenie wybranego modelu rozpoznawania mowy (WhisperKit / CoreML) oraz zapewnienia odpowiedniej ilości wolnej pamięci.
4. Samodzielnie z Aplikacji mogą korzystać osoby, które ukończyły 16. rok życia. Osoby poniżej 16. roku życia mogą korzystać z Aplikacji wyłącznie za wiedzą, zgodą i pod nadzorem rodzica lub opiekuna prawnego, który akceptuje niniejszy Regulamin w ich imieniu i ponosi odpowiedzialność za sposób korzystania z Aplikacji, w tym za ewentualny zakup planu płatnego.

## § 3. Licencja i aktualizacje Aplikacji
1. Z chwilą zainstalowania Aplikacji Usługodawca udziela Użytkownikowi niewyłącznej, niezbywalnej i odwołalnej licencji na korzystanie z Aplikacji wyłącznie na urządzeniach pozostających pod kontrolą Użytkownika, na jego własny, prywatny i niekomercyjny użytek edukacyjny.
2. Użytkownik nie ma prawa kopiować, modyfikować, rozpowszechniać, dekompilować, dezasemblować ani poddawać Aplikacji inżynierii wstecznej, a także udostępniać jej odpłatnie lub wykorzystywać w celach komercyjnych, poza przypadkami wyraźnie dopuszczonymi przez bezwzględnie obowiązujące przepisy prawa.
3. Aplikacja może sprawdzać dostępność nowych wersji za pośrednictwem publicznego interfejsu serwisu GitHub lub pliku źródłowego dla programów SideStore i AltStore Classic. Automatyczne sprawdzanie aktualizacji można w każdej chwili wyłączyć w Ustawieniach Aplikacji.

## § 4. Zasada jednego urządzenia i zakaz nadużyć
1. Konto Użytkownika (zarówno w planie Free, jak i w planie Notescrib Pro) może być aktywnie powiązane jednocześnie z jednym urządzeniem iPhone.
2. W celu egzekwowania powyższej zasady Aplikacja generuje losowy identyfikator instalacji zapisywany lokalnie w pęku kluczy iOS i przekazuje go serwerowi Notescrib API wraz z oznaczeniem modelu urządzenia.
3. W przypadku zalogowania się na tym samym koncie Google na innym urządzeniu Aplikacja wyświetla komunikat o konflikcie sesji i umożliwia przeniesienie aktywnej sesji na bieżące urządzenie.
4. Przeniesienie aktywnej sesji na inne urządzenie podlega limitowi maksymalnie 3 przełączeń w miesiącu kalendarzowym (liczonym według strefy czasowej Europe/Warsaw). Po wyczerpaniu tego limitu kolejne przełączenie jest możliwe od pierwszego dnia następnego miesiąca kalendarzowego.
5. Zabrania się współdzielenia jednego konta lub subskrypcji przez więcej niż jedną osobę, masowego zakładania kont w celu obchodzenia limitów dziennych, automatyzowania zapytań przy użyciu skryptów oraz bezpośredniego odpytywania serwera Notescrib API poza Aplikacją. W razie stwierdzenia naruszeń Usługodawca może czasowo ograniczyć lub zablokować dostęp konta do serwera Notescrib API.

## § 5. Plany korzystania: Plan Free i Notescrib Pro
1. Aplikacja dostępna jest w bezpłatnym planie Free oraz w odpłatnym planie subskrypcyjnym Notescrib Pro.
2. **Plan Free** obejmuje:
- limit do 3 generowań AI na dobę,
- dostęp do podstawowych modeli AI dobieranych automatycznie po stronie serwera,
- tworzenie „Pigułki przed sprawdzianem” łączącej maksymalnie 3 lekcje,
- eksport notatek w formacie tekstowym, Markdown (.md) oraz .txt.
3. **Plan Notescrib Pro** obejmuje:
- limit do 20 generowań AI na dobę,
- priorytetowy dobór mocniejszych modeli AI dla zadań złożonych (rozszerzanie notatek i pigułki powtórkowe),
- funkcję rozszerzania notatek AI (rozwinięcie o pełną teorię, wzory i schematy oraz pytania kontrolne),
- tworzenie „Pigułki przed sprawdzianem” łączącej do 12 lekcji jednocześnie,
- eksport notatek do formatu PDF A4.
4. Dzienne limity generowań odnawiają się każdego dnia o północy czasu polskiego (strefa Europe/Warsaw). Niewykorzystane generowania nie przechodzą na kolejny dzień.
5. Jeżeli wywołanie zewnętrznego modelu AI zakończy się błędem po stronie dostawcy modelu, zarezerwowana jednostka z dziennego limitu jest automatycznie zwracana na konto Użytkownika.
6. Dla zachowania stabilności usługi Usługodawca stosuje również globalny dzienny limit bezpieczeństwa dla całej infrastruktury Notescrib API. Aktualny stan limitu oraz aktywny plan widoczne są w Ustawieniach Aplikacji.

## § 6. Subskrypcja Notescrib Pro, płatności i rezygnacja
1. Plan Notescrib Pro dostępny jest jako odnawialna subskrypcja w rozliczeniu miesięcznym (14,99 zł brutto za miesiąc) albo rocznym (119,00 zł brutto za rok). Aktualna cena, okres rozliczeniowy oraz ewentualne kody promocyjne prezentowane są każdorazowo na ekranie wyboru planu oraz w podsumowaniu przed dokonaniem płatności.
2. Obsługę płatności (w tym BLIK, Apple Pay i karty płatnicze) oraz rozliczeń cyklicznych realizuje zewnętrzny operator płatności Stripe (Stripe Payments Europe, Ltd. / Stripe, Inc.) w bezpiecznym formularzu Stripe Checkout. Usługodawca nie gromadzi ani nie przechowuje danych kart płatniczych ani rachunków bankowych Użytkownika.
3. Umowa o świadczenie usługi Notescrib Pro zostaje zawarta z chwilą skutecznego opłacenia subskrypcji, a dostęp do funkcji Pro aktywowany jest niezwłocznie po otrzymaniu potwierdzenia płatności ze Stripe.
4. Subskrypcja odnawia się automatycznie na kolejne okresy rozliczeniowe (odpowiednio miesięczne lub roczne) do momentu jej anulowania przez Użytkownika.
5. Użytkownik może w każdej chwili zarządzać subskrypcją, zmienić metodę płatności, pobrać potwierdzenia płatności lub anulować automatyczne odnawianie w panelu Stripe Customer Portal, dostępnym bezpośrednio z poziomu Aplikacji (Ustawienia → Notescrib Pro → Zarządzaj subskrypcją). Anulowanie subskrypcji wywołuje skutek na koniec bieżącego, już opłaconego okresu rozliczeniowego; do tego czasu Użytkownik zachowuje pełny dostęp do planu Pro.
6. **Prawo odstąpienia konsumenta:** Użytkownikowi będącemu konsumentem przysługuje co do zasady prawo odstąpienia od umowy zawartej na odległość w terminie 14 dni od dnia jej zawarcia bez podawania przyczyny, poprzez przesłanie jednoznacznego oświadczenia na adres stanislawtarganski131@gmail.com. Zgodnie z art. 38 ust. 1 pkt 13 ustawy z dnia 30 maja 2014 r. o prawach konsumenta prawo odstąpienia nie przysługuje w odniesieniu do dostarczania treści cyfrowych lub usług cyfrowych niedostarczanych na nośniku materialnym, za które konsument jest zobowiązany do zapłaty ceny, jeżeli spełnianie świadczenia rozpoczęło się za wyraźną i uprzednią zgodą konsumenta, który został poinformowany przed rozpoczęciem świadczenia, że po spełnieniu świadczenia przez Usługodawcę utraci prawo odstąpienia od umowy, i przyjął to do wiadomości.

## § 7. Nagrywanie zajęć, dobra osobiste, RODO i prawa autorskie
1. Aplikacja jest neutralnym narzędziem technicznym, analogicznym do dyktafonu. Usługodawca nie nadzoruje, nie weryfikuje ani nie ma dostępu do nagrywanych lub przetwarzanych przez Użytkownika treści.
2. Użytkownik ponosi wyłączną odpowiedzialność za legalność dokonywanych nagrań. Przed rozpoczęciem nagrywania lekcji, wykładu, korepetycji lub innej wypowiedzi Użytkownik zobowiązany jest uzyskać wszystkie wymagane zgody — w szczególności zgodę prowadzącego zajęcia oraz innych nagrywanych osób — a także przestrzegać statutu szkoły lub regulaminu uczelni, przepisów o ochronie dóbr osobistych (w tym ochrony głosu na podstawie art. 23 i 24 Kodeksu cywilnego) oraz przepisów o ochronie danych osobowych (RODO).
3. Nagrania, transkrypcje i wygenerowane notatki mogą być wykorzystywane wyłącznie na własne potrzeby edukacyjne w granicach dozwolonego użytku osobistego (art. 23 ustawy z dnia 4 lutego 1994 r. o prawie autorskim i prawach pokrewnych).
4. Zabrania się wykorzystywania Aplikacji do:
- potajemnego nagrywania osób bez ich wiedzy lub pod nieobecność Użytkownika, co może naruszać dobra osobiste lub wyczerpywać znamiona czynu zabronionego z art. 267 Kodeksu karnego,
- publicznego udostępniania, publikowania w internecie, przekazywania osobom nieuprawnionym lub odsprzedaży nagrań głosu osób trzecich oraz transkrypcji ich wypowiedzi bez zgody osób uprawnionych,
- naruszania praw autorskich, praw pokrewnych lub praw do baz danych osób trzecich.

## § 8. Integracje zewnętrzne
1. Korzystanie z integracji z Dyskiem Google, Kalendarzem Google, Google Tasks oraz z systemowym Kalendarzem i Przypomnieniami Apple (EventKit) jest dobrowolne i wymaga udzielenia przez Użytkownika odrębnych uprawnień. Integracje te realizowane są bezpośrednio z urządzenia Użytkownika i podlegają również regulaminom właściwych dostawców.
2. Wbudowana w Aplikację przeglądarka przeznaczona do zapisywania własnych zakładek do serwisu Skul.pl służy wyłącznie do ręcznego przeglądania stron przez Użytkownika. Aplikacja nie wykonuje automatycznego pobierania ani kopiowania treści rozwiązań w tle.

## § 9. Ograniczenia sztucznej inteligencji
1. Transkrypcja mowy oraz generowanie, rozszerzanie i łączenie notatek, wzorów matematycznych, ocen dokładności, terminów sprawdzianów i list prac domowych odbywają się z wykorzystaniem modeli sztucznej inteligencji.
2. Modele te mogą popełniać błędy rozpoznawania mowy, pomijać fragmenty wypowiedzi, zniekształcać wzory lub generować treści nieścisłe albo nieprawdziwe (tzw. halucynacje).
3. Usługodawca nie gwarantuje poprawności merytorycznej ani kompletności wygenerowanych materiałów i nie ponosi odpowiedzialności za oceny szkolne, wyniki egzaminów, zaliczeń ani przeoczone terminy sprawdzianów lub zadań domowych. Użytkownik zobowiązany jest każdorazowo weryfikować notatki z podręcznikiem i materiałami z zajęć.

## § 10. Odpowiedzialność
1. W najszerszym zakresie dopuszczalnym przez prawo Aplikacja oraz bezpłatny plan Free udostępniane są w stanie „takim, w jakim są” oraz w miarę dostępności technicznej.
2. Usługodawca nie ponosi odpowiedzialności za:
- przerwy w działaniu, przeciążenia, zmiany techniczne lub zmiany warunków po stronie zewnętrznych dostawców (w szczególności Google, Cloudflare, Stripe, Apple, GitHub, Hugging Face),
- czasowe wyczerpanie dziennego limitu generowań lub globalnego limitu bezpieczeństwa infrastruktury,
- utratę danych przechowywanych wyłącznie lokalnie na urządzeniu Użytkownika (np. na skutek uszkodzenia urządzenia, braku kopii zapasowej lub odinstalowania Aplikacji),
- konsekwencje prawne, szkolne lub dyscyplinarne wynikające z naruszenia przez Użytkownika postanowień § 4 lub § 7 Regulaminu.
3. Postanowienia niniejszego Regulaminu nie wyłączają ani nie ograniczają uprawnień przysługujących Użytkownikowi będącemu konsumentem na mocy bezwzględnie obowiązujących przepisów prawa polskiego i prawa Unii Europejskiej, w tym przepisów dotyczących zgodności usługi cyfrowej z umową.

## § 11. Brak powiązania z podmiotami trzecimi
Aplikacja Notescrib jest niezależnym projektem i nie jest powiązana, wspierana, sponsorowana ani autoryzowana przez Apple Inc., Google LLC, Cloudflare Inc., Stripe Inc., Stripe Payments Europe Ltd., GitHub Inc., Hugging Face Inc., Argmax Inc. (WhisperKit) ani właściciela serwisu Skul.pl. Wszelkie nazwy i znaki towarowe należą do ich prawowitych właścicieli.

## § 12. Reklamacje, zmiany Regulaminu i postanowienia końcowe
1. Reklamacje dotyczące działania Aplikacji lub rozliczeń subskrypcji można składać drogą elektroniczną na adres: stanislawtarganski131@gmail.com. W zgłoszeniu należy podać adres e-mail powiązany z kontem Google oraz opis problemu. Usługodawca udziela odpowiedzi w terminie 14 dni od dnia otrzymania reklamacji.
2. Konsument może skorzystać z pozasądowych sposobów rozpatrywania reklamacji i dochodzenia roszczeń, w tym z pomocy miejskiego lub powiatowego rzecznika konsumentów albo wojewódzkiego inspektoratu Inspekcji Handlowej.
3. Usługodawca może zmienić niniejszy Regulamin z ważnych przyczyn, w szczególności w razie zmiany przepisów prawa, zakresu funkcjonalnego Aplikacji, zasad rozliczeń, wysokości limitów lub dostawców technicznych. O istotnych zmianach Użytkownik zostanie poinformowany w Aplikacji przed ich wejściem w życie. Zmiany cennika nie wpływają na okresy rozliczeniowe subskrypcji już opłacone przed wejściem zmiany w życie.
4. Prawem właściwym dla niniejszego Regulaminu i umów zawieranych na jego podstawie jest prawo polskie.

Usługodawca: Stanisław Targański • Kontakt: stanislawtarganski131@gmail.com
