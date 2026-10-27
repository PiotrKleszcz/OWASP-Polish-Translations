
# Dodatek B: Wykaz zabezpieczeń systemów AI

## Cel

Niniejszy dodatek zawiera zbiorczy wykaz zabezpieczeń wymaganych przez standard AISVS, przeznaczony dla osób zajmujących się tworzeniem i wdrażaniem systemów. Zabezpieczenia pogrupowano według kategorii, aby osoby odpowiedzialne za ich implementację mogły znaleźć wszystkie powiązane mechanizmy ochronne w jednym miejscu, niezależnie od rozdziału, w którym zostały zdefiniowane. Każde zabezpieczenie zawiera odwołanie do identyfikatorów wymagań AISVS, które nakazują jego stosowanie.

Niniejszy wykaz ma charakter nienormatywny. Porządkuje istniejące wymagania w celu ułatwienia ich implementacji, nie dodając, nie usuwając ani nie zmieniając żadnego z nich. Rozdziały zawierające wymagania (od C1 do C12) pozostają nadrzędnym źródłem informacji. Identyfikatory wymagań zapisano w kanonicznym formacie `C{rozdział}.{sekcja}.{wymaganie}` (np. `C5.1.1`). Każde numerowane wymaganie standardu występuje dokładnie w jednej z poniższych kategorii zabezpieczeń, dzięki czemu można zweryfikować kompletność wykazu względem poszczególnych rozdziałów.

---

## AD.1 Uwierzytelnianie i tożsamość

Weryfikowanie tożsamości użytkowników, agentów, usług, urządzeń brzegowych oraz klientów i serwerów MCP przed przyznaniem dostępu.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Uwierzytelnianie dodatkowe przy operacjach podwyższonego ryzyka (step-up authentication), takich jak wdrażanie modeli, eksport wag, dostęp do danych treningowych i zmiany konfiguracji środowiska produkcyjnego | C5.1.1 |
| Krótkotrwałe tokeny o minimalnym zakresie uprawnień, podpisane kryptograficznie, wykorzystywane do uwierzytelniania agentów w systemach federacyjnych lub obejmujących wiele systemów | C5.1.2 |
| Silne uwierzytelnianie urządzeń brzegowych AI podczas komunikacji z infrastrukturą centralną | C4.3.1 |
| Unikalna tożsamość kryptograficzna każdej instancji agenta, umożliwiająca jej uwierzytelnianie w systemach podrzędnych jako samodzielnego podmiotu bezpieczeństwa | C9.4.1 |
| Planowa rotacja danych uwierzytelniających tożsamość agentów | C9.4.3 |
| Weryfikacja tokenu dostępu dla każdego żądania MCP (nie tylko zabezpieczenie warstwy transportowej) | C10.2.1 |
| Weryfikacja deklaracji zawartych w tokenie dostępu MCP (wystawca, odbiorca, termin ważności, zakres uprawnień) zgodnie z OAuth 2.1 | C10.2.2 |
| Zakaz przechowywania tokenów dostępu i danych uwierzytelniających użytkowników przez serwery zasobów MCP | C10.2.3 |
| Usuwanie wszystkich artefaktów sesji MCP po jej zakończeniu | C10.2.6 |
| Zakaz przekazywania tokenów dostępu klientów bezpośrednio do podrzędnych interfejsów API | C10.2.7 |
| Tokeny dostępu MCP kryptograficznie powiązane z nadawcą (mTLS lub DPoP) | C10.3.5 |

**Typowe błędy:** ponowne wykorzystywanie danych uwierzytelniających użytkowników końcowych do komunikacji między agentami; brak rotacji danych uwierzytelniających agentów w przypadku podejrzenia naruszenia bezpieczeństwa; traktowanie zabezpieczeń transportu jako zamiennika weryfikacji tokenu dla każdego żądania.

---

## AD.2 Autoryzacja i kontrola dostępu

Egzekwowanie decyzji dotyczących dostępu użytkowników, agentów i narzędzi do zasobów za pomocą polityk, których model nie może obejść.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Kontrola dostępu do każdego zasobu AI (zbiorów danych, punktów końcowych, kolekcji wektorowych, indeksów osadzeń i zasobów obliczeniowych) z wykorzystaniem jawnych list dozwolonych elementów i domyślnej odmowy dostępu | C5.2.1 |
| Egzekwowanie uprawnień użytkownika końcowego na każdym etapie pobierania i składania danych, zamiast polegania wyłącznie na uprawnieniach konta usługi | C5.2.2 |
| Filtrowanie po zakończeniu wnioskowania w celu wykluczenia z odpowiedzi danych, do których podmiot wysyłający żądanie nie ma uprawnień | C5.2.4 |
| Izolowanie punktu podejmowania decyzji dotyczących polityk (PDP) od środowiska wykonawczego agenta | C5.2.5 |
| Uprzywilejowany dostęp do wag modeli, potoków treningowych i konfiguracji produkcyjnej przyznawany na żądanie (just-in-time), z automatycznym wygaśnięciem uprawnień | C5.2.6 |
| Szczegółowa autoryzacja działań agentów, egzekwowana podczas ich wykonywania (wybór narzędzi i dopuszczalnych wartości parametrów) | C9.5.1 |
| Token delegacji o ograniczonym zakresie uprawnień, chroniony przed naruszeniem integralności i przekazywany przy każdym wywołaniu systemu podrzędnego | C9.5.2 |
| Egzekwowanie decyzji kontroli dostępu przez logikę aplikacji lub silnik polityk, nigdy przez sam model | C9.5.3 |
| Ograniczanie delegowania zadań między agentami za pomocą jawnie zdefiniowanej polityki autoryzacji | C9.5.5 |
| Ponowna weryfikacja autoryzacji po stronie systemu backend przy każdym działaniu uprzywilejowanym podczas sesji długotrwałych | C9.5.6 |
| Ograniczanie wykrywania narzędzi MCP zgodnie z zakresem uprawnień (`tools/list` zwraca wyłącznie narzędzia, do których dostęp jest autoryzowany) | C10.2.4 |
| Kontrola dostępu przy każdym wywołaniu narzędzia MCP, obejmująca weryfikację zarówno narzędzia, jak i przekazanych wartości argumentów | C10.2.5 |

**Typowe błędy:** poleganie na uprawnieniach konta usługi zamiast na uprawnieniach podmiotu wywołującego; dopuszczanie, aby dane wyjściowe modelu decydowały o autoryzacji; brak ponownej weryfikacji autoryzacji w przypadku zmiany kontekstu podczas sesji.

---

## AD.3 Klasyfikacja danych i izolacja dzierżawców

Utrzymywanie danych w granicach ich autoryzacji i przypisania do dzierżawców podczas przekształceń charakterystycznych dla AI oraz przetwarzania we współdzielonej infrastrukturze.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Udostępnianie danych wrażliwych za pośrednictwem potoków pobierania informacji zamiast utrwalania ich w wagach modelu | C5.2.3 |
| Propagowanie etykiet klasyfikacyjnych do zasobów podrzędnych (osadzeń, pamięci podręcznych poleceń i danych wyjściowych modeli) | C5.2.7 |
| Izolacja między dzierżawcami podczas współdzielonego udostępniania modeli (dostrajanie, wnioskowanie, operacje na osadzeniach) | C5.3.1 |
| Izolacja między dzierżawcami we współdzielonych zasobach obliczeniowych (partycjonowanie sprzętowe, przetwarzanie poufne lub przydział dedykowanych zasobów) | C5.3.2 |

**Typowe błędy:** utrata etykiet klasyfikacyjnych podczas tworzenia osadzeń lub zapisywania danych w pamięci podręcznej; zakładanie, że logiczna izolacja dzierżawców zapewnia wystarczającą ochronę przed atakami kanałem bocznym we współdzielonych pamięciach podręcznych wykorzystywanych podczas wnioskowania.

---

## AD.4 Szyfrowanie i ochrona danych

Ochrona danych i informacji poufnych przechowywanych, przesyłanych oraz znajdujących się w kontekście dostępnym dla modelu.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Ochrona integralności danych treningowych podczas przechowywania i przesyłania | C1.1.3 |
| Redagowanie, anonimizacja lub szyfrowanie informacji wrażliwych zawartych w etykietach przed wykorzystaniem ich w jakimkolwiek artefakcie etykietowania | C1.2.3 |
| Szyfrowanie wag modeli i parametrów wrażliwych przechowywanych lokalnie z wykorzystaniem sprzętowych magazynów kluczy lub bezpiecznych enklaw | C4.3.4 |
| Szyfrowanie przechowywanych modeli dołączanych do aplikacji mobilnych, IoT lub wbudowanych, z odszyfrowywaniem wyłącznie w zaufanym środowisku wykonawczym lub bezpiecznej enklawie | C4.3.5 |
| Niedopuszczanie do umieszczania sekretów i danych uwierzytelniających w kontekście dostępnym dla modelu (oknie kontekstowym, poleceniach systemowych, parametrach wywołań narzędzi) | C9.5.4 |

**Typowe błędy:** szyfrowanie bazy danych przy jednoczesnym pomijaniu punktów kontrolnych modeli lub osadzeń; pozostawianie możliwości wyodrębnienia wag modelu z pakietu aplikacji; ujawnianie kluczy API w parametrach wywołań narzędzi.

---

## AD.5 Integralność, podpisy cyfrowe i pochodzenie

Weryfikowanie autentyczności oraz wykrywanie manipulacji dotyczących modeli, artefaktów, wiadomości, definicji narzędzi i generowanych materiałów.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Monitorowanie integralności danych treningowych pod kątem nieautoryzowanych modyfikacji lub uszkodzeń | C1.1.4 |
| Kryptograficzna ochrona integralności artefaktów etykietowania | C1.2.2 |
| Podpisywanie kryptograficzne wszystkich artefaktów modeli (wag, konfiguracji, tokenizerów, modeli bazowych, modeli dostrojonych, adapterów oraz modeli bezpieczeństwa i polityk) | C3.1.2 |
| Weryfikacja podpisów podczas weryfikacji przed dopuszczeniem do wdrożenia oraz podczas ładowania modelu | C3.1.3 |
| Podpisane pakiety modeli przeznaczonych dla urządzeń brzegowych i mobilnych, z weryfikacją podpisów lub sum kontrolnych na urządzeniu przed załadowaniem modelu | C4.3.2 |
| Kryptograficzne powiązanie działań inicjowanych przez agentów z każdym etapem łańcucha wykonania w celu zapewnienia niezaprzeczalności | C9.4.2 |
| Ochrona integralności stanu agenta zachowywanego między wywołaniami | C9.4.4 |
| Podpisywanie odpowiedzi narzędzi MCP zawierających unikalną wartość nonce i znacznik czasu w celu ochrony przed ponownym odtworzeniem komunikatu | C10.4.6 |
| Utrwalanie migawek definicji narzędzi i wymaganie ponownego zatwierdzenia po każdej zmianie przed wywołaniem narzędzia | C10.4.8 |
| Znakowanie wodne materiałów generowanych przez AI w celu potwierdzenia, że zostały wygenerowane przez AI | C7.4.4 |

**Typowe błędy:** używanie modyfikowalnych znaczników zamiast niezmiennych skrótów kryptograficznych; brak ponownej weryfikacji definicji narzędzi między wywołaniami MCP; brak zabezpieczeń przed ponownym odtworzeniem odpowiedzi narzędzi.

---

## AD.6 Walidacja i oczyszczanie danych wejściowych

Walidowanie, normalizowanie i ograniczanie wszystkich danych wejściowych, w tym danych pochodzących z narzędzi, MCP i pobranych treści, zanim trafią do modelu lub systemów podrzędnych.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Normalizacja danych wejściowych przed tokenizacją lub tworzeniem osadzeń | C2.1.1 |
| Wykrywanie i ograniczanie prób przemycania szkodliwych treści za pomocą kodowania i alternatywnych reprezentacji danych (kanonikalizacja, ścisła walidacja schematu, odrzucanie na podstawie polityk lub jawne oznaczanie) | C2.1.2 |
| Sprawdzanie niezaufanych danych wejściowych przy użyciu zestawu reguł lub klasyfikatora wykrywającego prompt injection, z blokowaniem takich danych | C2.1.3 |
| Kontrola długości danych wejściowych polegająca na odrzucaniu, a nie obcinaniu, treści przekraczających rozmiar okna kontekstowego | C2.1.4 |
| Ograniczenie zestawu dozwolonych znaków we wszystkich danych wejściowych za pomocą listy dozwolonych elementów | C2.1.5 |
| Egzekwowanie hierarchii instrukcji (wiadomości systemowe i deweloperskie mają pierwszeństwo przed wiadomościami użytkownika i niezaufanymi danymi wejściowymi) | C2.1.6 |
| Kodowanie zastrzeżonych tokenów specjalnych jako znaków dosłownych, bez możliwości wstrzyknięcia ich do kontekstu | C2.1.7 |
| Wykrywanie wzorców ataków many-shot jailbreaking | C2.1.8 |
| Sprawdzanie nietekstowych danych wejściowych (obrazów, wideo i dźwięku) pod kątem perturbacji adwersarialnych, steganografii i ukrytych treści | C2.2.3 |
| Wykrywanie skoordynowanych ataków wykorzystujących wiele modalności | C2.2.4 |
| Walidacja schematu danych wyjściowych narzędzi | C9.3.2 |
| Weryfikowanie zasobów zewnętrznych wskazanych w danych wyjściowych modelu względem zatwierdzonej listy dozwolonych elementów lub rejestru przed ich instalacją lub wywołaniem | C9.3.7 |
| Walidacja schematu odpowiedzi MCP przed wprowadzeniem jej do kontekstu modelu | C10.4.1 |
| Sprawdzanie odpowiedzi MCP pod kątem pośrednich ataków prompt injection przed wprowadzeniem ich do kontekstu modelu | C10.4.2 |
| Odrzucanie nierozpoznanych lub nadmiernie dużych parametrów wywołań funkcji MCP | C10.4.3 |
| Ścisła walidacja schematu MCP | C10.4.4 |
| Maksymalne limity rozmiaru danych przesyłanych przez MCP | C10.4.5 |
| Wykrywanie anomalii w zewnętrznych lub niezaufanych danych wejściowych przed wnioskowaniem | C11.4.1 |
| Uzależnianie wykonania działań od wyniku kontroli bezpieczeństwa danych wejściowych oznaczonych jako anomalne | C11.4.2 |

**Typowe błędy:** walidowanie wyłącznie danych tekstowych przy pomijaniu kanałów obrazu i dźwięku; poleganie wyłącznie na wyrażeniach regularnych bez wykrywania semantycznego; brak walidacji danych wyjściowych narzędzi i MCP przed ich ponownym wprowadzeniem do kontekstu agenta.

---

## AD.7 Kontrola treści wejściowych i zgodności z politykami

Sprawdzanie poleceń oraz treści treningowych pod kątem zgodności z politykami, zanim zostaną przekazane do modelu lub potoku treningowego.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Klasyfikowanie treści wejściowych (przemoc, samookaleczenia, nienawiść, treści seksualne) na podstawie konfigurowalnych progów, z odrzucaniem lub oczyszczaniem treści przed wprowadzeniem ich do kontekstu modelu | C2.2.1 |
| Ocena działania mechanizmów klasyfikacji treści dla nieobsługiwanych języków | C2.2.2 |
| Wykrywanie i usuwanie niedozwolonych treści przed rozpoczęciem trenowania | C1.3.4 |

**Typowe błędy:** wdrażanie klasyfikatorów dostosowanych wyłącznie do jednego języka; sprawdzanie poleceń przy jednoczesnym pomijaniu korpusu danych treningowych.

---

## AD.8 Obsługa i bezpieczeństwo danych wyjściowych

Ograniczanie, filtrowanie i walidowanie danych wyjściowych modelu przed przekazaniem ich użytkownikom lub systemom podrzędnym.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Walidacja schematu danych wyjściowych modelu i odrzucanie danych niezgodnych ze schematem | C7.1.1 |
| Ograniczenia długości generowanych danych wyjściowych i mechanizmy kończenia generowania | C7.1.2 |
| Szacowanie poziomu pewności lub niepewności generowanych odpowiedzi | C7.2.1 |
| Automatyczne blokowanie lub zastosowanie mechanizmu obsługi zastępczej, gdy poziom pewności spadnie poniżej określonego progu | C7.2.2 |
| Dodatkowy etap weryfikacji odpowiedzi zaklasyfikowanych na podstawie polityk jako odpowiedzi wysokiego ryzyka | C7.2.3 |
| Automatyczne klasyfikatory analizujące odpowiedzi i blokujące zdefiniowane kategorie szkodliwych treści | C7.3.1 |
| Wykrywanie i blokowanie odpowiedzi ujawniających treść polecenia systemowego lub dane systemów backend | C7.3.2 |
| Zapobieganie inicjowaniu wychodzących żądań przez dane wyjściowe generowane przez model | C7.3.3 |
| Wykrywanie ukrytych, zakodowanych lub wprowadzających w błąd danych wyjściowych (homoglify, formatowanie, metadane, pola ustrukturyzowane) | C7.3.4 |

**Typowe błędy:** egzekwowanie sekwencji zatrzymujących generowanie w trybie wsadowym, ale nie podczas strumieniowego przesyłania danych wyjściowych; ujawnianie polecenia systemowego przez parafrazowanie; zakładanie dostępności oceny poziomu pewności, mimo że dostawca modelu jej nie udostępnia.

---

## AD.9 Ograniczanie częstotliwości żądań, budżetów i wykorzystania zasobów

Ograniczanie zużycia zasobów w celu zapobiegania nadużyciom, niekontrolowanemu wykonywaniu operacji, atakom typu DoS oraz ekstrakcji modelu.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Limity zasobów i czasu wykonywania przypisane do poszczególnych narzędzi (CPU, pamięć, przestrzeń dyskowa, wychodzący ruch sieciowy, czas wykonywania) | C9.1.1 |
| Budżety dla pojedynczego wykonania, egzekwowane przez środowisko wykonawcze (maksymalna głębokość rekurencji, wykorzystanie tokenów, wydatki finansowe) | C9.1.2 |
| Limity częstotliwości wywołań wnioskowania, ustalane osobno dla poszczególnych podmiotów bezpieczeństwa oraz globalnie, dostosowane do modelu zagrożeń związanych z ekstrakcją modelu, a nie do ogólnych ograniczeń liczby żądań API | C11.2.2 |

**Typowe błędy:** ograniczanie częstotliwości żądań na poziomie punktu końcowego bez uwzględniania sesji agenta; pomijanie równoległego wywoływania wielu narzędzi przy ustalaniu budżetów; traktowanie ochrony przed ekstrakcją modelu jak zwykłego ograniczania liczby żądań.

---

## AD.10 Izolacja w środowiskach sandbox i izolacja obciążeń

Izolowanie modeli, narzędzi, agentów i obciążeń sprzętowych w celu ograniczania skutków awarii i zapobiegania przemieszczaniu się atakujących między komponentami systemu.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Uruchamianie modeli AI w izolowanych środowiskach sandbox | C4.1.1 |
| Lista dozwolonych formatów serializacji, które nie umożliwiają wykonywania kodu podczas deserializacji | C4.1.2 |
| Atestacja środowiska uruchomieniowego obciążenia przed załadowaniem modelu | C4.1.3 |
| Poufne wnioskowanie chroniące wagi modelu podczas działania przez izolowane wykonywanie operacji | C4.1.4 |
| Zaufane środowisko wykonawcze z izolacją wymuszaną sprzętowo, szyfrowaniem pamięci i ochroną integralności | C4.2.2 |
| Weryfikacja integralności GPU za pomocą atestacji sprzętowej przed wykonaniem każdego obciążenia | C4.2.3 |
| Partycjonowanie pamięci GPU wraz z jej oczyszczaniem między zadaniami | C4.2.4 |
| Oprogramowanie układowe akceleratorów o przypisanej wersji, podpisane kryptograficznie i poddawane atestacji podczas rozruchu | C4.2.1 |
| Izolowanie procesów, pamięci i dostępu do plików w środowiskach wykonawczych wnioskowania na urządzeniach brzegowych | C4.3.3 |
| Izolacja każdego narzędzia lub wtyczki w środowisku sandbox zgodnie z zasadą najmniejszych uprawnień | C9.3.1 |
| Manifesty narzędzi deklarujące wymagane uprawnienia, limity zasobów oraz wymagania dotyczące walidacji danych wyjściowych | C9.3.3 |
| Egzekwowanie podczas wykonywania uprawnień i limitów zadeklarowanych w manifestach narzędzi | C9.3.4 |
| Izolowanie przetwarzania niezaufanych danych od możliwości wywoływania narzędzi | C9.3.5 |
| Architektoniczne oddzielenie przetwarzania niezaufanych danych wyjściowych narzędzi od operacji wykonywanych przez agenta | C9.3.6 |
| Izolowanie lokalnie uruchamianych serwerów MCP w środowiskach sandbox z minimalnymi uprawnieniami (ograniczony dostęp do systemu plików, sieci i zasobów systemowych) | C10.1.3 |
| Zakaz współdzielenia komponentów środowiska wykonawczego charakterystycznych dla AI między środowiskami programistycznymi, testowymi i produkcyjnymi | C3.4.1 |
| Izolowanie środowisk trenowania i dostrajania modeli od środowiska produkcyjnego | C3.4.2 |

**Typowe błędy:** współdzielenie infrastruktury przez środowiska programistyczne i produkcyjne; przyznawanie środowiskom sandbox narzędzi większych uprawnień, niż jest to konieczne; dopuszczanie, aby procesy przetwarzające niezaufane dane miały dostęp do mechanizmów wywoływania narzędzi.

---

## AD.11 Kontrola sieci i ruchu wychodzącego

Kontrolowanie granic sieciowych, bezpieczeństwa transmisji i przepływu ruchu sieciowego dla obciążeń AI oraz integracji MCP.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Uwierzytelniony i szyfrowany transport zdalny MCP wykorzystujący streamable HTTP | C10.3.1 |
| Ograniczenie transportu MCP przez stdio do kontrolowanych środowisk lokalnych | C10.3.2 |
| Niezależna walidacja nagłówków `Origin` i `Host` w mechanizmach transportowych opartych na HTTP (ochrona przed DNS rebinding) | C10.3.3 |
| Egzekwowanie przez klienta MCP minimalnej dopuszczalnej wersji protokołu (ochrona przed atakami downgrade) | C10.3.4 |
| Ograniczenie połączeń między akceleratorami do zatwierdzonych topologii i uwierzytelnionych punktów końcowych | C4.2.5 |

**Typowe błędy:** udostępnianie mechanizmów transportowych stdio lub SSE poza komputerem lokalnym; pomijanie walidacji nagłówków `Origin` i `Host`, co umożliwia ataki DNS rebinding; akceptowanie obniżonych wersji protokołu.

---

## AD.12 Bezpieczeństwo łańcucha dostaw i integralność artefaktów

Weryfikowanie pochodzenia i autentyczności modeli, zbiorów danych, frameworków i komponentów MCP oraz utrzymywanie wykazu komponentów systemu AI (AI BOM).

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Prowadzenie w rejestrze modeli wykazu wszystkich wdrożonych artefaktów modeli oraz informacji o ich pochodzeniu | C3.1.1 |
| Skanowanie modeli pod kątem złośliwego kodu przed importem | C6.1.1 |
| Pobieranie wag modeli, zbiorów danych i adapterów dostrajania wyłącznie z zatwierdzonych źródeł | C6.1.2 |
| Weryfikacja integralności każdego artefaktu modelu pochodzącego od podmiotu trzeciego | C6.1.3 |
| Wymaganie pomyślnego przejścia zestawu testów akceptacyjnych zachowania modelu przed jego przeniesieniem poza środowisko programistyczne | C6.1.4 |
| Wersjonowany, czytelny maszynowo wykaz komponentów AI BOM dla każdego artefaktu modelu (zbiory danych, wagi, licencje, deklaracje pochodzenia danych) | C6.2.1 |
| Podpisywanie kryptograficzne wykazów AI BOM przed wdrożeniem | C6.2.2 |
| Kontrole kompletności AI BOM powodujące niepowodzenie procesu budowania w przypadku braku metadanych komponentów | C6.2.3 |
| Pozyskiwanie komponentów MCP wyłącznie z zaufanych źródeł i kryptograficzna weryfikacja ich autentyczności | C10.1.1 |
| Dopuszczanie wyłącznie serwerów MCP znajdujących się na liście dozwolonych elementów | C10.1.2 |

**Typowe błędy:** traktowanie wykazów AI BOM jako statycznych dokumentów zamiast podpisanych, wersjonowanych artefaktów; brak skanowania wag wcześniej wytrenowanych modeli pod kątem ukrytych mechanizmów dostępu; pobieranie modeli z niezatwierdzonych rejestrów.

---

## AD.13 Zarządzanie cyklem życia modelu, wdrażaniem i przywracaniem poprzedniej wersji

Zarządzanie walidacją modeli, wdrażaniem, przywracaniem poprzednich wersji oraz integralnością potoków dostrajania.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Automatyczne testy walidacji danych wejściowych, oceny bezpieczeństwa i oczyszczania danych wyjściowych przed wdrożeniem | C3.2.1 |
| Ponowna ocena modeli poddanych kwantyzacji po zakończeniu trenowania, z wykorzystaniem tego samego zestawu testów bezpieczeństwa i zgodności zachowania modelu z założeniami, przed wdrożeniem | C3.2.2 |
| Ponowna ocena bezpieczeństwa wyzwalana zmianami dostawcy modelu, jego wersji lub mechanizmu kierowania żądań | C3.2.3 |
| Mechanizmy wdrażania nowych wersji z automatycznymi warunkami uruchamiania przywrócenia poprzedniej wersji | C3.3.1 |
| Pełne odtwarzanie stanu modelu podczas przywracania poprzedniej wersji | C3.3.2 |
| Odizolowany stan środowiska wykonawczego dla wersji modeli działających równolegle | C3.3.3 |
| Wersjonowanie modeli nagrody RLHF i weryfikacja ich integralności przed rozpoczęciem trenowania | C3.5.1 |
| Wykrywanie wykorzystywania luk w mechanizmie nagradzania (reward hacking) lub nadmiernej optymalizacji względem modelu nagrody podczas etapów RLHF | C3.5.2 |
| Weryfikowanie integralności na każdym etapie wieloetapowych potoków dostrajania | C3.5.3 |
| Rejestrowanie punktów kontrolnych procesu dostrajania modelu jako odrębnych artefaktów | C3.5.4 |

**Typowe błędy:** brak testowania procedury przywracania poprzedniej wersji przed wystąpieniem potrzeby jej użycia; pozostawianie artefaktów wycofanych modeli w pamięciach podręcznych systemów obsługujących wnioskowanie; traktowanie modeli nagrody jako statycznych elementów infrastruktury zamiast wersjonowanych i weryfikowanych artefaktów.

---

## AD.14 Integralność danych treningowych i zarządzanie nimi

Pozyskiwanie, weryfikowanie i dokumentowanie danych treningowych w sposób umożliwiający wykrywanie i śledzenie nieautoryzowanych modyfikacji, zatruwania danych oraz ich uszkodzeń.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Minimalizacja danych do cech, atrybutów i pól niezbędnych do realizacji zadeklarowanego celu | C1.1.1 |
| Aktualny wykaz wszystkich źródeł danych treningowych (pochodzenie, podmiot odpowiedzialny, licencja, metoda gromadzenia, ograniczenia wykorzystania, historia przetwarzania) | C1.1.2 |
| Znakowanie wodne zbiorów danych w celu przypisywania ich wykorzystania określonym podmiotom i wykrywania nieautoryzowanego użycia | C1.1.5 |
| Kontrola dostępu do platform etykietowania, ograniczająca możliwość tworzenia, modyfikowania i zatwierdzania anotacji | C1.2.1 |
| Wykrywanie zatruwania danych w potokach trenowania i dostrajania modeli | C1.3.1 |
| Progi pewności i kontrole spójności etykiet generowanych automatycznie | C1.3.2 |
| Ocena stronniczości modeli wykorzystywanych do podejmowania decyzji istotnych dla bezpieczeństwa | C1.3.3 |
| Mechanizmy ochrony przed atakami typu clean-label poisoning | C1.3.5 |
| Śledzenie pochodzenia i przekształceń zbiorów danych (przekształcenia, augmentacje, operacje scalania) | C12.5.1 |
| Rejestrowanie wszystkich działań związanych z etykietowaniem danych | C12.5.2 |
| Oznaczanie każdego wprowadzanego dokumentu podczas zapisu (źródło, tożsamość podmiotu dokonującego zapisu, znacznik czasu) | C12.5.4 |

**Typowe błędy:** brak skanowania zbiorów danych do dostrajania pod kątem zatruwania; gromadzenie większej liczby atrybutów, niż wymaga tego cel przetwarzania; utrata informacji o pochodzeniu i przekształceniach zbiorów danych podczas ich modyfikowania i scalania.

---

## AD.15 Bezpieczeństwo pamięci, osadzeń i RAG

Zabezpieczanie magazynów wektorowych, potoków przetwarzania pamięci oraz mechanizmów generowania wspomaganego wyszukiwaniem (RAG) przed wyciekiem danych, zatruwaniem i fałszowaniem informacji o pochodzeniu.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Unikalność identyfikatorów wektorów i przestrzeni nazw w obrębie każdego dzierżawcy, zapobiegająca kolizjom między dzierżawcami | C8.1.1 |
| Niezmienność znaczników metadanych dokumentów po ich pierwszym zapisaniu | C8.1.2 |
| Egzekwowanie ograniczeń zakresu uprawnień podczas operacji pobierania danych | C8.1.3 |
| Wykrywanie i maskowanie, tokenizacja lub usuwanie pól zawierających informacje wrażliwe przed utworzeniem osadzeń | C8.2.1 |
| Wykrywanie, odrzucanie lub poddawanie kwarantannie treści manipulujących procesem pobierania danych przed ich wektoryzacją | C8.2.4 |
| Oznaczanie wektorów odstających i poddawanie ich kwarantannie przed dodaniem do indeksów produkcyjnych | C8.2.2 |
| Weryfikacja źródła przed zapisaniem danych wyjściowych agentów lub narzędzi w zaufanej pamięci | C8.2.3 |
| Sprawdzanie nowych zapisów pamięci pod kątem sprzeczności, z generowaniem alertów w przypadku wykrycia konfliktów | C8.2.5 |
| Wykluczanie wygasłych wektorów z wyników pobierania danych | C8.3.1 |
| Możliwość resetowania pamięci | C8.3.2 |
| Przechowywanie treści poddanych kwarantannie przy jednoczesnym wykluczaniu ich ze wszystkich wyników pobierania danych | C8.3.3 |
| Przypisywanie odpowiedzi RAG do dokumentów źródłowych | C7.4.1 |
| Wyprowadzanie informacji o źródłach odpowiedzi RAG z metadanych pobierania danych, a nie generowanie ich przez model | C7.4.2 |
| Możliwość prześledzenia twierdzeń zawartych w odpowiedziach RAG do pobranych fragmentów danych źródłowych | C7.4.3 |

**Typowe błędy:** automatyczne zapisywanie danych wyjściowych narzędzi w zaufanej pamięci bez walidacji; udostępnianie wygasłych wektorów lub wektorów poddanych kwarantannie; dopuszczanie do generowania przez model sfabrykowanych odwołań do źródeł zamiast wyprowadzania ich z metadanych pobierania danych.

---

## AD.16 Odporność na ataki adwersarialne i ochrona prywatności

Testowanie i wdrażanie zabezpieczeń przed atakami polegającymi na omijaniu mechanizmów ochronnych, ustalaniu przynależności danych do zbioru treningowego, odwracaniu modelu, ekstrakcji modelu oraz zatruwaniu procesu jego doskonalenia.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Trenowanie lub dostrajanie modelu pod kątem zgodności zachowania z założeniami i wymaganiami bezpieczeństwa w celu ograniczenia generowania niedozwolonych kategorii treści | C11.1.1 |
| Wersjonowany zestaw testów zgodności zachowania modelu z założeniami, uruchamiany przy każdej aktualizacji lub publikacji modelu | C11.1.2 |
| Ocena odporności na znane techniki ataków adwersarialnych właściwe dla danej modalności | C11.1.3 |
| Zwiększanie odporności modeli na adwersarialne dane wejściowe | C11.1.4 |
| Automatyczny mechanizm oceny mierzący częstość generowania szkodliwych treści i sygnalizujący regresje przekraczające ustalony próg | C11.1.5 |
| Blokowanie bezpośredniego ujawniania atrybutów wrażliwych wywnioskowanych przez model | C11.2.1 |
| Kalibracja poziomu pewności predykcji modelu w celu ograniczenia nadmiernej pewności, którą można wykorzystać w atakach wnioskowania | C11.2.3 |
| Optymalizacja z zastosowaniem prywatności różnicowej podczas trenowania na zbiorach danych wrażliwych | C11.2.4 |
| Symulacja ataków polegających na wnioskowaniu o przynależności do zbioru treningowego, wykazująca skuteczność nieprzekraczającą poziomu losowego zgadywania | C11.2.5 |
| Nieudostępnianie surowych danych wyjściowych modelu poza systemem backend oraz dostosowywanie odpowiedzi widocznych na zewnątrz do poziomu ryzyka ekstrakcji modelu | C11.3.2 |
| Znakowanie wodne lub identyfikacja modeli na podstawie charakterystycznych cech (fingerprinting), umożliwiające wykrywanie nieautoryzowanych kopii | C11.3.3 |
| Wykrywanie zatruwania danych oraz obowiązkowa weryfikacja przez człowieka jako zabezpieczenia potoku informacji zwrotnych o naruszeniach bezpieczeństwa | C11.4.3 |

**Typowe błędy:** testowanie wyłącznie znanych wzorców jailbreak bez uwzględniania ataków adaptacyjnych; brak ponownego uruchamiania zestawu testów zgodności zachowania modelu z założeniami po aktualizacjach; ujawnianie surowych wektorów wartości pewności, które mogą ułatwiać ekstrakcję modelu.

---

## AD.17 Rejestrowanie zdarzeń i audyt

Rejestrowanie zdarzeń istotnych dla bezpieczeństwa z zachowaniem kontekstu i integralności wystarczających do odtworzenia przebiegu zdarzeń podczas analizy śledczej oraz ustalenia odpowiedzialności.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Rejestrowanie interakcji z systemem AI wraz z kontekstem sesji i telemetrią charakterystyczną dla AI | C12.1.1 |
| Rejestrowanie decyzji dotyczących filtrowania treści pod kątem bezpieczeństwa i stosowania polityk z poziomem szczegółowości wystarczającym do audytu moderacji treści | C12.1.2 |
| Ustrukturyzowany, interoperacyjny schemat rejestrowania zdarzeń wnioskowania (identyfikator modelu, wykorzystanie tokenów, dostawca, rodzaj operacji) | C12.1.3 |
| Rejestrowanie zdarzeń pobierania danych przez potok RAG (zapytanie, pobrane dokumenty, źródło wiedzy) | C12.1.4 |
| Dzienniki audytowe rejestrujące przebieg zatwierdzania proaktywnych działań o krytycznym znaczeniu dla bezpieczeństwa (tożsamość osoby zatwierdzającej, znacznik czasu, parametry, wynik decyzji) | C12.4.2 |
| Rejestrowanie aktywacji mechanizmów awaryjnego zatrzymania (kill switch) i poleceń wymuszenia zmiany działania systemu (override) | C12.4.3 |
| Niezmienne zapisy audytowe wszystkich zmian modeli | C12.5.3 |

**Typowe błędy:** rejestrowanie poleceń bez usuwania lub maskowania danych wrażliwych; wykorzystywanie modyfikowalnych magazynów dzienników bez ochrony integralności; rejestrowanie działań i zatwierdzeń agentów przy pomijaniu działań wymuszanych przez człowieka, takich jak aktywowanie mechanizmów awaryjnego zatrzymania.

---

## AD.18 Monitorowanie, wykrywanie zagrożeń i reagowanie na incydenty

Wykrywanie nadużyć charakterystycznych dla AI, dryfu i anomalii oraz reagowanie na incydenty.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Automatyczne izolowanie narzędzi wyzwalane naruszeniami polityk | C9.3.8 |
| Wykrywanie prób ekstrakcji modelu na podstawie analizy wzorców zapytań | C11.3.1 |
| Uruchamianie działań reagowania po wykryciu podejrzenia ekstrakcji modelu | C11.3.4 |
| Wykrywanie na podstawie sygnatur i generowanie alertów dotyczących wzorców jailbreak, prompt injection oraz adwersarialnych danych wejściowych | C12.2.1 |
| Wykrywanie anomalii behawioralnych (nietypowe wzorce konwersacji, nadmierna liczba ponawianych prób, systematyczne sondowanie systemu) | C12.2.2 |
| Niestandardowe reguły wykrywania wzorców zagrożeń charakterystycznych dla AI (skoordynowane próby jailbreak, prompt injection, ekstrakcja polecenia systemowego) | C12.2.3 |
| Zdarzenia alertowe dotyczące prób ekstrakcji zawierające metadane podejrzanych zapytań | C12.2.4 |
| Szczegółowe przypisywanie wykorzystania tokenów do użytkownika, sesji, punktu końcowego określonej funkcji oraz zespołu lub przestrzeni roboczej | C12.2.5 |
| Monitorowanie ruchu sieciowego interfejsów API modeli LLM pod kątem wskaźników ukrytych kanałów komunikacji i aktywności typu command-and-control (C2, komunikacja ze złośliwym oprogramowaniem i sterowanie nim) | C12.2.6 |
| Wykrywanie dryfu danych metodami dostosowanymi do rodzaju danych wejściowych (test KS lub PSI dla danych tabelarycznych, metryki odległości osadzeń dla tekstu lub obrazów) | C12.3.1 |
| Monitorowanie danych wyjściowych modelu w celu wykrywania halucynacji | C12.3.2 |
| Monitorowanie częstości występowania halucynacji za pomocą metryk rejestrowanych w sposób ciągły jako szeregi czasowe | C12.3.3 |
| Odróżnianie niewyjaśnionych zmian zachowania od stopniowego dryfu operacyjnego | C12.3.4 |
| Ocena bezpieczeństwa i krajobrazu zagrożeń dotycząca mechanizmów wyzwalających autonomiczne działania | C12.4.1 |

**Typowe błędy:** brak korelacji zdarzeń charakterystycznych dla AI z szerszym kontekstem alertów SIEM; traktowanie wykrywania dryfu jako kontroli okresowej zamiast ciągłego monitorowania; brak narzędzi do analizy śledczej dostosowanych do systemów AI podczas incydentu.

---

## AD.19 Nadzór człowieka i kontrola zatrzymywania systemu

Wymaganie zatwierdzania działań o dużym wpływie przez człowieka oraz zapewnienie niezawodnych, regularnie testowanych mechanizmów zatrzymywania systemu i kontrolowanego ograniczania jego funkcjonalności, pozostających pod kontrolą człowieka.

| Zabezpieczenie / Technika | Identyfikatory wymagań |
| --- | --- |
| Mechanizm awaryjnego zatrzymania na poziomie całego roju agentów (kill switch), zatrzymujący wszystkie aktywne instancje agentów | C9.1.3 |
| Blokowanie podczas wykonywania działań uprzywilejowanych, o dużym wpływie lub nieodwracalnych do czasu otrzymania i zweryfikowania jednoznacznej zgody człowieka | C9.2.1 |
| Żądania zatwierdzenia przedstawiające kompletne, sprowadzone do postaci kanonicznej parametry działań (różnice między wersjami, polecenia, odbiorcy, kwoty, zasoby, zakresy uprawnień), bez obcinania ich zawartości | C9.2.2 |
| Wiarygodna klasyfikacja odwracalności każdego działania o dużym wpływie (tylko do odczytu, odwracalne, odwracalne przy udziale systemów zewnętrznych, nieodwracalne) | C9.2.3 |
| Egzekwowanie klasyfikacji odwracalności podczas wykonywania działań (blokowanie, wymaganie zatwierdzenia lub ograniczanie) | C9.2.4 |
| Ograniczanie wszelkich możliwości samodzielnej modyfikacji przez agenta (przepisywanie poleceń, zmiana listy narzędzi, aktualizacja parametrów) | C9.2.5 |
| Wspomagana przez AI weryfikacja planowanych działań wysokiego ryzyka, uzupełniająca, a nie zastępująca deterministyczny mechanizm egzekwowania polityk | C9.2.6 |
| Ochrona mechanizmu weryfikacji wspomaganej przez AI przed obejściem za pomocą prompt injection | C9.2.7 |
| Kryptograficzne powiązanie zatwierdzeń z parametrami działania, tożsamością podmiotu żądającego, kontekstem wykonania i jednorazową wartością nonce | C9.2.8 |
| Izolowanie materiału kluczowego lub danych uwierzytelniających służących do wydawania zatwierdzeń od środowiska wykonawczego agenta | C9.2.9 |
| Egzekwowanie klasyfikacji odwracalności odpowiadającej działaniu o największym wpływie w całym łańcuchu wieloetapowym lub wieloagentowym | C9.2.10 |
| Ręczny mechanizm awaryjnego zatrzymania (kill switch), umożliwiający natychmiastowe zatrzymanie wnioskowania i generowania danych wyjściowych modelu | C9.6.1 |
| Blokowanie oczekującego działania zgodnie z zasadą fail-closed, jeżeli wymagana zgoda człowieka nie zostanie uzyskana w określonym czasie | C9.6.2 |
| Przekazywanie poleceń awaryjnego zatrzymania niezależnym kanałem komunikacji (out-of-band), odizolowanym od środowiska wykonawczego agenta | C9.6.3 |
| Jednoznaczny komunikat z prośbą o zgodę oraz możliwość anulowania instalacji lokalnego serwera MCP | C10.4.7 |

**Typowe błędy:** dokumentowanie polityki działań wysokiego ryzyka bez powiązania jej z mechanizmem kontroli podczas wykonywania; kryptograficzne wiązanie zatwierdzenia z parametrami bez uwzględnienia tożsamości i kontekstu; stosowanie zasady fail-open, gdy osoba zatwierdzająca nie odpowiada; zakładanie, że mechanizm awaryjnego zatrzymania wykorzystujący kanał dostępny dla agenta będzie skuteczny po jego przejęciu; wdrożenie mechanizmu awaryjnego zatrzymania bez jego testowania.

---

## Źródła

* [NIST AI Risk Management Framework 1.0](https://nvlpubs.nist.gov/nistpubs/ai/nist.ai.100-1.pdf)
* [ISO/IEC 42001:2023: AI Management Systems Requirements](https://www.iso.org/standard/42001)
* [OWASP Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
* [OWASP Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/)
* [NIST SP 800-218A: Secure Software Development Practices for Generative AI](https://csrc.nist.gov/pubs/sp/800/218/a/final)
