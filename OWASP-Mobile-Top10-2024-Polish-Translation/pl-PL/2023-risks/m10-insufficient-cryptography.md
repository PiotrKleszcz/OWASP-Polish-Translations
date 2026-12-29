---

layout: col-sidebar
title: "M10: Niewystarczające zabezpieczenia kryptograficzne"
---

# Źródła zagrożeń

**Zależne od aplikacji**

Podmioty stanowiące zagrożenie, które wykorzystują niebezpieczne rozwiązania kryptograficzne w aplikacjach mobilnych, mogą naruszać poufność, integralność i autentyczność informacji wrażliwych. Do podmiotów tych należą atakujący obierający za cel algorytmy lub implementacje kryptograficzne w celu odszyfrowania danych wrażliwych, osoby wewnątrz organizacji działające w złej wierze, które manipulują procesami kryptograficznymi lub ujawniają klucze szyfrujące, podmioty wspierane przez państwa prowadzące kryptoanalizę w celach wywiadowczych, cyberprzestępcy wykorzystujący słabe szyfrowanie do kradzieży wartościowych danych lub popełniania oszustw finansowych oraz atakujący wykorzystujący podatności w protokołach lub bibliotekach kryptograficznych.

# Wektory ataku

**Możliwość wykorzystania: ŚREDNIA**

Wektor ataku związany z niebezpiecznymi rozwiązaniami kryptograficznymi w aplikacji mobilnej polega na wykorzystywaniu podatności w mechanizmach kryptograficznych stosowanych do ochrony informacji wrażliwych. Atakujący mogą stosować różne techniki, takie jak ataki kryptograficzne, ataki siłowe (brute-force attacks) lub ataki wykorzystujące kanały boczne (side-channel attacks), w celu wykorzystania słabych punktów algorytmów szyfrowania, mechanizmów zarządzania kluczami lub błędów implementacyjnych. Obierając za cel niebezpieczne rozwiązania kryptograficzne, atakujący dążą do odszyfrowania zaszyfrowanych danych, manipulowania procesami kryptograficznymi lub uzyskania nieautoryzowanego dostępu do informacji wrażliwych. Może to prowadzić do naruszeń bezpieczeństwa danych, nieautoryzowanego dostępu do kont użytkowników, naruszenia poufności lub umożliwić fałszowanie danych bądź manipulowanie nimi.

# Słaby punkt bezpieczeństwa

**Powszechność: CZĘSTA**

**Wykrywalność: ŚREDNIA**

Niebezpieczne rozwiązania kryptograficzne w aplikacji mobilnej prowadzą do powstawania słabych punktów bezpieczeństwa, które mogą ograniczać skuteczność środków ochrony kryptograficznej oraz naruszać poufność i integralność danych wrażliwych. Słabe punkty te mogą obejmować stosowanie słabych algorytmów szyfrowania lub niewystarczającej długości kluczy, nieodpowiednie praktyki zarządzania kluczami, nieprawidłowe postępowanie z kluczami szyfrującymi, niebezpieczne generowanie liczb losowych, wadliwą implementację protokołów kryptograficznych lub podatności w bibliotekach bądź frameworkach kryptograficznych. Atakujący mogą wykorzystywać te słabe punkty do obchodzenia mechanizmów szyfrowania, przeprowadzania ataków kryptograficznych, manipulowania danymi lub uzyskiwania nieautoryzowanego dostępu do zaszyfrowanych informacji. Niebezpieczne funkcje skrótu i algorytmy kryptograficzne stanowią istotne słabe punkty bezpieczeństwa aplikacji mobilnych. Podatności te mogą prowadzić do poważnych naruszeń bezpieczeństwa danych i nieautoryzowanego dostępu do informacji wrażliwych. W przypadku stosowania przestarzałych lub słabych funkcji skrótu atakujący mogą wykorzystywać ich słabe punkty do odtwarzania danych na podstawie wartości skrótu, ujawniając ich pierwotną treść. Aby chronić aplikacje mobilne przed tymi zagrożeniami bezpieczeństwa, niezbędne jest stosowanie silnych i nowoczesnych funkcji skrótu oraz algorytmów kryptograficznych, a także przestrzeganie dobrych praktyk szyfrowania i zarządzania kluczami w celu zapewnienia integralności i poufności danych. Regularne audyty bezpieczeństwa i aktualizacje mają również kluczowe znaczenie dla utrzymania najwyższego poziomu ochrony przed potencjalnymi zagrożeniami.

# Wpływ techniczny

**Wpływ: POWAŻNY**

Podatność ta doprowadzi do nieautoryzowanego pozyskania informacji wrażliwych z urządzenia mobilnego.

# Wpływ biznesowy

**Wpływ: POWAŻNY**

Niewystarczające zabezpieczenia kryptograficzne lub niebezpieczne funkcje skrótu w aplikacji mobilnej mogą mieć znaczący wpływ biznesowy. Poniżej przedstawiono niektóre potencjalne konsekwencje:

**Naruszenie bezpieczeństwa danych:** słabe lub niewystarczające zabezpieczenia kryptograficzne mogą ułatwiać atakującym naruszenie poufności danych wrażliwych przechowywanych lub przesyłanych przez aplikację mobilną. Może to skutkować naruszeniem bezpieczeństwa danych, prowadzącym do ujawnienia informacji wrażliwych dotyczących klientów, takich jak dane osobowe umożliwiające identyfikację (PII), informacje finansowe lub własność intelektualna. Takie naruszenia mogą prowadzić do odpowiedzialności prawnej, sankcji regulacyjnych, utraty zaufania klientów oraz szkód wizerunkowych.

**Utrata własności intelektualnej:** niewystarczające zabezpieczenia kryptograficzne mogą zagrażać ochronie zastrzeżonych algorytmów, tajemnic handlowych lub innych elementów własności intelektualnej zawartych w aplikacji mobilnej. Jeżeli atakujący są w stanie odszyfrować i pozyskać te wartościowe informacje, mogą one zostać wykorzystane przez konkurencyjne przedsiębiorstwa w celu uzyskania przewagi konkurencyjnej lub sprzedane na czarnym rynku.

**Straty finansowe:** niewystarczające zabezpieczenia kryptograficzne mogą prowadzić do strat finansowych na wiele sposobów. Przykładowo, jeżeli transakcje płatnicze lub dane finansowe są nieprawidłowo szyfrowane, może to narazić klientów na oszustwa i nieautoryzowany dostęp do ich środków finansowych. Ponadto koszty związane z badaniem naruszeń bezpieczeństwa i podejmowaniem działań naprawczych, wypłacaniem rekompensat poszkodowanym klientom oraz rozwiązywaniem problemów wynikających z następstw prawnych mogą być znaczne.

**Konsekwencje związane ze zgodnością i konsekwencje prawne:** w wielu branżach obowiązują szczególne przepisy dotyczące ochrony danych i prywatności, które wymagają stosowania silnego szyfrowania informacji wrażliwych. Niewystarczające zabezpieczenia kryptograficzne mogą prowadzić do niezgodności z tymi przepisami, skutkując konsekwencjami prawnymi, karami finansowymi lub sankcjami nakładanymi przez organy regulacyjne.

# Czy moja aplikacja jest podatna na zagrożenie „Niewystarczające zabezpieczenia kryptograficzne”?

Niebezpieczne rozwiązania kryptograficzne i niebezpieczne funkcje skrótu mogą występować w aplikacji mobilnej na kilka sposobów:

**Słabe algorytmy szyfrowania:** aplikacja mobilna może wykorzystywać algorytmy szyfrowania, o których wiadomo, że są słabe lub podatne na ataki. Algorytmy te mogą mieć znane słabe punkty, być przestarzałe lub nie zapewniać poziomu bezpieczeństwa niezbędnego do skutecznej ochrony danych wrażliwych.

**Niewystarczająca długość klucza:** niewystarczająca długość klucza może osłabiać siłę szyfrowania. Jeżeli aplikacja mobilna wykorzystuje krótkie lub łatwe do odgadnięcia klucze szyfrujące, atakującym łatwiej jest odszyfrować zaszyfrowane dane za pomocą ataków siłowych lub innych ataków kryptograficznych.

**Nieprawidłowe zarządzanie kluczami:** nieodpowiednie praktyki zarządzania kluczami, takie jak przechowywanie kluczy szyfrujących w niezabezpieczony sposób lub przesyłanie ich w postaci tekstu jawnego, mogą narażać klucze na nieautoryzowany dostęp. Atakujący, którzy uzyskają dostęp do kluczy, mogą bez trudności odszyfrować dane.

**Wadliwa implementacja szyfrowania:** sam proces szyfrowania i odszyfrowywania może zostać nieprawidłowo zaimplementowany lub zawierać błędy programistyczne. Te błędy implementacyjne mogą prowadzić do powstawania podatności, które atakujący mogą wykorzystywać do obchodzenia lub osłabiania zabezpieczeń zapewnianych przez szyfrowanie.

**Niezabezpieczone przechowywanie danych lub kluczy szyfrujących:** jeżeli klucze szyfrujące są przechowywane na urządzeniu mobilnym w niezabezpieczony sposób, np. w postaci tekstu jawnego lub w łatwo dostępnych miejscach, atakujący posiadający fizyczny lub nieautoryzowany dostęp do urządzenia mogą pozyskać klucze i odszyfrować chronione dane. Aplikacja mobilna wykorzystuje słaby algorytm szyfrowania lub stosuje szyfrowanie w nieprawidłowy sposób, np. wykorzystując słaby klucz lub nie zapewniając prawidłowego szyfrowania wszystkich danych wrażliwych. Może to prowadzić do naruszenia bezpieczeństwa danych, jeżeli atakujący może z łatwością obejść mechanizmy szyfrowania lub odszyfrować dane.

**Brak bezpiecznej warstwy transportowej:** podczas przesyłania zaszyfrowanych danych za pośrednictwem sieci kluczowe znaczenie ma stosowanie bezpiecznych protokołów warstwy transportowej, takich jak HTTPS. Jeżeli aplikacja mobilna nie implementuje bezpiecznych protokołów transportowych, zaszyfrowane dane mogą być narażone na przechwycenie lub manipulację podczas transmisji.

**Niewystarczająca walidacja i uwierzytelnianie:** niewystarczająca walidacja i uwierzytelnianie stron uczestniczących w procesie szyfrowania mogą osłabiać ogólny poziom bezpieczeństwa. Bez prawidłowej walidacji atakujący mogą podszywać się pod uprawnione podmioty, przechwytywać zaszyfrowane dane i manipulować nimi bez wykrycia.

**Brak solenia:** solenie (salting), czyli proces dodawania losowych danych do danych wejściowych przed obliczeniem wartości skrótu, ma zasadnicze znaczenie dla zwiększenia bezpieczeństwa haseł. Niebezpieczne funkcje skrótu mogą nie obsługiwać solenia lub wykorzystywać słabe metody solenia, przez co wartości skrótów haseł stają się podatne na ataki wykorzystujące wstępnie obliczone tablice lub ataki siłowe.

# Jak zapobiegać zagrożeniom wynikającym z niewystarczających zabezpieczeń kryptograficznych?

Aby zapobiegać podatnościom wynikającym z niewystarczających zabezpieczeń kryptograficznych w aplikacji mobilnej, należy rozważyć następujące dobre praktyki:

**Stosuj silne algorytmy szyfrowania:** wdrażaj powszechnie akceptowane i bezpieczne algorytmy szyfrowania, takie jak AES (Advanced Encryption Standard), RSA (Rivest-Shamir-Adleman) lub kryptografia krzywych eliptycznych (Elliptic Curve Cryptography, ECC). Śledź aktualne standardy kryptograficzne i unikaj przestarzałych lub słabych algorytmów.

**Zapewnij wystarczającą długość klucza:** wybieraj klucze szyfrujące o odpowiedniej długości, aby zapewnić wysoką siłę kryptograficzną. Przestrzegaj zaleceń branżowych dotyczących długości kluczy, uwzględniając konkretny wykorzystywany algorytm szyfrowania.

**Przestrzegaj praktyk bezpiecznego zarządzania kluczami:** stosuj techniki bezpiecznego zarządzania kluczami, takie jak wykorzystywanie skarbców kluczy (key vaults) lub sprzętowych modułów bezpieczeństwa (Hardware Security Modules, HSM) do bezpiecznego przechowywania kluczy szyfrujących. Chroń klucze przed nieautoryzowanym dostępem, między innymi poprzez ograniczanie dostępu do upoważnionego personelu, szyfrowanie kluczy w spoczynku oraz stosowanie bezpiecznych mechanizmów dystrybucji kluczy.

**Prawidłowo implementuj szyfrowanie:** starannie implementuj procesy szyfrowania i odszyfrowywania w aplikacji mobilnej, korzystając z uznanych bibliotek i frameworków kryptograficznych. Unikaj własnych implementacji szyfrowania, ponieważ są one bardziej podatne na błędy i powstawanie podatności.

**Bezpiecznie przechowuj klucze szyfrujące:** zapewnij bezpieczne przechowywanie kluczy szyfrujących na urządzeniu mobilnym. Unikaj przechowywania kluczy w postaci tekstu jawnego lub w łatwo dostępnych miejscach. Rozważ korzystanie z mechanizmów bezpiecznego przechowywania udostępnianych przez system operacyjny lub wykorzystywanie sprzętowych mechanizmów bezpiecznego przechowywania.

**Stosuj bezpieczną warstwę transportową:** wykorzystuj bezpieczne protokoły warstwy transportowej, takie jak HTTPS (HTTP Secure), do przesyłania zaszyfrowanych danych za pośrednictwem sieci. Wdrażaj prawidłową walidację certyfikatów i zapewniaj bezpieczne kanały komunikacji między aplikacją mobilną a systemami backendowymi.

**Przeprowadzaj walidację i uwierzytelnianie:** wdrażaj skuteczne mechanizmy walidacji i uwierzytelniania w celu weryfikacji integralności i autentyczności stron uczestniczących w procesie szyfrowania. Przeprowadzaj prawidłową walidację certyfikatów, podpisów cyfrowych lub innych mechanizmów wykorzystywanych do uwierzytelniania.

**Regularnie aktualizuj środki bezpieczeństwa:** śledź aktualizacje bezpieczeństwa, poprawki bezpieczeństwa oraz zalecenia dostawców bibliotek kryptograficznych, frameworków i platform. Utrzymuj aplikację mobilną i jej komponenty kryptograficzne w aktualnym stanie, aby usuwać wszelkie zidentyfikowane podatności lub słabe punkty.

**Przeprowadzaj testy bezpieczeństwa:** przeprowadzaj szczegółowe testy bezpieczeństwa, obejmujące oceny podatności kryptograficznych, testy penetracyjne oraz przeglądy kodu. Identyfikuj i usuwaj wszelkie słabe punkty lub podatności wykryte podczas procesu testowania.

**Przestrzegaj standardów branżowych i dobrych praktyk:** śledź aktualne standardy branżowe i dobre praktyki związane z kryptografią. Organizacje takie jak NIST (National Institute of Standards and Technology) oraz IETF (Internet Engineering Task Force) publikują wytyczne i zalecenia dotyczące bezpiecznych praktyk kryptograficznych.

**Stosuj silne funkcje skrótu:** wybieraj powszechnie uznawane i kryptograficznie bezpieczne funkcje skrótu, takie jak SHA-256 lub bcrypt. Algorytmy te zostały zaprojektowane w taki sposób, aby zapewniać odporność na ataki i wysoki poziom bezpieczeństwa.

**Stosuj solenie:** podczas haszowania haseł zawsze używaj kryptograficznie silnej losowej soli. Solenie zapewnia dodatkową warstwę bezpieczeństwa, utrudniając atakującym wykorzystywanie wstępnie obliczonych tablic lub tablic tęczowych do łamania haseł.

**Stosuj funkcje wyprowadzania kluczy (KDF):** do haszowania haseł wykorzystuj funkcje wyprowadzania kluczy (Key Derivation Functions, KDF), takie jak PBKDF2, bcrypt lub scrypt. Funkcje te zostały zaprojektowane specjalnie do bezpiecznego wyprowadzania kluczy kryptograficznych z haseł i zapewniają dodatkowe mechanizmy bezpieczeństwa, takie jak odpowiednia liczba iteracji, które spowalniają ataki siłowe.

# Przykładowe scenariusze ataków

**Scenariusz nr 1:** Ataki Man-in-the-Middle (MITM) – atakujący przechwytuje komunikację między aplikacją mobilną a serwerem. Słabe zabezpieczenia kryptograficzne mogą umożliwić atakującym odszyfrowanie przechwyconych danych, ich modyfikację oraz ponowne zaszyfrowanie przed przekazaniem ich zamierzonemu odbiorcy. Może to prowadzić do nieautoryzowanego dostępu, manipulacji danymi lub wstrzykiwania złośliwych treści.

**Scenariusz nr 2:** Ataki siłowe – atakujący systematycznie sprawdzają różne kombinacje kluczy, aż znajdą właściwy klucz umożliwiający odszyfrowanie danych. Słabe zabezpieczenia kryptograficzne mogą skracać czas wymagany do przeprowadzenia takich ataków, potencjalnie prowadząc do ujawnienia informacji wrażliwych.

**Scenariusz nr 3:** Ataki polegające na obniżaniu poziomu bezpieczeństwa kryptograficznego – aplikacje mobilne mogą obsługiwać wiele protokołów lub algorytmów szyfrowania w celu nawiązywania bezpiecznych połączeń. Jeżeli słabe zabezpieczenia kryptograficzne są dopuszczane jako opcja awaryjna, atakujący mogą wykorzystać ten słaby punkt i zmusić aplikację do stosowania słabego szyfrowania. W rezultacie mogą łatwiej odszyfrować przechwycone dane i przeprowadzać kolejne ataki.

**Scenariusz nr 4:** Podatności związane z zarządzaniem kluczami – nieodpowiednie praktyki zarządzania kluczami mogą osłabiać bezpieczeństwo systemów kryptograficznych wykorzystywanych w aplikacjach mobilnych. Przykładowo, jeżeli klucze szyfrujące są przechowywane w niezabezpieczony sposób lub są łatwe do odgadnięcia, atakujący mogą uzyskać nieautoryzowany dostęp do kluczy i odszyfrować zaszyfrowane dane. Może to prowadzić do naruszeń bezpieczeństwa danych i naruszeń prywatności.

**Scenariusz nr 5:** Błędy implementacyjne rozwiązań kryptograficznych – słabe zabezpieczenia kryptograficzne mogą również wynikać z błędów implementacyjnych w samej aplikacji mobilnej. Błędy te mogą obejmować nieprawidłowe wykorzystywanie bibliotek kryptograficznych, niezabezpieczone generowanie kluczy, nieprawidłowe generowanie liczb losowych lub niezabezpieczoną obsługę funkcji związanych z szyfrowaniem. Atakujący mogą wykorzystywać te błędy do obchodzenia lub osłabiania zabezpieczeń zapewnianych przez szyfrowanie.

# Źródła

- OWASP
    - [OWASP](https://www.owasp.org/index.php/OWASP_Top_Ten)
- Zewnętrzne
    - [Źródła zewnętrzne](http://cwe.mitre.org/)
