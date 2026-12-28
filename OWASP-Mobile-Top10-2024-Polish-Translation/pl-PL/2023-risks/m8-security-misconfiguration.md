---
layout: col-sidebar
title: "M8: Błędna konfiguracja zabezpieczeń"
---

# Źródła zagrożeń

**Zależne od aplikacji**

Błędna konfiguracja zabezpieczeń w aplikacjach mobilnych odnosi się do nieprawidłowej konfiguracji ustawień zabezpieczeń, uprawnień i mechanizmów bezpieczeństwa, która może prowadzić do powstania podatności oraz nieautoryzowanego dostępu. Źródłami zagrożeń, które mogą wykorzystywać błędną konfigurację zabezpieczeń, są atakujący dążący do uzyskania nieautoryzowanego dostępu do danych wrażliwych lub wykonywania złośliwych działań. Źródłem zagrożenia może być atakujący posiadający fizyczny dostęp do urządzenia lub złośliwa aplikacja znajdująca się na urządzeniu, która wykorzystuje błędną konfigurację zabezpieczeń do wykonywania nieautoryzowanych działań w kontekście docelowej podatnej aplikacji.

# Wektory ataku

**Możliwość wykorzystania: TRUDNA**

Błędna konfiguracja zabezpieczeń w aplikacjach mobilnych może zostać wykorzystana za pośrednictwem różnych wektorów ataku, w tym:

- Niebezpieczne ustawienia domyślne: aplikacje mobilne często są dostarczane z konfiguracjami domyślnymi, które mogą zawierać słabe ustawienia zabezpieczeń lub zbędne uprawnienia, co czyni je podatnymi na ataki.
- Nieprawidłowe mechanizmy kontroli dostępu: błędnie skonfigurowane mechanizmy kontroli dostępu mogą umożliwiać nieuprawnionym użytkownikom uzyskanie dostępu do danych wrażliwych lub wykonywanie działań wymagających podwyższonych uprawnień.
- Słabe szyfrowanie lub obliczanie wartości skrótu: nieprawidłowo zaimplementowane lub słabe algorytmy szyfrowania i obliczania wartości skrótu mogą zostać wykorzystane do uzyskania dostępu do informacji wrażliwych.
- Brak bezpiecznej komunikacji: niestosowanie bezpiecznych protokołów komunikacyjnych, takich jak SSL/TLS, może narażać dane wrażliwe na podsłuch i ataki Man-in-the-Middle (MITM).
- Niezabezpieczone przechowywanie danych: przechowywanie danych wrażliwych, takich jak hasła lub klucze API, w niezabezpieczony sposób, np. w postaci tekstu jawnego lub z wykorzystaniem słabego szyfrowania, może prowadzić do nieautoryzowanego dostępu.
- Niebezpieczne uprawnienia do plików: przechowywanie plików aplikacji z uprawnieniami do odczytu lub zapisu dla wszystkich użytkowników, bądź z obydwoma rodzajami uprawnień.
- Błędnie skonfigurowane zarządzanie sesjami: nieprawidłowe zarządzanie sesjami może prowadzić do przejęcia sesji, umożliwiając atakującym podszywanie się pod uprawnionych użytkowników.

# Słaby punkt bezpieczeństwa

**Powszechność: CZĘSTA**

**Wykrywalność: ŁATWA**

Błędna konfiguracja zabezpieczeń jest powszechna w aplikacjach mobilnych ze względu na takie czynniki jak ograniczenia czasowe, brak świadomości lub błędy ludzkie podczas tworzenia oprogramowania. Wykrywanie błędnej konfiguracji zabezpieczeń jest stosunkowo łatwe dzięki ręcznemu przeglądowi kodu, testowaniu bezpieczeństwa lub stosowaniu zautomatyzowanych narzędzi skanujących.

Przykłady błędnej konfiguracji zabezpieczeń obejmują:

- Niewyłączenie funkcji debugowania w kompilacjach przeznaczonych do wydania, co może prowadzić do ujawnienia informacji wrażliwych.
- Zezwalanie na korzystanie z niezabezpieczonych protokołów komunikacyjnych, takich jak HTTP, zamiast wymuszania bezpiecznej komunikacji za pośrednictwem HTTPS.
- Pozostawianie domyślnych nazw użytkowników i haseł bez zmian, co ułatwia atakującym uzyskanie dostępu.
- Niedostateczne mechanizmy kontroli dostępu, które umożliwiają nieuprawnionym użytkownikom wykonywanie działań wymagających podwyższonych uprawnień.

# Wpływ techniczny

**Wpływ: POWAŻNY**

Błędna konfiguracja zabezpieczeń może mieć znaczący wpływ techniczny na aplikacje mobilne, obejmujący:

- Nieautoryzowany dostęp do danych wrażliwych: błędne konfiguracje mogą umożliwiać atakującym uzyskanie dostępu do informacji wrażliwych, takich jak dane uwierzytelniające użytkowników, dane osobowe lub poufne dane biznesowe.
- Przejęcie konta lub podszywanie się pod użytkownika: słabe lub błędnie skonfigurowane mechanizmy uwierzytelniania mogą prowadzić do przejęcia konta lub podszywania się pod uprawnionych użytkowników.
- Naruszenia bezpieczeństwa danych: niedostateczne konfiguracje zabezpieczeń mogą prowadzić do naruszeń bezpieczeństwa danych, ujawniając dane wrażliwe osobom nieuprawnionym.
- Kompromitacja systemów backendowych: błędne konfiguracje aplikacji mobilnej mogą zapewnić atakującym punkt zaczepienia umożliwiający kompromitację systemów backendowych lub infrastruktury.

# Wpływ biznesowy

**Wpływ: POWAŻNY**

Błędna konfiguracja zabezpieczeń może mieć poważny wpływ biznesowy, obejmujący:

- Straty finansowe: naruszenia wynikające z błędnej konfiguracji zabezpieczeń mogą prowadzić do strat finansowych, w tym sankcji prawnych, kar finansowych nakładanych przez organy regulacyjne oraz szkód wizerunkowych organizacji.
- Utrata lub kradzież danych: błędne konfiguracje mogą prowadzić do utraty lub kradzieży danych wrażliwych, powodując konsekwencje prawne i finansowe.
- Przestoje i zakłócenia: wykorzystanie błędnej konfiguracji zabezpieczeń może prowadzić do przestojów w działaniu aplikacji, zakłóceń świadczenia usług lub naruszenia bezpieczeństwa funkcjonalności aplikacji, wpływając na doświadczenie użytkownika i działalność operacyjną przedsiębiorstwa.
- Szkody wizerunkowe marki: publicznie ujawnione incydenty bezpieczeństwa mogą zaszkodzić reputacji organizacji, prowadząc do utraty zaufania klientów i potencjalnej utraty możliwości biznesowych.

# Czy moja aplikacja jest podatna na zagrożenie „Błędna konfiguracja zabezpieczeń”?

Aplikacje mobilne są podatne na zagrożenia wynikające z błędnej konfiguracji zabezpieczeń, jeżeli nie zostały prawidłowo skonfigurowane zgodnie z dobrymi praktykami bezpieczeństwa. Typowe oznaki podatności na zagrożenia wynikające z błędnej konfiguracji zabezpieczeń obejmują:

- Brak przeglądu ustawień domyślnych: korzystanie z konfiguracji domyślnych bez przeprowadzenia przeglądu ustawień zabezpieczeń, uprawnień i domyślnych danych uwierzytelniających.
- Brak bezpiecznej komunikacji: korzystanie z nieszyfrowanych lub słabo szyfrowanych kanałów komunikacji.
- Słabe lub brakujące mechanizmy kontroli dostępu: zezwalanie na nieautoryzowany dostęp do funkcjonalności lub danych wrażliwych.
- Brak aktualizacji lub poprawek bezpieczeństwa: niestosowanie niezbędnych aktualizacji lub poprawek bezpieczeństwa aplikacji bądź jej komponentów bazowych.
- Nieprawidłowe przechowywanie danych wrażliwych: przechowywanie danych wrażliwych w postaci tekstu jawnego lub w słabo zabezpieczonych formatach.
- Niebezpieczne ustawienia ścieżek dostępu dostawcy plików: dostawca zawartości plików, który był przeznaczony do wewnętrznego użytku aplikacji, zostaje udostępniony innym aplikacjom lub użytkownikom, co może potencjalnie naruszyć bezpieczeństwo danych wrażliwych lub umożliwić nieautoryzowany dostęp do zasobów aplikacji.
- Eksportowane aktywności (Android): aktywność przeznaczona do wewnętrznego użytku aplikacji zostaje wyeksportowana lub udostępniona za pośrednictwem przeglądarki, bądź jedno i drugie, co zwiększa powierzchnię ataku.

Aby ustalić, czy aplikacja jest podatna na zagrożenia wynikające z błędnej konfiguracji zabezpieczeń, należy przeprowadzić szczegółową ocenę bezpieczeństwa, obejmującą przegląd kodu, testowanie bezpieczeństwa oraz analizę konfiguracji.

# Jak zapobiegać zagrożeniom wynikającym z błędnej konfiguracji zabezpieczeń?

Zapobieganie błędnej konfiguracji zabezpieczeń w aplikacjach mobilnych wymaga przestrzegania praktyk bezpiecznego tworzenia kodu i bezpiecznej konfiguracji. Poniżej przedstawiono niektóre kluczowe środki zapobiegawcze:

- Bezpieczne konfiguracje domyślne: upewnij się, że ustawienia i konfiguracje domyślne są prawidłowo zabezpieczone oraz nie ujawniają informacji wrażliwych ani nie zapewniają zbędnych uprawnień.
- Domyślne dane uwierzytelniające: unikaj stosowania domyślnych danych uwierzytelniających zapisanych na stałe w kodzie.
- Niebezpieczne uprawnienia: unikaj przechowywania plików aplikacji z nadmiernie liberalnymi uprawnieniami, takimi jak uprawnienia do odczytu lub zapisu dla wszystkich użytkowników, bądź oba rodzaje uprawnień.
- Zasada najmniejszych uprawnień: żądaj wyłącznie uprawnień niezbędnych do prawidłowego funkcjonowania aplikacji.
- Bezpieczna konfiguracja sieci: nie zezwalaj na nieszyfrowany ruch sieciowy i w miarę możliwości stosuj przypinanie certyfikatów.
- Wyłączanie debugowania: wyłącz funkcje debugowania w wersji produkcyjnej aplikacji.
- Wyłączanie trybu tworzenia kopii zapasowych (Android): wyłączenie trybu tworzenia kopii zapasowych na urządzeniach z systemem Android zapobiega uwzględnianiu danych aplikacji w kopii zapasowej urządzenia, zapewniając, że dane wrażliwe aplikacji nie są przechowywane w kopii zapasowej urządzenia.
- Ograniczaj powierzchnię ataku aplikacji poprzez eksportowanie wyłącznie tych aktywności, dostawców treści i usług, których eksportowanie jest niezbędne.

# Przykładowe scenariusze ataków

Poniższe scenariusze przedstawiają błędną konfigurację zabezpieczeń w aplikacjach mobilnych:

**Scenariusz nr 1:** Niebezpieczne ustawienia domyślne.

Aplikacja mobilna zostaje wydana z ustawieniami domyślnymi, w których zastosowano słabe konfiguracje zabezpieczeń. Obejmuje to korzystanie z niezabezpieczonych protokołów komunikacyjnych, pozostawienie domyślnych nazw użytkowników i haseł bez zmian oraz niewyłączenie funkcji debugowania w kompilacjach przeznaczonych do wydania. Atakujący wykorzystują te błędne konfiguracje w celu uzyskania nieautoryzowanego dostępu do danych wrażliwych lub wykonywania złośliwych działań.

**Scenariusz nr 2:** Niebezpieczne ustawienia ścieżek dostępu dostawcy plików.

Aplikacja mobilna udostępnia swoją ścieżkę główną w wyeksportowanym dostawcy zawartości plików, umożliwiając innym aplikacjom uzyskanie dostępu do jej zasobów.

**Scenariusz nr 3:** Nadmiernie liberalne uprawnienia do przechowywanych danych.

Aplikacja mobilna przechowuje preferencje współdzielone (Shared Preferences) aplikacji z uprawnieniami do odczytu dla wszystkich użytkowników, umożliwiając innym aplikacjom ich odczytywanie.

**Scenariusz nr 4:** Eksportowana aktywność.

Aplikacja mobilna eksportuje aktywność przeznaczoną do wewnętrznego użytku, zwiększając powierzchnię ataku dostępną dla atakujących.

**Scenariusz nr 5:** Zbędne uprawnienia.

Aplikacja mobilna żąda nadmiernych uprawnień, które nie są niezbędne do realizacji jej podstawowej funkcjonalności. Przykładem może być prosta aplikacja pełniąca funkcję latarki, która żąda dostępu do kontaktów użytkownika, jego lokalizacji oraz aparatu fotograficznego. Naraża to dane użytkownika na niepotrzebne zagrożenia, ponieważ aplikacja może potencjalnie niewłaściwie wykorzystywać przyznane uprawnienia lub nieumyślnie ujawniać informacje wrażliwe.

# Źródła

- OWASP
  - [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0xa8-security-misconfiguration/)
  - [OWASP Top 10](https://owasp.org/Top10/A05_2021-Security_Misconfiguration/)
- Zewnętrzne
  - [Źródła zewnętrzne](http://cwe.mitre.org/)
