---
title: Mechanizmy bezpieczeństwa
layout:  null
tab: false
order: 2
tags: controls-tag
---

## Dziesięć najważniejszych mechanizmów bezpieczeństwa aplikacji mobilnych

# Współpraca OWASP i ENISA

OWASP oraz Europejska Agencja ds. Bezpieczeństwa Sieci i Informacji (European Network and Information Security Agency, ENISA) współpracowały w celu opracowania wspólnego zestawu mechanizmów bezpieczeństwa. ENISA opublikowała wyniki tej współpracy w dokumencie „Smartphone Secure Development Guideline”, udostępnionym w 2011 r. pod adresem: [https://www.enisa.europa.eu/publications/smartphone-secure-development-guidelines/at_download/fullReport](https://www.enisa.europa.eu/publications/smartphone-secure-development-guidelines/at_download/fullReport). W 2017 r. ENISA opublikowała aktualizację pod adresem [https://www.enisa.europa.eu/publications/smartphone-secure-development-guidelines-2016](https://www.enisa.europa.eu/publications/smartphone-secure-development-guidelines-2016).

# Współautorzy
Niniejszy dokument został opracowany wspólnie z ENISA oraz następującymi osobami:

- Vinay Bansal, Cisco Systems
- Nader Henein, Research in Motion
- Giles Hogben, ENISA
- Karsten Nohl, Srlabs
- Jack Mannino, nVisium Security
- Christian Papathanasiou, Royal Bank of Scotland
- Stefan Rueping, Infineon
- Beau Woods, Stratigos Security

# Dziesięć najważniejszych mechanizmów bezpieczeństwa aplikacji mobilnych i zasad projektowania
**1. Identyfikuj i chroń dane wrażliwe na urządzeniu mobilnym**

**Ryzyka**: niezabezpieczone przechowywanie danych wrażliwych, ataki na telefony wycofane z eksploatacji, niezamierzone ujawnienie danych. Urządzenia mobilne, ze względu na swoją mobilność, są bardziej narażone na zgubienie lub kradzież. Należy wdrożyć odpowiednie mechanizmy ochrony, aby zminimalizować utratę danych wrażliwych przechowywanych na urządzeniu.

- 1.1 W fazie projektowania klasyfikuj przechowywane dane według ich wrażliwości i stosuj odpowiednie mechanizmy bezpieczeństwa (np. w odniesieniu do haseł, danych osobowych, danych lokalizacyjnych, logów błędów itp.). Przetwarzaj, przechowuj i wykorzystuj dane zgodnie z ich klasyfikacją. Weryfikuj bezpieczeństwo wywołań API dotyczących danych wrażliwych.
- 1.2 Przechowuj dane wrażliwe na serwerze zamiast na urządzeniu końcowym klienta. Zalecenie to opiera się na założeniu, że bezpieczna łączność sieciowa jest dostępna w wystarczającym zakresie, a mechanizmy ochrony dostępne na potrzeby przechowywania danych po stronie serwera zapewniają wyższy poziom bezpieczeństwa. Względny poziom bezpieczeństwa po stronie klienta i serwera należy również oceniać indywidualnie dla każdego przypadku (w celu wsparcia procesu podejmowania decyzji zob. ocenę ryzyka związanego z przetwarzaniem w chmurze opracowaną przez ENISA (3) lub OWASP Cloud Top 10 (4)).
- 1.3 Podczas przechowywania danych na urządzeniu korzystaj z API szyfrowania plików udostępnianego przez system operacyjny (OS) lub inne zaufane źródło. Niektóre platformy udostępniają API szyfrowania plików wykorzystujące tajny klucz, który jest chroniony kodem odblokowania urządzenia i może zostać usunięty za pomocą mechanizmu zdalnego awaryjnego wyłączania. Jeżeli taki mechanizm jest dostępny, należy go stosować, ponieważ zwiększa bezpieczeństwo szyfrowania bez dodatkowego obciążania użytkownika końcowego. Zwiększa również bezpieczeństwo przechowywanych danych w przypadku zgubienia lub kradzieży urządzenia. Należy jednak pamiętać, że nawet w przypadku ochrony za pomocą klucza odblokowania urządzenia bezpieczeństwo danych przechowywanych na urządzeniu zależy od bezpieczeństwa kodu odblokowania urządzenia, jeżeli zdalne usunięcie klucza jest z jakiegokolwiek powodu niemożliwe.
- 1.4 Nie przechowuj danych wrażliwych (w tym kluczy) ani nie zapisuj ich w pamięci podręcznej, chyba że są zaszyfrowane i, o ile to możliwe, przechowywane w obszarze odpornym na nieuprawnione modyfikacje (zob. mechanizm bezpieczeństwa 2).
- 1.5 Rozważ ograniczenie dostępu do danych wrażliwych na podstawie informacji kontekstowych, takich jak lokalizacja (np. brak możliwości korzystania z aplikacji portfela, jeżeli dane GPS wskazują, że telefon znajduje się poza Europą, brak możliwości korzystania z kluczyka samochodowego, jeżeli znajduje się on w odległości większej niż 100 m od samochodu itp.).
- 1.6 Nie przechowuj na urządzeniu historycznych danych GPS, danych dotyczących śledzenia ani innych informacji wrażliwych przez okres dłuższy niż wymagany przez aplikację (zob. mechanizmy bezpieczeństwa 1.7 i 1.8).
- 1.7 Przyjmij założenie, że współdzielona pamięć masowa jest niezaufana – informacje mogą łatwo wyciekać w nieoczekiwany sposób za pośrednictwem dowolnej współdzielonej pamięci masowej. W szczególności:
  - Pamiętaj, że pamięć podręczna i miejsca tymczasowego przechowywania danych mogą stanowić kanał wycieku danych, jeżeli są współdzielone z innymi aplikacjami.
  - Pamiętaj, że publicznie dostępne współdzielone miejsca przechowywania danych, takie jak książka adresowa, galeria multimediów i pliki dźwiękowe, mogą stanowić kanał wycieku danych. Przykładowo przechowywanie obrazów zawierających metadane lokalizacyjne w galerii multimediów umożliwia niezamierzone udostępnianie tych informacji.
  - Nie przechowuj danych tymczasowych ani danych z pamięci podręcznej w katalogu dostępnym do odczytu dla wszystkich użytkowników.
- 1.8 W przypadku wrażliwych danych osobowych należy zaplanować ich usuwanie zgodnie z maksymalnym okresem przechowywania danych (aby zapobiec np. pozostawaniu danych w pamięci podręcznej przez nieograniczony czas).
- 1.9 Obecnie nie istnieje standardowa procedura bezpiecznego usuwania danych z pamięci flash (z wyjątkiem wymazania całego nośnika lub karty pamięci). Z tego względu szyfrowanie danych i bezpieczne zarządzanie kluczami mają szczególne znaczenie.
- 1.10 Podczas tworzenia aplikacji uwzględniaj bezpieczeństwo całego cyklu życia danych (gromadzenie danych za pośrednictwem sieci, tymczasowe przechowywanie danych, zapisywanie w pamięci podręcznej, tworzenie kopii zapasowych, usuwanie danych itp.).
- 1.11 Stosuj zasadę minimalnego ujawniania danych – gromadź i ujawniaj wyłącznie dane wymagane do biznesowego wykorzystania aplikacji. W fazie projektowania określ, jakie dane są potrzebne, jaki jest poziom ich wrażliwości oraz czy gromadzenie, przechowywanie i wykorzystywanie każdego rodzaju danych jest uzasadnione.
- 1.12 W miarę możliwości stosuj nietrwałe identyfikatory, które nie są współdzielone z innymi aplikacjami – np. nie wykorzystuj numeru identyfikacyjnego urządzenia jako identyfikatora, chyba że istnieje ku temu uzasadniony powód (wykorzystuj losowo generowaną liczbę – zob. punkt 4.3). Stosuj wobec sesji aplikacji te same zasady minimalizacji danych, które stosuje się wobec sesji HTTP, plików cookie itp.
- 1.13 Aplikacje działające na urządzeniach zarządzanych powinny wykorzystywać API zdalnego wymazywania danych (remote wipe) oraz mechanizmu awaryjnego wyłączania (kill switch) w celu usuwania informacji wrażliwych z urządzenia w przypadku jego kradzieży lub zgubienia. (Kill switch to termin określający mechanizm działający na poziomie systemu operacyjnego lub opracowany specjalnie w celu zdalnego usuwania aplikacji lub danych).
- 1.14 Twórcy aplikacji mogą rozważyć włączenie do swoich produktów właściwego dla danej aplikacji „mechanizmu awaryjnego usuwania danych” (data kill switch), umożliwiającego usuwanie danych wrażliwych poszczególnych aplikacji w razie potrzeby (w celu ochrony przed nadużyciem takiej funkcji wymagane jest silne uwierzytelnianie).

**2. Bezpiecznie postępuj z danymi uwierzytelniającymi w postaci haseł na urządzeniu**

**Ryzyka**: oprogramowanie szpiegujące, inwigilacja, złośliwe oprogramowanie ukierunkowane na oszustwa finansowe. Skradzione dane uwierzytelniające użytkownika nie tylko umożliwiają nieautoryzowany dostęp do usługi backendowej aplikacji mobilnej, lecz również mogą prowadzić do kompromitacji wielu innych usług i kont wykorzystywanych przez użytkownika. Ryzyko to zwiększa powszechne ponowne wykorzystywanie tych samych haseł w różnych usługach.

- 2.1 Zamiast haseł rozważ stosowanie długoterminowych tokenów autoryzacyjnych, które mogą być bezpiecznie przechowywane na urządzeniu (zgodnie z modelem OAuth). Szyfruj tokeny podczas transmisji (z wykorzystaniem SSL/TLS). Tokeny mogą być wydawane przez usługę backendową po wstępnej weryfikacji danych uwierzytelniających użytkownika. Tokeny powinny mieć ograniczony okres ważności, być przypisane do określonej usługi oraz posiadać możliwość odwołania (o ile to możliwe, po stronie serwera), co pozwala zminimalizować szkody w przypadku ich utraty. Korzystaj z najnowszych wersji standardów autoryzacji (takich jak OAuth 2.0). Zapewnij możliwie częste wygasanie tych tokenów, w granicach praktycznych możliwości.

- 2.2 Jeżeli hasła muszą być przechowywane na urządzeniu, wykorzystuj mechanizmy szyfrowania i magazyny kluczy udostępniane przez mobilny system operacyjny w celu bezpiecznego przechowywania haseł, odpowiedników haseł i tokenów autoryzacyjnych. Nigdy nie przechowuj haseł w postaci tekstu jawnego. Nie przechowuj haseł ani długoterminowych identyfikatorów sesji bez odpowiedniego haszowania lub szyfrowania.
- 2.3 Niektóre urządzenia i akcesoria umożliwiają twórcom aplikacji korzystanie z bezpiecznego elementu (Secure Element, SE), np. (5) (6), niekiedy za pośrednictwem modułu karty SD. Liczba urządzeń oferujących tę funkcjonalność prawdopodobnie wzrośnie. Twórcy aplikacji powinni wykorzystywać takie możliwości do przechowywania kluczy, danych uwierzytelniających i innych danych wrażliwych. Zastosowanie takich bezpiecznych elementów zapewnia wyższy poziom zapewnienia bezpieczeństwa w przypadku wykorzystania standardowej szyfrowanej karty SD posiadającej certyfikat zgodności z FIPS 140-2 Level 3. Chociaż wykorzystanie kart SD jako drugiego składnika uwierzytelniania jest możliwe, nie jest ono zalecane, ponieważ po umieszczeniu i zabezpieczeniu karty w urządzeniu staje się ona jego niemal nierozłączną częścią.
- 2.4 Zapewnij użytkownikowi urządzenia mobilnego możliwość zmiany haseł na urządzeniu.
- 2.5 Hasła i dane uwierzytelniające powinny być uwzględniane w regularnych kopiach zapasowych wyłącznie w postaci zaszyfrowanej lub w postaci wartości skrótów.
- 2.6 Smartfony oferują możliwość stosowania haseł wizualnych, które umożliwiają użytkownikom zapamiętywanie haseł o wyższej entropii. Należy je jednak stosować wyłącznie wtedy, gdy możliwe jest zapewnienie wystarczającej entropii. (7)
- 2.7 Hasła wizualne oparte na gestach przesuwania są podatne na ataki typu smudge (wykorzystujące tłuste ślady pozostawione na ekranie dotykowym w celu odgadnięcia hasła). W celu przeciwdziałania atakom typu smudge należy wdrażać środki takie jak umożliwienie stosowania powtarzających się wzorców. (8)
- 2.8 Sprawdzaj entropię wszystkich haseł, w tym haseł wizualnych (zob. punkt 4.1 poniżej).
- 2.9 Upewnij się, że hasła i klucze nie są widoczne w pamięci podręcznej ani w logach.
- 2.10 Nie przechowuj żadnych haseł ani sekretów w pliku binarnym aplikacji. Nie wykorzystuj ogólnego sekretu współdzielonego do integracji z backendem (np. hasła osadzonego w kodzie). Pliki binarne aplikacji mobilnych można z łatwością pobrać i poddać inżynierii wstecznej.

**3. Zapewnij ochronę danych wrażliwych podczas transmisji**

**Ryzyka**: ataki polegające na podszywaniu się pod elementy sieci, inwigilacja. Większość smartfonów może korzystać z wielu mechanizmów komunikacji sieciowej, w tym Wi-Fi, sieci operatora (3G, GSM, CDMA i innych), Bluetooth itp. Dane wrażliwe przesyłane za pośrednictwem niezabezpieczonych kanałów komunikacji mogą zostać przechwycone. (9) (10)

- 3.1 Przyjmij założenie, że warstwa sieciowa operatora nie jest bezpieczna. Współczesne ataki na warstwę sieciową umożliwiają odszyfrowanie danych chronionych mechanizmami szyfrowania sieci operatora, a ponadto nie ma gwarancji, że sieć Wi-Fi będzie odpowiednio zabezpieczona za pomocą szyfrowania.
- 3.2 Aplikacje powinny wymuszać korzystanie z bezpiecznego kanału komunikacyjnego od końca do końca (end-to-end), takiego jak SSL/TLS, podczas przesyłania informacji wrażliwych za pośrednictwem połączeń przewodowych lub bezprzewodowych (np. z wykorzystaniem Strict Transport Security – STS (11)). Obejmuje to przesyłanie danych uwierzytelniających użytkowników lub innych odpowiedników danych uwierzytelniających. Zapewnia to ochronę poufności i integralności danych.
- 3.3 Stosuj silne i powszechnie znane algorytmy szyfrowania (np. AES) oraz odpowiednie długości kluczy (sprawdź aktualne zalecenia dotyczące wykorzystywanego algorytmu, np. (12), strona 53).
- 3.4 Stosuj certyfikaty podpisane przez zaufane urzędy certyfikacji (CA). Zachowaj szczególną ostrożność podczas dopuszczania certyfikatów samopodpisanych. Nie wyłączaj ani nie ignoruj weryfikacji łańcucha certyfikatów SSL.
- 3.5 W przypadku danych wrażliwych, w celu ograniczenia ryzyka ataków Man-in-the-Middle (MITM), takich jak proxy SSL lub SSL Strip, bezpieczne połączenie powinno być nawiązywane wyłącznie po zweryfikowaniu tożsamości zdalnego endpointu (serwera). Można to osiągnąć poprzez zapewnienie, że połączenia SSL są nawiązywane wyłącznie z endpointami posiadającymi zaufane certyfikaty w magazynie kluczy.
- 3.6 Interfejs użytkownika powinien w możliwie największym stopniu ułatwiać użytkownikowi ustalenie, czy certyfikat jest ważny.
- 3.7 Wiadomości SMS, MMS ani powiadomienia nie powinny być wykorzystywane do przesyłania danych wrażliwych do mobilnych endpointów ani z nich.

**Źródło**: podatność dotycząca danych uwierzytelniających kont Google ClientLogin w niezabezpieczonych sieciach Wi-Fi – [1](https://www.uni-ulm.de/in/mi/mitarbeiter/koenings/catching-authtokens.html)

**4. Prawidłowo implementuj uwierzytelnianie użytkowników, autoryzację i zarządzanie sesjami**

**Ryzyka**: nieuprawnione osoby mogą uzyskać dostęp do danych wrażliwych lub systemów poprzez obchodzenie mechanizmów uwierzytelniania (logowania) lub ponowne wykorzystywanie ważnych tokenów bądź plików cookie. (13)

- 4.1 Wymagaj uwierzytelniania użytkowników w aplikacji o odpowiedniej sile. Przydatne może być przekazywanie użytkownikowi informacji zwrotnych dotyczących siły hasła podczas jego pierwszego wprowadzania. Wymagana siła stosowanego mechanizmu uwierzytelniania zależy od wrażliwości danych przetwarzanych przez aplikację oraz jej dostępu do wartościowych zasobów (np. zasobów, których wykorzystanie wiąże się z kosztami).
- 4.2 Ważne jest zapewnienie prawidłowego zarządzania sesjami po początkowym uwierzytelnieniu, z wykorzystaniem odpowiednich bezpiecznych protokołów. Przykładowo wymagaj przesyłania danych uwierzytelniających lub tokenów wraz z każdym kolejnym żądaniem (szczególnie w przypadku żądań umożliwiających dostęp z podwyższonymi uprawnieniami lub dokonywanie modyfikacji).
- 4.3 Stosuj nieprzewidywalne identyfikatory sesji o wysokiej entropii. Należy pamiętać, że generatory liczb losowych zazwyczaj generują losowe, lecz przewidywalne wyniki dla określonej wartości inicjującej (seed), tj. dla tej samej wartości inicjującej generowana jest taka sama sekwencja liczb losowych. Dlatego ważne jest zapewnienie nieprzewidywalnej wartości inicjującej generatora liczb losowych. Standardowa metoda wykorzystująca datę i czas nie jest bezpieczna. Można ją udoskonalić, przykładowo wykorzystując kombinację daty i czasu, odczytów czujnika temperatury telefonu oraz aktualnych wartości pola magnetycznego w osiach X, Y i Z. Podczas wykorzystywania i łączenia tych wartości należy wybierać dobrze przetestowane algorytmy maksymalizujące entropię (np. wielokrotne zastosowanie SHA-1 może służyć do łączenia zmiennych losowych przy zachowaniu maksymalnej entropii – przy założeniu stałej maksymalnej długości wartości inicjującej).
- 4.4 Wykorzystuj informacje kontekstowe w celu zwiększenia bezpieczeństwa uwierzytelniania – np. lokalizację określoną na podstawie adresu IP itp.
- 4.5 W miarę możliwości rozważ stosowanie dodatkowych składników uwierzytelniania w aplikacjach zapewniających dostęp do danych wrażliwych lub interfejsów – np. głosu, odcisku palca (jeżeli jest dostępny), znajomości określonych osób, cech behawioralnych itp.
- 4.6 Stosuj uwierzytelnianie powiązane z tożsamością użytkownika końcowego, a nie z tożsamością urządzenia.

**5. Zapewnij bezpieczeństwo API backendu (usług) oraz platformy (serwera)**

**Ryzyka**: ataki na systemy backendowe i utrata danych za pośrednictwem pamięci masowej w chmurze. Większość aplikacji mobilnych komunikuje się z API backendu, wykorzystując REST, usługi sieciowe (Web Services) lub zastrzeżone protokoły. Niezabezpieczona implementacja API lub usług backendowych, a także brak utrzymywania platformy backendowej w odpowiednio utwardzonej konfiguracji i brak stosowania poprawek bezpieczeństwa umożliwiają atakującym naruszenie bezpieczeństwa danych pochodzących z urządzenia mobilnego podczas ich przesyłania do backendu lub przeprowadzanie ataków na backend za pośrednictwem aplikacji mobilnej. (14)

- 5.1 Przeprowadź szczegółową kontrolę kodu pod kątem niezamierzonego przesyłania danych wrażliwych, uwzględniając wszystkie dane przesyłane między urządzeniem mobilnym a backendami serwerów WWW oraz innymi interfejsami zewnętrznymi (np. sprawdź, czy dane lokalizacyjne lub inne informacje są zawarte w metadanych plików).
- 5.2 Wszystkie usługi backendowe (Web Services/REST) wykorzystywane przez aplikacje mobilne powinny być okresowo testowane pod kątem podatności, np. z wykorzystaniem narzędzi do statycznej analizy kodu oraz narzędzi do fuzzingu, służących do testowania i wykrywania błędów bezpieczeństwa.
- 5.3 Upewnij się, że platforma backendowa (serwer) działa w utwardzonej konfiguracji oraz że najnowsze poprawki bezpieczeństwa zostały zastosowane w systemie operacyjnym, serwerze WWW i pozostałych komponentach aplikacji.
- 5.4 Zapewnij przechowywanie odpowiednich logów po stronie backendu w celu wykrywania incydentów, reagowania na nie oraz prowadzenia analiz z zakresu informatyki śledczej (w granicach określonych przez przepisy dotyczące ochrony danych).
- 5.5 Stosuj ograniczanie częstotliwości żądań (rate limiting) oraz ograniczanie tempa wykonywania operacji (throttling) indywidualnie dla użytkowników lub adresów IP (jeżeli możliwa jest identyfikacja użytkownika), aby ograniczyć ryzyko ataku DDoS.
- 5.6 Przeprowadzaj testy pod kątem podatności na ataki DoS, w przypadku których serwer może zostać przeciążony określonymi wywołaniami aplikacji wymagającymi dużych zasobów.
- 5.7 Usługi sieciowe (Web Services), REST oraz API mogą zawierać podatności podobne do występujących w aplikacjach internetowych:
  - Przeprowadzaj testowanie przypadków nadużyć, oprócz testowania przypadków użycia.
  - Przeprowadzaj testy usług sieciowych backendu, REST lub API w celu identyfikowania podatności.

**6. Zabezpieczaj integrację danych z usługami i aplikacjami podmiotów trzecich**

**Ryzyka**: wyciek danych. Użytkownicy mogą instalować aplikacje, które mogą być złośliwe i przesyłać dane osobowe (lub inne przechowywane dane wrażliwe) w złośliwych celach.

- 6.1 Weryfikuj bezpieczeństwo i autentyczność wszelkiego kodu oraz bibliotek podmiotów trzecich wykorzystywanych w aplikacji mobilnej (np. upewnij się, że pochodzą z wiarygodnego źródła, zapewniono wsparcie w zakresie ich utrzymania i nie występują konie trojańskie po stronie backendu).
- 6.2 Monitoruj dostępność poprawek bezpieczeństwa dla wszystkich frameworków i API podmiotów trzecich wykorzystywanych w aplikacji mobilnej. Odpowiednia aktualizacja bezpieczeństwa musi zostać przeprowadzona w aplikacjach mobilnych wykorzystujących te API lub frameworki podmiotów trzecich.
- 6.3 Zwracaj szczególną uwagę na walidację wszystkich danych otrzymywanych od niezaufanych aplikacji podmiotów trzecich oraz przesyłanych do nich (np. oprogramowania sieci reklamowych) przed ich przetworzeniem w aplikacji.

**7. Zwracaj szczególną uwagę na pozyskiwanie i przechowywanie zgód na gromadzenie i wykorzystywanie danych użytkownika**

**Ryzyka**: niezamierzone ujawnienie informacji osobowych lub prywatnych, niezgodne z prawem przetwarzanie danych. W Unii Europejskiej uzyskanie zgody użytkownika na gromadzenie danych osobowych umożliwiających identyfikację (PII) jest obowiązkowe. (15) (16)

- 7.1 Opracuj politykę prywatności obejmującą wykorzystywanie danych osobowych i udostępnij ją użytkownikowi, szczególnie podczas podejmowania decyzji dotyczących wyrażenia zgody.
- 7.2 Zgody mogą być pozyskiwane na trzy główne sposoby:
  - Podczas instalacji.
  - W czasie wykonywania aplikacji, podczas przesyłania danych.
  - Za pośrednictwem mechanizmów rezygnacji (opt-out), w których stosowane jest ustawienie domyślne, a użytkownik musi je wyłączyć.
- 7.3 Sprawdź, czy aplikacja gromadzi dane osobowe umożliwiające identyfikację (PII). Nie zawsze musi to być oczywiste – przykładowo, czy wykorzystujesz trwałe unikatowe identyfikatory powiązane z centralnymi magazynami danych zawierającymi informacje osobowe?
- 7.4 Przeprowadzaj audyty mechanizmów komunikacji w celu wykrywania niezamierzonych wycieków danych (np. za pośrednictwem metadanych obrazów).
- 7.5 Prowadź rejestr udzielonych zgód na przesyłanie danych osobowych umożliwiających identyfikację (PII). Rejestr ten powinien być dostępny dla użytkownika (rozważ również korzyści wynikające z przechowywania rejestrów po stronie serwera, powiązanych z wszelkimi przechowywanymi danymi użytkownika). Należy minimalizować ilość danych osobowych przechowywanych w samych rejestrach (np. poprzez obliczanie wartości skrótu).
- 7.6 Sprawdź, czy mechanizm pozyskiwania zgód pokrywa się z innymi mechanizmami pozyskiwania zgód w obrębie tego samego stosu technologicznego lub pozostaje z nimi w sprzeczności (np. w zakresie określonych praktyk postępowania z danymi w natywnej części aplikacji i HTML wykorzystującym WebKit), oraz usuń wszelkie sprzeczności.

**8. Wdrażaj mechanizmy bezpieczeństwa zapobiegające nieautoryzowanemu dostępowi do zasobów płatnych (portfel, SMS, połączenia telefoniczne itp.)**

**Ryzyka**: aplikacje na smartfony zapewniają programowy (automatyczny) dostęp do połączeń telefonicznych o podwyższonej opłacie, wiadomości SMS, transmisji danych w roamingu, płatności NFC itp. W przypadku aplikacji posiadających dostęp z podwyższonymi uprawnieniami do takich API należy zachować szczególną ostrożność, aby zapobiegać nadużyciom, uwzględniając wpływ finansowy podatności umożliwiających atakującym uzyskanie dostępu do zasobów finansowych użytkownika.

- 8.1 Prowadź logi dostępu do zasobów płatnych w formacie zapewniającym niezaprzeczalność (np. podpisane potwierdzenie przesyłane do zaufanego backendu serwera – za zgodą użytkownika) i udostępniaj je użytkownikowi końcowemu w celu monitorowania. Logi powinny być chronione przed nieautoryzowanym dostępem.
- 8.2 Sprawdzaj występowanie nietypowych wzorców użytkowania zasobów płatnych i wymuszaj ponowne uwierzytelnienie. Przykładowo w przypadku znaczącej zmiany lokalizacji, zmiany języka użytkownika itp.
- 8.3 Rozważ domyślne stosowanie modelu opartego na liście dozwolonych elementów podczas określania adresatów operacji wykorzystujących zasoby płatne – np. zezwalaj na wykonywanie połączeń telefonicznych wyłącznie do osób znajdujących się w książce adresowej, chyba że udzielono odrębnej autoryzacji.
- 8.4 Uwierzytelniaj wszystkie wywołania API dotyczące zasobów płatnych (np. z wykorzystaniem certyfikatu twórcy aplikacji).
- 8.5 Upewnij się, że funkcje zwrotne API (callbacks) portfela nie przekazują w postaci tekstu jawnego informacji dotyczących konta, cen, rozliczeń ani poszczególnych pozycji.
- 8.6 Ostrzegaj użytkownika o wszelkich konsekwencjach kosztowych wynikających z działania aplikacji i uzyskuj jego zgodę.
- 8.7 Wdrażaj dobre praktyki, takie jak Fast Dormancy (mechanizm szybkiego przechodzenia w stan nieaktywności, określony w specyfikacji 3GPP), wykorzystywanie pamięci podręcznej itp., aby zminimalizować obciążenie stacji bazowych ruchem sygnalizacyjnym.

**9. Zapewnij bezpieczną dystrybucję, przygotowywanie i udostępnianie aplikacji mobilnych**

**Ryzyka**: stosowanie praktyk bezpiecznej dystrybucji ma istotne znaczenie dla ograniczania wszystkich ryzyk opisanych w OWASP Mobile Top 10 Risks oraz zestawieniu dziesięciu najważniejszych zagrożeń opracowanym przez ENISA.

- 9.1 Aplikacje MUSZĄ być projektowane, przygotowywane i udostępniane w sposób umożliwiający ich aktualizowanie w celu stosowania poprawek bezpieczeństwa, z uwzględnieniem wymagań dotyczących zatwierdzania aplikacji przez sklepy z aplikacjami oraz dodatkowych opóźnień, które mogą z tego wynikać.
- 9.2 Większość sklepów z aplikacjami monitoruje aplikacje pod kątem występowania niezabezpieczonego kodu i może w krótkim czasie zdalnie usuwać aplikacje w przypadku wystąpienia incydentu. Dystrybucja aplikacji za pośrednictwem oficjalnych sklepów z aplikacjami zapewnia zatem dodatkowy mechanizm ochronny w przypadku wystąpienia poważnych podatności w aplikacji.
- 9.3 Zapewnij użytkownikom kanały przekazywania informacji zwrotnych umożliwiające zgłaszanie problemów związanych z bezpieczeństwem aplikacji – np. adres e-mail security@.

**10. Dokładnie sprawdzaj interpretację kodu w czasie wykonywania pod kątem błędów**

**Ryzyka**: interpretacja kodu w czasie wykonywania może umożliwić niezaufanym podmiotom dostarczanie niezweryfikowanych danych wejściowych, które są interpretowane jako kod. Przykłady obejmują dodatkowe poziomy w grze, skrypty oraz interpretowane nagłówki wiadomości SMS. Stwarza to możliwość obchodzenia przez złośliwe oprogramowanie mechanizmów bezpieczeństwa zamkniętego ekosystemu (walled garden) zapewnianych przez sklepy z aplikacjami. Może to prowadzić do ataków polegających na wstrzykiwaniu, skutkujących wyciekiem danych, inwigilacją, działaniem oprogramowania szpiegującego oraz złośliwego oprogramowania inicjującego połączenia telefoniczne (diallerware).

Należy pamiętać, że obecność interpretera w kodzie nie zawsze jest oczywista. Zidentyfikuj wszelkie funkcje dostępne za pośrednictwem danych wejściowych użytkownika oraz przypadki wykorzystywania API podmiotów trzecich, które mogą interpretować dane wejściowe użytkownika – np. interpretery JavaScript.

- 10.1 Minimalizuj zakres interpretacji kodu w czasie wykonywania oraz możliwości udostępniane interpreterom działającym w czasie wykonywania: uruchamiaj interpretery z minimalnymi poziomami uprawnień.
- 10.2 Zdefiniuj kompleksową składnię znaków ucieczki, odpowiednio do potrzeb.
- 10.3 Przeprowadzaj testy interpreterów z wykorzystaniem fuzzingu.
- 10.4 Uruchamiaj interpretery w izolowanym środowisku (sandbox).

*Dodatek A – Istotne ogólne dobre praktyki programistyczne*

Niektóre ogólne dobre praktyki programistyczne mają szczególne znaczenie podczas tworzenia aplikacji mobilnych. Poniżej przedstawiono niektóre z najważniejszych zaleceń:

- Przeprowadzaj testowanie przypadków nadużyć, oprócz testowania przypadków użycia.
- Waliduj wszystkie dane wejściowe.
- Minimalizuj liczbę wierszy kodu oraz jego złożoność. Przydatną metryką jest złożoność cyklomatyczna (17).
- Korzystaj z bezpiecznych języków programowania (np. zapewniających ochronę przed przepełnieniem bufora).
- Utwórz punkt kontaktowy (adres) do obsługi zgłoszeń dotyczących bezpieczeństwa: security@example.com
- Korzystaj z narzędzi do statycznej analizy kodu, analizatorów kodu binarnego oraz narzędzi do fuzzingu w celu wykrywania błędów bezpieczeństwa.
- Korzystaj z bezpiecznych funkcji obsługi ciągów znaków, unikaj przepełnienia bufora oraz przepełnienia liczby całkowitej.
- Uruchamiaj aplikacje z minimalnymi uprawnieniami wymaganymi do ich działania w systemie operacyjnym. Zwracaj uwagę na uprawnienia przyznawane domyślnie przez API i wyłączaj je.
- Nie zezwalaj na wykonywanie kodu ani uruchamianie aplikacji z uprawnieniami root lub administratora systemu.
- Zawsze przeprowadzaj testy zarówno jako użytkownik standardowy, jak i użytkownik o podwyższonych uprawnieniach.
- Unikaj otwierania na urządzeniu klienta gniazd serwerowych (portów nasłuchujących) właściwych dla danej aplikacji.

Korzystaj z mechanizmów komunikacji udostępnianych przez system operacyjny.

- Usuń cały kod testowy przed wydaniem aplikacji.
- Zapewnij prawidłowe rejestrowanie zdarzeń, unikając jednak nadmiernego rejestrowania zdarzeń, szczególnie tych obejmujących informacje wrażliwe dotyczące użytkowników.


*Dodatek B – Wytyczne dla przedsiębiorstw*

- Jeżeli na urządzeniu konieczne jest przygotowanie i udostępnienie aplikacji przetwarzającej informacje wrażliwe biznesowo, aplikacje powinny wymuszać wyższy poziom bezpieczeństwa urządzenia (np. poprzez stosowanie kodu PIN, zdalnego zarządzania lub wymazywania danych oraz monitorowania aplikacji).
- Certyfikaty urządzeń mogą być wykorzystywane do zapewnienia silniejszego uwierzytelniania urządzeń.

*Źródła*

1. ENISA. Top Ten Smartphone Risks. [Online] [http://www.enisa.europa.eu/act/application-security/smartphone-security-1/top-ten-risks](http://www.enisa.europa.eu/act/application-security/smartphone-security-1/top-ten-risks).
2. OWASP. Top 10 mobile risks. [Online] [https://www.owasp.org/index.php/OWASP_Mobile_Security_Project#tab=Top_Ten_Mobile_Risks](https://www.owasp.org/index.php/OWASP_Mobile_Security_Project#tab=Top_Ten_Mobile_Risks).
3. Cloud Computing: Benefits, Risks and Recommendations for information security. [Online] 2009. [http://www.enisa.europa.eu/act/rm/files/deliverables/cloud-computing-risk-assessment](http://www.enisa.europa.eu/act/rm/files/deliverables/cloud-computing-risk-assessment).
4. OWASP Cloud Top 10. [Online] [https://www.owasp.org/images/4/47/Cloud-Top10-Security-Risks.pdf](https://www.owasp.org/images/4/47/Cloud-Top10-Security-Risks.pdf).
5. Blackberry developers documents. [Online] [http://www.blackberry.com/developers/docs/7.0.0api/net/rim/device/api/io/nfc/se/SecureElement.html](http://www.blackberry.com/developers/docs/7.0.0api/net/rim/device/api/io/nfc/se/SecureElement.html).
6. Google Seek For Android. [Online] [http://code.google.com/p/seek-for-android/](http://code.google.com/p/seek-for-android/).
7. Visualizing Keyboard Pattern Passwords. [Online] [cs.wheatoncollege.edu/~mgousie/comp401/amos.pdf](cs.wheatoncollege.edu/~mgousie/comp401/amos.pdf).
8. Smudge Attacks on Smartphone Touch Screens. Adam J. Aviv, Katherine Gibson, Evan Mossop, Matt Blaze, and Jonathan M. Smith. s.l. : Department of Computer and Information Science – University of Pennsylvania.
9. Google vulnerability of Client Login account credentials on unprotected. [Online] [http://www.uni-ulm.de/in/mi/mitarbeiter/koenings/catching-authtokens.html](http://www.uni-ulm.de/in/mi/mitarbeiter/koenings/catching-authtokens.html).
10. SSLSNIFF. [Online] http://blog.thoughtcrime.org/sslsniff-anniversary-edition.
11. Smartphones secure development guidelines for app developers [Online] [http://tools.ietf.org/html/draft-ietf-websec-strict-transport-sec-02](http://tools.ietf.org/html/draft-ietf-websec-strict-transport-sec-02).
12. NIST Computer Security. [Online] [http://csrc.nist.gov/publications/nistpubs/800-57/sp800-57_PART3_key-management_Dec2009.pdf](http://csrc.nist.gov/publications/nistpubs/800-57/sp800-57_PART3_key-management_Dec2009.pdf).
13. Google's ClientLogin implementation. [Online] [http://www.uni-ulm.de/in/mi/mitarbeiter/koenings/catching-authtokens.html](http://www.uni-ulm.de/in/mi/mitarbeiter/koenings/catching-authtokens.html).
14. [Online] [https://www.owasp.org/index.php/Web_Services](https://www.owasp.org/index.php/Web_Services).
15. EU Data Protection Directive 95/46/EC. [Online] [http://eur-lex.europa.eu/LexUriServ/LexUriServ.do?uri=CELEX:31995L0046:en:HTML](http://eur-lex.europa.eu/LexUriServ/LexUriServ.do?uri=CELEX:31995L0046:en:HTML).
16. [Online] [http://democrats.energycommerce.house.gov/sites/default/files/image_uploads/Testimony_05.04.11_Spafford.pdf](http://democrats.energycommerce.house.gov/sites/default/files/image_uploads/Testimony_05.04.11_Spafford.pdf).
17. [Online] [http://www.aivosto.com/project/help/pm-complexity.html](http://www.aivosto.com/project/help/pm-complexity.html).
18. [Online] [http://code.google.com/apis/accounts/docs/AuthForInstalledApps.html](http://code.google.com/apis/accounts/docs/AuthForInstalledApps.html).
19. Google Wallet Security. [Online] [http://www.google.com/wallet/how-it-works-security.htm](http://www.google.com/wallet/how-it-works-security.htm).
