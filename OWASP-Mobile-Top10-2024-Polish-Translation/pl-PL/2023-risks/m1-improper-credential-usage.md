---

layout: col-sidebar
title: "M1: Nieprawidłowe użycie danych uwierzytelniających"
---

# Źródła zagrożeń

**Zależne od aplikacji**

Źródła zagrożeń wykorzystujące dane uwierzytelniające zapisane na stałe w kodzie oraz ich nieprawidłowe użycie w aplikacjach mobilnych mogą obejmować zautomatyzowane ataki przeprowadzane za pomocą publicznie dostępnych narzędzi lub narzędzi stworzonych specjalnie w tym celu. Takie źródła zagrożeń mogą potencjalnie zlokalizować i wykorzystać dane uwierzytelniające zapisane na stałe w kodzie lub wykorzystać słabe punkty wynikające z nieprawidłowego użycia danych uwierzytelniających.

# Wektory ataku

**Możliwość wykorzystania: ŁATWA**

Atakujący mogą wykorzystywać podatności wynikające zarówno z zapisywania danych uwierzytelniających na stałe w kodzie, jak i z ich nieprawidłowego użycia. Po zidentyfikowaniu tych podatności atakujący może wykorzystać dane uwierzytelniające zapisane na stałe w kodzie, aby uzyskać nieautoryzowany dostęp do wrażliwych funkcji aplikacji mobilnej. Może również niewłaściwie wykorzystywać dane uwierzytelniające, na przykład uzyskując dostęp za pomocą nieprawidłowo walidowanych lub przechowywanych danych uwierzytelniających, omijając tym samym konieczność uzyskania uprawnionego dostępu.

# Słaby punkt bezpieczeństwa

**Powszechność: CZĘSTA**

**Wykrywalność: ŁATWA**

Nieprawidłowa implementacja mechanizmów zarządzania danymi uwierzytelniającymi, na przykład zapisywanie ich na stałe w kodzie oraz ich niewłaściwa obsługa, może prowadzić do poważnych słabych punktów bezpieczeństwa. Kompleksowy proces testowania bezpieczeństwa powinien mieć na celu identyfikację tych problemów. Na przykład osoby przeprowadzające testy bezpieczeństwa powinny podejmować próby zidentyfikowania danych uwierzytelniających zapisanych na stałe w kodzie źródłowym aplikacji mobilnej lub w dowolnych plikach konfiguracyjnych.

# Wpływ techniczny

**Wpływ: POWAŻNY**

Nieprawidłowe zarządzanie danymi uwierzytelniającymi może mieć szereg istotnych konsekwencji technicznych. Nieuprawnieni użytkownicy mogą uzyskać dostęp do informacji wrażliwych lub funkcji aplikacji mobilnej bądź jej systemów backendowych. Może to prowadzić do naruszeń bezpieczeństwa danych, utraty prywatności użytkowników, oszustw oraz potencjalnego uzyskania dostępu do funkcji administracyjnych.

# Wpływ biznesowy

**Wpływ: POWAŻNY**

Wpływ biznesowy nieprawidłowego zarządzania danymi uwierzytelniającymi, w tym zapisywania ich na stałe w kodzie oraz ich niewłaściwego użycia, może być znaczący:

* Szkody wizerunkowe;
* Kradzież informacji;
* Oszustwo;
* Nieautoryzowany dostęp do danych.

# Czy moja aplikacja jest podatna na zagrożenie „Nieprawidłowe użycie danych uwierzytelniających”?

Niezabezpieczone zarządzanie danymi uwierzytelniającymi może występować, gdy aplikacje mobilne wykorzystują dane uwierzytelniające zapisane na stałe w kodzie lub gdy dane te są niewłaściwie wykorzystywane. Poniżej przedstawiono niektóre oznaki wskazujące, że aplikacja mobilna może być podatna:

* **Dane uwierzytelniające zapisane na stałe w kodzie** – jeżeli aplikacja mobilna zawiera dane uwierzytelniające zapisane na stałe w jej kodzie źródłowym lub w dowolnych plikach konfiguracyjnych, jest to wyraźna oznaka podatności.
* **Niezabezpieczona transmisja danych uwierzytelniających** – jeżeli dane uwierzytelniające są przesyłane bez szyfrowania lub za pośrednictwem niezabezpieczonych kanałów komunikacji, może to wskazywać na podatność.
* **Niezabezpieczone przechowywanie danych uwierzytelniających** – jeżeli aplikacja mobilna przechowuje dane uwierzytelniające użytkowników na urządzeniu w niezabezpieczony sposób, może to stanowić podatność.
* **Słabe uwierzytelnianie użytkowników** – jeżeli uwierzytelnianie użytkowników opiera się na słabych protokołach lub umożliwia łatwe obejście mechanizmów uwierzytelniania, może to być oznaką podatności.

# Jak zapobiegać nieprawidłowemu użyciu danych uwierzytelniających?

Zapobieganie niezabezpieczonemu zarządzaniu danymi uwierzytelniającymi polega na unikaniu zapisywania ich na stałe w kodzie oraz na właściwej obsłudze danych uwierzytelniających użytkowników.

**Unikaj zapisywania danych uwierzytelniających na stałe w kodzie**

Dane uwierzytelniające zapisane na stałe w kodzie mogą zostać łatwo wykryte przez atakujących i ułatwić uzyskanie dostępu nieuprawnionym użytkownikom. Zawsze unikaj zapisywania danych uwierzytelniających na stałe w kodzie aplikacji mobilnej lub w jej plikach konfiguracyjnych.

**Właściwie obsługuj dane uwierzytelniające użytkowników**

Dane uwierzytelniające użytkowników powinny być zawsze bezpiecznie przechowywane, przesyłane i weryfikowane podczas uwierzytelniania:

* Szyfruj dane uwierzytelniające podczas transmisji.
* Nie przechowuj danych uwierzytelniających użytkowników na urządzeniu. Zamiast tego rozważ stosowanie bezpiecznych tokenów dostępu z możliwością odwołania.
* Implementuj protokoły silnego uwierzytelniania użytkowników.
* Regularnie aktualizuj i rotuj wszystkie wykorzystywane klucze API lub tokeny.

# Przykładowe scenariusze ataków

Poniższe scenariusze przedstawiają nieprawidłowe użycie danych uwierzytelniających w aplikacjach mobilnych:

**Scenariusz nr 1:** Dane uwierzytelniające zapisane na stałe w kodzie: atakujący odkrywa dane uwierzytelniające zapisane na stałe w kodzie źródłowym aplikacji mobilnej. Wykorzystuje te dane uwierzytelniające, aby uzyskać nieautoryzowany dostęp do wrażliwych funkcji aplikacji lub jej systemów backendowych.

**Scenariusz nr 2:** Niezabezpieczona transmisja danych uwierzytelniających: atakujący przechwytuje dane uwierzytelniające przesyłane w niezabezpieczony sposób między aplikacją mobilną a jej systemami backendowymi. Wykorzystuje przechwycone dane uwierzytelniające, aby podszyć się pod uprawnionego użytkownika i uzyskać nieautoryzowany dostęp.

**Scenariusz nr 3:** Niezabezpieczone przechowywanie danych uwierzytelniających: atakujący uzyskuje fizyczny dostęp do urządzenia użytkownika i wydobywa dane uwierzytelniające przechowywane przez aplikację mobilną. Wykorzystuje te dane uwierzytelniające, aby uzyskać nieautoryzowany dostęp do konta użytkownika.

# Źródła

- OWASP
    - [OWASP](https://www.owasp.org/index.php/OWASP_Top_Ten)
- Zewnętrzne
    - [Źródła zewnętrzne](http://cwe.mitre.org/)---

layout: col-sidebar
title: "M1: Nieprawidłowe użycie danych uwierzytelniających"
---

# Źródła zagrożeń

**Zależne od aplikacji**

Źródła zagrożeń wykorzystujące dane uwierzytelniające zapisane na stałe w kodzie oraz ich nieprawidłowe użycie w aplikacjach mobilnych mogą obejmować zautomatyzowane ataki przeprowadzane za pomocą publicznie dostępnych narzędzi lub narzędzi stworzonych specjalnie w tym celu. Takie źródła zagrożeń mogą potencjalnie zlokalizować i wykorzystać dane uwierzytelniające zapisane na stałe w kodzie lub wykorzystać słabe punkty wynikające z nieprawidłowego użycia danych uwierzytelniających.

# Wektory ataku

**Możliwość wykorzystania: ŁATWA**

Atakujący mogą wykorzystywać podatności wynikające zarówno z zapisywania danych uwierzytelniających na stałe w kodzie, jak i z ich nieprawidłowego użycia. Po zidentyfikowaniu tych podatności atakujący może wykorzystać dane uwierzytelniające zapisane na stałe w kodzie, aby uzyskać nieautoryzowany dostęp do wrażliwych funkcji aplikacji mobilnej. Może również niewłaściwie wykorzystywać dane uwierzytelniające, na przykład uzyskując dostęp za pomocą nieprawidłowo walidowanych lub przechowywanych danych uwierzytelniających, omijając tym samym konieczność uzyskania uprawnionego dostępu.

# Słaby punkt bezpieczeństwa

**Powszechność: CZĘSTA**

**Wykrywalność: ŁATWA**

Nieprawidłowa implementacja mechanizmów zarządzania danymi uwierzytelniającymi, na przykład zapisywanie ich na stałe w kodzie oraz ich niewłaściwa obsługa, może prowadzić do poważnych słabych punktów bezpieczeństwa. Kompleksowy proces testowania bezpieczeństwa powinien mieć na celu identyfikację tych problemów. Na przykład osoby przeprowadzające testy bezpieczeństwa powinny podejmować próby zidentyfikowania danych uwierzytelniających zapisanych na stałe w kodzie źródłowym aplikacji mobilnej lub w dowolnych plikach konfiguracyjnych.

# Wpływ techniczny

**Wpływ: POWAŻNY**

Nieprawidłowe zarządzanie danymi uwierzytelniającymi może mieć szereg istotnych konsekwencji technicznych. Nieuprawnieni użytkownicy mogą uzyskać dostęp do informacji wrażliwych lub funkcji aplikacji mobilnej bądź jej systemów backendowych. Może to prowadzić do naruszeń bezpieczeństwa danych, utraty prywatności użytkowników, oszustw oraz potencjalnego uzyskania dostępu do funkcji administracyjnych.

# Wpływ biznesowy

**Wpływ: POWAŻNY**

Wpływ biznesowy nieprawidłowego zarządzania danymi uwierzytelniającymi, w tym zapisywania ich na stałe w kodzie oraz ich niewłaściwego użycia, może być znaczący:

* Szkody wizerunkowe;
* Kradzież informacji;
* Oszustwo;
* Nieautoryzowany dostęp do danych.

# Czy moja aplikacja jest podatna na zagrożenie „Nieprawidłowe użycie danych uwierzytelniających”?

Niezabezpieczone zarządzanie danymi uwierzytelniającymi może występować, gdy aplikacje mobilne wykorzystują dane uwierzytelniające zapisane na stałe w kodzie lub gdy dane te są niewłaściwie wykorzystywane. Poniżej przedstawiono niektóre oznaki wskazujące, że aplikacja mobilna może być podatna:

* **Dane uwierzytelniające zapisane na stałe w kodzie** – jeżeli aplikacja mobilna zawiera dane uwierzytelniające zapisane na stałe w jej kodzie źródłowym lub w dowolnych plikach konfiguracyjnych, jest to wyraźna oznaka podatności.
* **Niezabezpieczona transmisja danych uwierzytelniających** – jeżeli dane uwierzytelniające są przesyłane bez szyfrowania lub za pośrednictwem niezabezpieczonych kanałów komunikacji, może to wskazywać na podatność.
* **Niezabezpieczone przechowywanie danych uwierzytelniających** – jeżeli aplikacja mobilna przechowuje dane uwierzytelniające użytkowników na urządzeniu w niezabezpieczony sposób, może to stanowić podatność.
* **Słabe uwierzytelnianie użytkowników** – jeżeli uwierzytelnianie użytkowników opiera się na słabych protokołach lub umożliwia łatwe obejście mechanizmów uwierzytelniania, może to być oznaką podatności.

# Jak zapobiegać nieprawidłowemu użyciu danych uwierzytelniających?

Zapobieganie niezabezpieczonemu zarządzaniu danymi uwierzytelniającymi polega na unikaniu zapisywania ich na stałe w kodzie oraz na właściwej obsłudze danych uwierzytelniających użytkowników.

**Unikaj zapisywania danych uwierzytelniających na stałe w kodzie**

Dane uwierzytelniające zapisane na stałe w kodzie mogą zostać łatwo wykryte przez atakujących i ułatwić uzyskanie dostępu nieuprawnionym użytkownikom. Zawsze unikaj zapisywania danych uwierzytelniających na stałe w kodzie aplikacji mobilnej lub w jej plikach konfiguracyjnych.

**Właściwie obsługuj dane uwierzytelniające użytkowników**

Dane uwierzytelniające użytkowników powinny być zawsze bezpiecznie przechowywane, przesyłane i weryfikowane podczas uwierzytelniania:

* Szyfruj dane uwierzytelniające podczas transmisji.
* Nie przechowuj danych uwierzytelniających użytkowników na urządzeniu. Zamiast tego rozważ stosowanie bezpiecznych tokenów dostępu z możliwością odwołania.
* Implementuj protokoły silnego uwierzytelniania użytkowników.
* Regularnie aktualizuj i rotuj wszystkie wykorzystywane klucze API lub tokeny.

# Przykładowe scenariusze ataków

Poniższe scenariusze przedstawiają nieprawidłowe użycie danych uwierzytelniających w aplikacjach mobilnych:

**Scenariusz nr 1:** Dane uwierzytelniające zapisane na stałe w kodzie: atakujący odkrywa dane uwierzytelniające zapisane na stałe w kodzie źródłowym aplikacji mobilnej. Wykorzystuje te dane uwierzytelniające, aby uzyskać nieautoryzowany dostęp do wrażliwych funkcji aplikacji lub jej systemów backendowych.

**Scenariusz nr 2:** Niezabezpieczona transmisja danych uwierzytelniających: atakujący przechwytuje dane uwierzytelniające przesyłane w niezabezpieczony sposób między aplikacją mobilną a jej systemami backendowymi. Wykorzystuje przechwycone dane uwierzytelniające, aby podszyć się pod uprawnionego użytkownika i uzyskać nieautoryzowany dostęp.

**Scenariusz nr 3:** Niezabezpieczone przechowywanie danych uwierzytelniających: atakujący uzyskuje fizyczny dostęp do urządzenia użytkownika i wydobywa dane uwierzytelniające przechowywane przez aplikację mobilną. Wykorzystuje te dane uwierzytelniające, aby uzyskać nieautoryzowany dostęp do konta użytkownika.

# Źródła

- OWASP
    - [OWASP](https://www.owasp.org/index.php/OWASP_Top_Ten)
- Zewnętrzne
    - [Źródła zewnętrzne](http://cwe.mitre.org/)