---

layout: col-sidebar
title: "M3: Niedostatecznie zabezpieczone uwierzytelnianie i autoryzacja"
---

# Źródła zagrożeń

**Zależne od aplikacji**

Źródła zagrożeń wykorzystujące podatności w mechanizmach uwierzytelniania i autoryzacji zazwyczaj czynią to za pomocą zautomatyzowanych ataków, w których wykorzystywane są dostępne narzędzia lub narzędzia stworzone specjalnie w tym celu.

# Wektory ataku

**Możliwość wykorzystania: ŁATWA**

Po rozpoznaniu podatności w schemacie uwierzytelniania lub autoryzacji atakujący może wykorzystać te słabe punkty na dwa sposoby. Może sfałszować lub obejść uwierzytelnianie, wysyłając żądania usług bezpośrednio do serwera backendowego aplikacji mobilnej, z pominięciem bezpośredniej interakcji z aplikacją mobilną. Może również zalogować się do aplikacji jako uprawniony użytkownik po pomyślnym przejściu kontroli uwierzytelniania, a następnie zastosować technikę Force Browsing (wymuszony dostęp do zasobów) w celu uzyskania dostępu do podatnego endpointu i wykonania funkcji administracyjnych. Obie metody wykorzystania podatności są zazwyczaj realizowane za pomocą złośliwego oprogramowania mobilnego znajdującego się na urządzeniu lub botnetów należących do atakującego.

# Słaby punkt bezpieczeństwa

**Powszechność: CZĘSTA**

**Wykrywalność: ŚREDNIA**

W celu przeprowadzenia testów niedostatecznie zabezpieczonych schematów autoryzacji i uwierzytelniania w aplikacjach mobilnych osoby przeprowadzające testy mogą stosować różne strategie. W przypadku autoryzacji mogą przeprowadzać ataki na kod binarny aplikacji mobilnej i podejmować próby wykonania funkcji wymagających podwyższonych uprawnień, które powinny być dostępne wyłącznie dla użytkownika o wyższym poziomie uprawnień, szczególnie gdy aplikacja mobilna działa w trybie offline. Powinny również podejmować próby wykonania funkcji wymagających podwyższonych uprawnień przy użyciu tokena sesji o ograniczonych uprawnieniach w odpowiednich żądaniach POST/GET kierowanych do serwera backendowego w celu wykonania funkcji wrażliwych z punktu widzenia bezpieczeństwa.

Niedostatecznie zabezpieczone lub brakujące schematy autoryzacji mogą potencjalnie umożliwić atakującemu wykonywanie funkcji, do których nie powinien mieć uprawnień, przy użyciu konta uwierzytelnionego użytkownika aplikacji mobilnej o ograniczonych uprawnieniach. Ryzyko ataku polegającego na eskalacji uprawnień wzrasta, gdy decyzje dotyczące autoryzacji są podejmowane na urządzeniu mobilnym zamiast na zdalnym serwerze. Taka sytuacja może często wynikać z wymagań dotyczących możliwości korzystania z aplikacji mobilnej w trybie offline.

W przypadku niedostatecznie zabezpieczonych schematów uwierzytelniania osoby przeprowadzające testy mogą podejmować ataki na kod binarny aplikacji mobilnej działającej w trybie offline, mające na celu obejście uwierzytelniania w trybie offline, a następnie wykonanie funkcji, które powinny wymagać takiego uwierzytelniania. Powinny również podejmować próby anonimowego wykonywania funkcji serwera backendowego poprzez usunięcie tokenów sesji z żądań POST/GET dotyczących funkcji aplikacji mobilnej.

Niedostatecznie zabezpieczone lub brakujące schematy uwierzytelniania mogą umożliwić atakującemu anonimowe wykonywanie funkcji aplikacji mobilnej lub wykorzystywanego przez nią serwera backendowego. Te słabe punkty uwierzytelniania w aplikacjach mobilnych są dość powszechne ze względu na formę interfejsu wprowadzania danych na urządzeniach mobilnych, która często skłania do stosowania krótkich haseł lub czterocyfrowych kodów PIN.

Aplikacje mobilne mają specyficzne wymagania dotyczące uwierzytelniania, które mogą różnić się od tradycyjnych schematów uwierzytelniania w aplikacjach webowych, głównie ze względu na odmienne wymagania dotyczące dostępności. W przeciwieństwie do tradycyjnych aplikacji webowych, w których oczekuje się, że użytkownicy będą korzystać z połączenia internetowego i uwierzytelniać się w czasie rzeczywistym za pośrednictwem serwera backendowego, aplikacje mobilne mogą podlegać wymaganiom dotyczącym ciągłości działania, które wymuszają uwierzytelnianie w trybie offline ze względu na zawodność lub nieprzewidywalność mobilnych połączeń internetowych. Wymóg ten może znacząco wpływać na czynniki, które programiści muszą uwzględniać podczas implementowania uwierzytelniania w aplikacjach mobilnych.

# Wpływ techniczny

**Wpływ: POWAŻNY**

Konsekwencje techniczne niedostatecznie zabezpieczonej autoryzacji i uwierzytelniania w systemie mogą być rozległe, znaczące i podobne do siebie, zależnie przede wszystkim od rodzaju funkcji wykonywanych z nadmiernymi uprawnieniami. Na przykład w przypadku niedostatecznie zabezpieczonej autoryzacji wykonywanie funkcji zdalnego lub lokalnego administrowania z nadmiernymi uprawnieniami może prowadzić do zniszczenia systemów lub utraty dostępu do informacji wrażliwych.

Konsekwencje techniczne niedostatecznie zabezpieczonego uwierzytelniania występują, gdy rozwiązanie nie jest w stanie zidentyfikować użytkownika wysyłającego żądanie wykonania działania. Może to bezpośrednio skutkować niemożnością rejestrowania lub audytowania aktywności użytkownika, ponieważ nie można ustalić jego tożsamości. Brak weryfikacji tożsamości przyczynia się do niemożności wykrycia źródła ataku, zrozumienia charakteru wykorzystanych mechanizmów ataku lub opracowania strategii zapobiegania przyszłym atakom.

Ponadto nieprawidłowości w uwierzytelnianiu mogą również ujawniać słabe punkty mechanizmów autoryzacji. Gdy mechanizmy kontroli uwierzytelniania zawodzą, rozwiązanie nie jest w stanie zweryfikować tożsamości użytkownika, która jest ściśle powiązana z jego rolą i przypisanymi uprawnieniami. Jeżeli atakujący może anonimowo wykonywać funkcje wrażliwe z punktu widzenia bezpieczeństwa, oznacza to, że kod nie weryfikuje uprawnień użytkownika wysyłającego żądanie wykonania działania. W konsekwencji anonimowe wykonywanie kodu wskazuje na nieprawidłowości zarówno w mechanizmach kontroli uwierzytelniania, jak i autoryzacji.

# Wpływ biznesowy

**Wpływ: POWAŻNY**

Wpływ biznesowy niedostatecznie zabezpieczonego uwierzytelniania i autoryzacji zazwyczaj obejmuje co najmniej następujące konsekwencje:

- Szkody wizerunkowe;
- Kradzież informacji;
- Oszustwo;
- Nieautoryzowany dostęp do danych.

# Czy moja aplikacja jest podatna na zagrożenie „Niedostatecznie zabezpieczone uwierzytelnianie i autoryzacja”?

Zrozumienie różnicy między uwierzytelnianiem a autoryzacją ma kluczowe znaczenie podczas oceny bezpieczeństwa aplikacji mobilnych. Uwierzytelnianie identyfikuje osobę, natomiast autoryzacja weryfikuje, czy zidentyfikowana osoba posiada uprawnienia niezbędne do wykonania określonego działania. Oba te aspekty są ze sobą ściśle powiązane, ponieważ kontrola autoryzacji powinna następować bezpośrednio po uwierzytelnieniu żądania pochodzącego z urządzenia mobilnego.

Niedostatecznie zabezpieczona autoryzacja może wystąpić, gdy organizacja nie uwierzytelnia osoby przed obsłużeniem żądania skierowanego do endpointu API z urządzenia mobilnego, ponieważ przeprowadzenie kontroli autoryzacji przychodzącego żądania bez ustalenia tożsamości podmiotu wysyłającego żądanie jest praktycznie niemożliwe.

Poniżej przedstawiono niektóre łatwe do rozpoznania oznaki niedostatecznie zabezpieczonej autoryzacji:

* **Występowanie podatności Insecure Direct Object Reference (IDOR)** – wykrycie podatności IDOR może sugerować, że kod nie przeprowadza prawidłowej kontroli autoryzacji.
* **Ukryte endpointy** – programiści mogą pomijać kontrolę autoryzacji ukrytych funkcji backendu, zakładając, że dostęp do nich uzyska wyłącznie użytkownik posiadający odpowiednią rolę.
* **Przesyłanie ról lub uprawnień użytkownika** – jeżeli aplikacja mobilna przesyła role lub uprawnienia użytkownika do systemu backendowego jako część żądania, może to wskazywać na niedostatecznie zabezpieczoną autoryzację.

Podobnie aplikacje mobilne mogą wykazywać różne oznaki niedostatecznie zabezpieczonego uwierzytelniania:

* **Anonimowe wywoływanie API backendu** – możliwość wysyłania przez aplikację żądań usług API backendu bez przekazywania tokena dostępu może wskazywać na niedostatecznie zabezpieczone uwierzytelnianie.
* **Lokalne przechowywanie haseł lub sekretów współdzielonych** – jeżeli aplikacja przechowuje hasła lub sekrety współdzielone lokalnie na urządzeniu, może to być oznaką niedostatecznie zabezpieczonego uwierzytelniania.
* **Słaba polityka haseł** – stosowanie uproszczonego procesu wprowadzania haseł może wskazywać na niedostatecznie zabezpieczone uwierzytelnianie.
* **Korzystanie z funkcji takich jak Face ID i Touch ID** – wykorzystywanie funkcji takich jak Face ID lub Touch ID może wskazywać na niedostatecznie zabezpieczone uwierzytelnianie.

# Jak zapobiegać zagrożeniom wynikającym z niedostatecznie zabezpieczonego uwierzytelniania i autoryzacji?

Aby zapobiegać zagrożeniom wynikającym zarówno z niedostatecznie zabezpieczonego uwierzytelniania, jak i autoryzacji, należy unikać słabych wzorców i wzmacniać mechanizmy bezpieczeństwa.

**Unikaj słabych wzorców**

Należy unikać niezabezpieczonych wzorców projektowych uwierzytelniania w aplikacjach mobilnych:

* Jeżeli przenosisz aplikację webową do jej mobilnego odpowiednika, zapewnij zgodność wymagań dotyczących uwierzytelniania w aplikacji mobilnej z wymaganiami komponentu aplikacji webowej. Uwierzytelnianie nie powinno być możliwe przy użyciu mniejszej liczby składników niż w przypadku korzystania z przeglądarki internetowej.
* Lokalne uwierzytelnianie użytkowników może prowadzić do powstawania podatności umożliwiających obejście zabezpieczeń po stronie klienta. Jeżeli aplikacja przechowuje dane lokalnie, procedura uwierzytelniania może zostać ominięta na urządzeniach po jailbreaku poprzez manipulację w czasie wykonywania lub modyfikację kodu binarnego. Jeżeli uwierzytelnianie w trybie offline stanowi istotny wymóg biznesowy, zapoznaj się z dodatkowymi wytycznymi dotyczącymi zapobiegania atakom na kod binarny aplikacji mobilnej.
* W miarę możliwości obsługuj wszystkie żądania uwierzytelniania po stronie serwera. Po pomyślnym uwierzytelnieniu dane aplikacji zostaną załadowane na urządzenie mobilne, co zapewni ich dostępność wyłącznie po pomyślnym uwierzytelnieniu.
* Jeżeli przechowywanie danych po stronie klienta jest konieczne, szyfruj dane przy użyciu klucza szyfrowania bezpiecznie wyprowadzonego z danych uwierzytelniających wykorzystywanych przez użytkownika do logowania. Istnieje jednak dodatkowe ryzyko odszyfrowania danych w wyniku ataków na kod binarny.
* Funkcja „Zapamiętaj mnie” nigdy nie powinna przechowywać hasła użytkownika na urządzeniu.
* Aplikacje mobilne powinny w miarę możliwości wykorzystywać token uwierzytelniający przypisany do urządzenia, który użytkownik może odwołać z poziomu aplikacji mobilnej, ograniczając ryzyko nieautoryzowanego dostępu w przypadku kradzieży lub utraty urządzenia.
* Unikaj wykorzystywania do uwierzytelniania użytkowników wartości możliwych do podrobienia, w tym identyfikatorów urządzeń lub danych geolokalizacyjnych.
* Utrzymywanie stanu uwierzytelnienia w aplikacjach mobilnych powinno wymagać świadomego włączenia przez użytkownika i nie powinno być domyślnie aktywne.
* W miarę możliwości unikaj zezwalania użytkownikom na stosowanie czterocyfrowych kodów PIN jako haseł uwierzytelniających.

**Wzmacniaj mechanizmy uwierzytelniania**

* Programiści powinni zakładać, że wszystkie mechanizmy kontroli autoryzacji i uwierzytelniania po stronie klienta mogą zostać ominięte przez użytkowników działających w złej wierze. Wzmocnienie tych mechanizmów bezpieczeństwa po stronie serwera ma kluczowe znaczenie.
* Ze względu na wymagania dotyczące korzystania z aplikacji w trybie offline aplikacje mobilne mogą wymagać przeprowadzania lokalnych kontroli uwierzytelniania lub autoryzacji. W takich przypadkach programiści powinni wdrażać lokalne mechanizmy kontroli integralności w celu wykrywania wszelkich nieautoryzowanych zmian kodu. Zapoznaj się z dodatkowymi wytycznymi dotyczącymi wykrywania ataków na kod binarny i reagowania na nie.
* Wykorzystuj Face ID i Touch ID do odblokowywania sekretów zabezpieczonych biometrycznie oraz do bezpiecznej ochrony wrażliwych danych wykorzystywanych do uwierzytelniania, takich jak tokeny sesji.

**Zapobieganie niedostatecznie zabezpieczonej autoryzacji**

Aby zapobiegać zagrożeniom wynikającym z niedostatecznie zabezpieczonej autoryzacji:

* Systemy backendowe powinny niezależnie weryfikować role i uprawnienia uwierzytelnionego użytkownika. Nie polegaj na informacjach dotyczących ról lub uprawnień pochodzących z urządzenia mobilnego.
* Zakładaj, że wszystkie mechanizmy autoryzacji po stronie klienta mogą zostać ominięte, dlatego w miarę możliwości wzmacniaj mechanizmy kontroli autoryzacji po stronie serwera.
* Jeżeli przeprowadzanie kontroli autoryzacji w trybie offline w kodzie aplikacji mobilnej jest konieczne, programiści powinni stosować lokalne mechanizmy kontroli integralności w celu wykrywania nieautoryzowanych zmian kodu.

# Przykładowe scenariusze ataków

Poniższe scenariusze przedstawiają słabe mechanizmy kontroli uwierzytelniania lub autoryzacji w aplikacjach mobilnych:

**Scenariusz nr 1:** Ukryte żądania usług: programiści zakładają, że wyłącznie uwierzytelnieni użytkownicy będą mogli generować żądania usług, które aplikacja mobilna przesyła do swojego backendu w celu przetworzenia. Podczas przetwarzania żądania kod serwera nie weryfikuje, czy przychodzące żądanie jest powiązane ze znanym użytkownikiem. W rezultacie atakujący przesyłają żądania usług do usługi backendowej i anonimowo wykonują funkcje mające wpływ na uprawnionych użytkowników rozwiązania.

**Scenariusz nr 2:** Poleganie na interfejsie użytkownika: programiści zakładają, że wyłącznie autoryzowani użytkownicy będą mogli dostrzec istnienie określonej funkcji w swojej aplikacji mobilnej. Oczekują zatem, że jedynie użytkownicy posiadający odpowiednie uprawnienia będą mogli wysyłać żądania wykonania usługi ze swoich urządzeń mobilnych. Kod backendu przetwarzający żądanie nie weryfikuje, czy tożsamość powiązana z żądaniem posiada uprawnienia do wykonania usługi. W rezultacie atakujący mogą zdalnie wykonywać funkcje administracyjne przy użyciu kont użytkowników o stosunkowo ograniczonych uprawnieniach.

**Scenariusz nr 3:** Wymagania dotyczące użyteczności: ze względu na wymagania dotyczące użyteczności aplikacje mobilne dopuszczają stosowanie czterocyfrowych haseł. Kod serwera prawidłowo przechowuje hasła w postaci wartości skrótu. Jednak ze względu na bardzo małą długość haseł atakujący może szybko ustalić ich pierwotne wartości przy użyciu tablic tęczowych. Jeżeli plik haseł lub magazyn danych na serwerze zostanie skompromitowany, atakujący będzie mógł szybko ustalić hasła użytkowników.

**Scenariusz nr 4:** Insecure Direct Object Reference (IDOR): użytkownik wysyła żądanie do endpointu REST API backendu, zawierające identyfikator podmiotu wykonującego działanie oraz token typu bearer OAuth. Użytkownik umieszcza swój identyfikator w adresie URL żądania, a token dostępu przekazuje w standardowym nagłówku żądania. Backend weryfikuje obecność tokena typu bearer, lecz nie waliduje identyfikatora podmiotu powiązanego z tym tokenem. W konsekwencji użytkownik może zmodyfikować identyfikator podmiotu i uzyskać informacje dotyczące kont innych użytkowników w ramach żądania REST API.

**Scenariusz nr 5:** Przesyłanie ról LDAP: użytkownik wysyła żądanie do endpointu REST API backendu, zawierające standardowy token typu bearer OAuth oraz nagłówek z listą grup LDAP, do których należy użytkownik. Podczas obsługi żądania backend waliduje token typu bearer, a następnie sprawdza otrzymane grupy LDAP pod kątem odpowiedniego członkostwa przed wykonaniem funkcji wrażliwych z punktu widzenia bezpieczeństwa. System backendowy nie przeprowadza jednak niezależnej walidacji członkostwa w grupach LDAP, lecz polega na otrzymanych od użytkownika informacjach LDAP. Użytkownik może zmodyfikować nagłówek żądania, zadeklarować członkostwo w dowolnej grupie LDAP i wykonywać funkcje administracyjne.

# Źródła

- OWASP
    - [OWASP](https://www.owasp.org/index.php/OWASP_Top_Ten)
- Zewnętrzne
    - [Źródła zewnętrzne](http://cwe.mitre.org/)
