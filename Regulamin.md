# Regulamin korzystania z aplikacji mobilnej „Notescrib”

Twórca: Stanisław Targański • Kontakt: stanislawtarganski131@gmail.com • Data wejścia w życie: 15 grudnia 2026 r. • Wersja aplikacji: 0.32.11 i nowsze

## § 1. Postanowienia ogólne i definicje
1. Niniejszy Regulamin określa zasady korzystania z natywnej aplikacji mobilnej Notescrib przeznaczonej na system iOS (dalej: „Aplikacja”).
2. Twórcą i podmiotem udostępniającym Aplikację jest Stanisław Targański, adres poczty elektronicznej do kontaktu: stanislawtarganski131@gmail.com (dalej: „Twórca”).
3. Aplikacja jest narzędziem technicznym wspomagającym naukę, umożliwiającym nagrywanie dźwięku, zamianę mowy na tekst (transkrypcję) oraz porządkowanie notatek w formacie Markdown.
4. Aplikacja działa w architekturze w 100% lokalnej (po stronie urządzenia Użytkownika) w modelu BYOK (Bring Your Own Key). Twórca nie utrzymuje serwera backendowego przetwarzającego treści Użytkownika i nie ma dostępu do nagrań, transkrypcji, notatek, planów lekcji ani kluczy API Użytkownika.
5. Pobranie, zainstalowanie lub rozpoczęcie korzystania z Aplikacji oznacza zapoznanie się z niniejszym Regulaminem oraz jego akceptację.

## § 2. Wymagania techniczne i wiek Użytkowników
1. Do korzystania z Aplikacji wymagane jest urządzenie z systemem iOS w wersji 17 lub nowszej. Korzystanie z funkcji transkrypcji mowy, generowania notatek przez modele AI oraz opcjonalnej synchronizacji z chmurą wymaga aktywnego dostępu do internetu oraz własnych kont lub kluczy API zewnętrznych dostawców.
2. Z Aplikacji mogą samodzielnie korzystać osoby, które ukończyły 16. rok życia.
3. Osoby poniżej 16. roku życia mogą korzystać z Aplikacji wyłącznie za wiedzą, zgodą i pod nadzorem rodzica lub opiekuna prawnego, który akceptuje niniejszy Regulamin w ich imieniu i ponosi odpowiedzialność za sposób korzystania z Aplikacji przez małoletniego.

## § 3. Licencja i zasady korzystania z Aplikacji
1. Twórca udziela Użytkownikowi niewyłącznej, niezbywalnej, odwołalnej licencji na korzystanie z Aplikacji wyłącznie na urządzeniach kontrolowanych przez Użytkownika, na własny użytek osobisty i niekomercyjny.
2. Użytkownik nie jest uprawniony do kopiowania, modyfikowania, dekompilowania, przeprowadzania inżynierii wstecznej, sprzedawania ani odsprzedawania Aplikacji, z wyjątkiem zakresu wyraźnie dozwolonego przez bezwzględnie obowiązujące przepisy prawa.
3. Aplikacja może opcjonalnie sprawdzać dostępność nowych wersji za pośrednictwem publicznego API serwisu GitHub. Funkcję tę Użytkownik może w każdej chwili wyłączyć w Ustawieniach Aplikacji.

## § 4. Legalność nagrywania, dobra osobiste, RODO i prawa autorskie
**Kluczowa zasada odpowiedzialności Użytkownika:** Aplikacja jest neutralnym narzędziem technicznym (analogicznym do dyktafonu). Użytkownik ponosi wyłączną odpowiedzialność za uzyskanie wymaganych zgód przed rozpoczęciem nagrywania oraz za zgodność korzystania z Aplikacji z prawem i regulaminem szkoły lub uczelni.

1. Twórca nie kontroluje, nie monitoruje ani nie weryfikuje treści nagrywanych ani przetwarzanych przez Użytkownika.
2. Przed rozpoczęciem nagrywania lekcji, wykładu, korepetycji lub rozmowy Użytkownik zobowiązany jest uzyskać wszystkie wymagane prawem zgody, w szczególności zgodę nauczyciela, wykładowcy lub innych nagrywanych osób, z poszanowaniem ich dóbr osobistych (w tym prawa do ochrony głosu zgodnie z art. 23–24 Kodeksu cywilnego), statutu szkoły lub regulaminu uczelni oraz przepisów o ochronie danych osobowych (RODO).
3. **Dozwolony użytek osobisty:** Nagrania, transkrypcje i wygenerowane notatki mogą być wykorzystywane wyłącznie na własne potrzeby edukacyjne w ramach dozwolonego użytku osobistego (art. 23 ustawy o prawie autorskim i prawach pokrewnych).
4. **Zakazy:** Zabrania się wykorzystywania Aplikacji do: (a) potajemnego nagrywania osób bez ich wiedzy lub pod nieobecność Użytkownika (co może stanowić naruszenie dóbr osobistych lub czyn zabroniony z art. 267 Kodeksu karnego), (b) publicznego rozpowszechniania, udostępniania w internecie lub odsprzedaży nagrań głosu osób trzecich oraz transkrypcji wypowiedzi bez zgody uprawnionych osób, (c) naruszania praw autorskich, praw pokrewnych lub praw do baz danych osób trzecich.

## § 5. Model BYOK i usługi podmiotów trzecich
1. Transkrypcja mowy odbywa się w 100% lokalnie na urządzeniu Użytkownika (WhisperKit / CoreML — pliki audio nie opuszczają iPhone'a; wymagane jest jednorazowe pobranie otwartego modelu z Hugging Face). Generowanie i rozszerzanie notatek (Google LLC — Gemini API) oraz opcjonalna integracja z chmurą (Google Drive, Google Calendar, Google Tasks) i kalendarzem systemowym (Apple EventKit) realizowane są poprzez bezpośrednie połączenie urządzenia Użytkownika z usługami tych dostawców.
2. Korzystanie z kluczy API oraz kont u dostawców zewnętrznych podlega bezpośrednio regulaminom i politykom prywatności tych podmiotów. Użytkownik samodzielnie ponosi ewentualne koszty, opłaty za zużycie tokenów oraz ryzyko przekroczenia limitów zapytań (RPM/TPM/RPD).
3. **Ważne ostrzeżenie dotyczące darmowego planu Google AI Studio (Free Tier):** Zgodnie z warunkami Google, w darmowym planie Gemini API firma Google zastrzega sobie prawo do wykorzystywania przesyłanych promptów i odpowiedzi do ulepszania swoich modeli, w tym do ich przeglądu przez recenzentów ludzkich. Użytkownik korzystający z darmowego klucza API zobowiązany jest nie przesyłać w nagraniach ani transkrypcjach danych osobowych ani informacji wrażliwych (swoich ani osób trzecich). W planach płatnych (Tier 1+) Google deklaruje niewykorzystywanie danych z API do trenowania modeli.
4. Wbudowana przeglądarka służąca do zapisywania własnych zakładek z serwisu Skul.pl służy wyłącznie do ręcznego nawigowania przez Użytkownika. Aplikacja nie wykonuje automatycznego scrapingu ani pobierania treści rozwiązań w tle.

## § 6. Zastrzeżenie dotyczące sztucznej inteligencji (AI Disclaimer)
1. Transkrypcja mowy oraz generowanie notatek, wzorów matematycznych, ocen dokładności, terminów sprawdzianów i list prac domowych odbywają się z użyciem zewnętrznych modeli sztucznej inteligencji.
2. Modele AI mogą popełniać błędy, zniekształcać wypowiedzi, pomijać fragmenty lub generować nieprawdziwe informacje (tzw. halucynacje lub błędy rozpoznawania mowy).
3. Twórca nie gwarantuje 100% poprawności, kompletności ani przydatności merytorycznej wygenerowanych materiałów i nie ponosi odpowiedzialności za wyniki w nauce, oceny szkolne, wyniki egzaminów ani przeoczone terminy sprawdzianów lub zadań domowych. Użytkownik powinien każdorazowo weryfikować notatki z podręcznikiem i materiałami lekcyjnymi.

## § 7. Wyłączenie odpowiedzialności
1. W najszerszym zakresie dozwolonym przez obowiązujące przepisy prawa Aplikacja jest udostępniana w stanie „takim, w jakim jest” (as is) oraz „w miarę dostępności” (as available).
2. Twórca nie ponosi odpowiedzialności za: (a) przerwy w działaniu, zmiany cenników, zmiany techniczne interfejsów API ani blokady kluczy lub kont po stronie dostawców zewnętrznych (Google, Apple, GitHub, Hugging Face), (b) utratę danych zapisanych lokalnie na urządzeniu Użytkownika (np. wskutek awarii urządzenia, braku kopii zapasowej lub odinstalowania Aplikacji), (c) szkody lub konsekwencje prawne i dyscyplinarne wynikające z naruszenia przez Użytkownika postanowień § 4 lub § 5 Regulaminu.
3. Żadne z postanowień niniejszego Regulaminu nie wyłącza ani nie ogranicza praw przysługujących Użytkownikowi będącemu konsumentem na mocy bezwzględnie obowiązujących przepisów prawa polskiego i prawa Unii Europejskiej.

## § 8. Brak powiązania (Non-affiliation Disclaimer)
Aplikacja Notescrib jest niezależnym projektem i nie jest w żaden sposób powiązana, wspierana, sponsorowana ani autoryzowana przez Apple Inc., Google LLC, GitHub Inc., Hugging Face Inc., Argmax Inc. (WhisperKit) ani właściciela serwisu Skul.pl. Wszelkie nazwy produktów i znaki towarowe należą do ich prawowitych właścicieli.

## § 9. Reklamacje, zmiany Regulaminu i postanowienia końcowe
1. Uwagi techniczne i reklamacje dotyczące działania Aplikacji można zgłaszać drogą elektroniczną na adres: stanislawtarganski131@gmail.com. Twórca rozpatruje zgłoszenia w terminie do 14 dni.
2. Twórca zastrzega sobie prawo do zmiany niniejszego Regulaminu z ważnych przyczyn (w szczególności w przypadku zmian prawnych, technicznych lub wprowadzenia nowych funkcji). O istotnych zmianach Użytkownik zostanie poinformowany w Aplikacji.
3. Prawem właściwym dla niniejszego Regulaminu jest prawo polskie.

Twórca aplikacji Notescrib: Stanisław Targański • Kontakt: stanislawtarganski131@gmail.com
