---
layout: col-sidebar
title: "M5: Niezabezpieczona komunikacja"
---

# Źródła zagrożeń

**Zależne od aplikacji**

Większość współczesnych aplikacji mobilnych wymienia dane z co najmniej jednym zdalnym serwerem. Transmisja danych zazwyczaj odbywa się za pośrednictwem sieci operatora komórkowego i Internetu. Podmiot stanowiący zagrożenie, który podsłuchuje komunikację, może przechwytywać i modyfikować dane, jeżeli są one przesyłane w postaci tekstu jawnego lub z wykorzystaniem przestarzałego protokołu szyfrowania. Podmioty stanowiące zagrożenie mogą kierować się różnymi motywami, takimi jak kradzież informacji wrażliwych, szpiegostwo, kradzież tożsamości i inne. Można wyróżnić następujące źródła zagrożeń:

- Atakujący korzystający z tej samej sieci lokalnej (skompromitowana lub monitorowana sieć Wi-Fi);
- Złośliwi operatorzy sieci komórkowych lub złośliwe urządzenia sieciowe (routery, stacje bazowe telefonii komórkowej, serwery proxy itp.); lub
- Złośliwe oprogramowanie znajdujące się na urządzeniu mobilnym.

# Wektory ataku

**Możliwość wykorzystania: ŁATWA**

Chociaż współczesne aplikacje wykorzystują protokoły kryptograficzne, takie jak SSL/TLS, ich implementacje mogą niekiedy zawierać błędy, takie jak:

* Stosowanie przestarzałych protokołów lub nieprawidłowych ustawień konfiguracyjnych;
* Akceptowanie nieprawidłowych certyfikatów SSL (samopodpisanych, odwołanych, takich, których ważność wygasła, z niezgodną nazwą hosta itp.); lub
* Brak spójności (stosowanie SSL/TLS wyłącznie w wybranych przepływach pracy, takich jak uwierzytelnianie).

# Słaby punkt bezpieczeństwa

**Powszechność: CZĘSTA**

**Wykrywalność: ŚREDNIA**

Chociaż współczesne aplikacje mobilne dążą do zapewnienia ochrony ruchu sieciowego, ich implementacje często wykazują niespójności. Niespójności te mogą prowadzić do powstania podatności narażających dane i identyfikatory sesji na przechwycenie. Sam fakt stosowania przez aplikację protokołów zabezpieczających transmisję nie oznacza, że zostały one prawidłowo zaimplementowane. Aby zidentyfikować podstawowe błędy, można obserwować ruch sieciowy na telefonie. Wykrywanie mniej oczywistych błędów wymaga jednak dokładniejszej analizy projektu i konfiguracji aplikacji.

# Wpływ techniczny

**Wpływ: POWAŻNY**

Ten słaby punkt może prowadzić do ujawnienia danych użytkownika, co może skutkować przejęciem konta, podszywaniem się pod użytkownika, wyciekiem danych osobowych umożliwiających identyfikację (PII) i innymi konsekwencjami. Przykładowo atakujący może przechwycić dane uwierzytelniające użytkownika, dane sesji lub tokeny uwierzytelniania dwuskładnikowego (2FA), co może umożliwić przeprowadzenie bardziej złożonych ataków.

# Wpływ biznesowy

**Wpływ: UMIARKOWANY**

Przechwycenie danych wrażliwych przesyłanych za pośrednictwem kanału komunikacyjnego spowoduje co najmniej naruszenie prywatności.

Naruszenie poufności danych użytkownika może prowadzić do:

* Kradzieży tożsamości;
* Oszustwa; lub
* Szkód wizerunkowych.

# Czy moja aplikacja jest podatna na zagrożenie „Niezabezpieczona komunikacja”?

Ryzyko to obejmuje wszystkie aspekty niezabezpieczonego przesyłania danych z punktu A do punktu B. Dotyczy komunikacji między urządzeniami mobilnymi, między aplikacją a serwerem lub między urządzeniem mobilnym a innym urządzeniem lub systemem. Ryzyko to obejmuje wszystkie technologie komunikacyjne, które mogą być wykorzystywane przez urządzenie mobilne: TCP/IP, Wi-Fi, Bluetooth/Bluetooth LE, NFC, komunikację dźwiękową, komunikację w podczerwieni, GSM, 3G, SMS itp.

Do tej kategorii należą wszystkie problemy związane z komunikacją TLS, a także wszystkie problemy związane z NFC, Bluetooth i Wi-Fi.

Do charakterystycznych cech tego ryzyka należy przygotowywanie danych wrażliwych do transmisji oraz przesyłanie ich do urządzenia lub z urządzenia. Przykłady danych wrażliwych obejmują klucze szyfrujące, hasła, prywatne informacje użytkowników, dane kont, tokeny sesji, dokumenty, metadane oraz pliki binarne. Dane wrażliwe mogą być przesyłane z serwera do urządzenia, z aplikacji do serwera lub między urządzeniem mobilnym a innym urządzeniem znajdującym się w jego otoczeniu (np. terminalem NFC lub kartą NFC). Cechą definiującą to ryzyko jest istnienie dwóch urządzeń oraz danych przesyłanych między nimi.

Jeżeli dane są przechowywane lokalnie na samym urządzeniu, problem należy do kategorii M9: Niezabezpieczone przechowywanie danych. Jeżeli dane sesji są przesyłane w sposób bezpieczny (np. za pośrednictwem połączenia TLS zapewniającego silne zabezpieczenia), lecz sam identyfikator sesji jest nieprawidłowy (np. jest przewidywalny lub ma niską entropię), problem należy do kategorii M3: Niedostatecznie zabezpieczone uwierzytelnianie i autoryzacja, a nie do kategorii związanej z komunikacją.

Typowe zagrożenia wynikające z niezabezpieczonej komunikacji dotyczą integralności danych, poufności danych oraz integralności pochodzenia danych. Jeżeli dane mogą zostać zmodyfikowane podczas transmisji bez możliwości wykrycia tej modyfikacji (np. w wyniku ataku Man-in-the-Middle (MITM)), stanowi to przykład tego rodzaju ryzyka. Jeżeli dane poufne mogą zostać ujawnione, poznane lub wywnioskowane poprzez obserwowanie komunikacji w trakcie jej trwania (tj. podsłuch) lub poprzez rejestrowanie komunikacji w trakcie jej trwania i późniejsze przeprowadzenie ataku w trybie offline, również stanowi to problem niezabezpieczonej komunikacji. Brak prawidłowego ustanowienia i walidacji połączenia TLS (np. problemy ze sprawdzaniem certyfikatów, stosowanie słabych szyfrów lub inne problemy związane z konfiguracją TLS) także należy do kategorii niezabezpieczonej komunikacji.

# Jak zapobiegać zagrożeniom wynikającym z niezabezpieczonej komunikacji?

**Ogólne dobre praktyki**

* Zakładaj, że warstwa sieciowa nie jest zabezpieczona i jest podatna na podsłuch.
* Stosuj SSL/TLS w kanałach transportowych, które aplikacja mobilna będzie wykorzystywać do przesyłania danych do API backendu lub usługi webowej.
* Uwzględniaj podmioty zewnętrzne, takie jak zewnętrzni dostawcy usług analitycznych, serwisy społecznościowe itp., korzystając z wersji ich usług zabezpieczonych protokołem SSL, gdy aplikacja wykonuje procedurę za pośrednictwem przeglądarki lub WebKit. Unikaj mieszanych sesji SSL, ponieważ mogą one prowadzić do ujawnienia identyfikatora sesji użytkownika.
* Stosuj silne zestawy szyfrów (cipher suites), zgodne ze standardami branżowymi, z kluczami o odpowiedniej długości.
* Stosuj certyfikaty podpisane przez zaufany urząd certyfikacji (CA).
* Nigdy nie dopuszczaj nieprawidłowych certyfikatów (samopodpisanych, takich, których ważność wygasła, opartych na niezaufanym korzeniu łańcucha zaufania, odwołanych, z niezgodną nazwą hosta itp.).
* Rozważ stosowanie przypinania certyfikatów (certificate pinning).
* Zawsze wymagaj weryfikacji łańcucha certyfikatów SSL.
* Nawiązuj bezpieczne połączenie wyłącznie po zweryfikowaniu tożsamości serwera docelowego przy użyciu zaufanych certyfikatów znajdujących się w pęku kluczy.
* Ostrzegaj użytkowników za pośrednictwem interfejsu użytkownika (UI), jeżeli aplikacja mobilna wykryje nieprawidłowy certyfikat.
* Nie przesyłaj danych wrażliwych za pośrednictwem alternatywnych kanałów komunikacji (np. SMS, MMS lub powiadomień).
* W miarę możliwości stosuj oddzielną warstwę szyfrowania wszystkich danych wrażliwych przed przekazaniem ich do kanału SSL. W przypadku wykrycia w przyszłości podatności w implementacji SSL zaszyfrowane dane będą stanowiły dodatkową warstwę ochrony przed naruszeniem poufności.
* Podczas cykli wytwarzania oprogramowania unikaj nadpisywania metod weryfikacji SSL w celu umożliwienia akceptowania niezaufanych certyfikatów. Zamiast tego spróbuj korzystać z certyfikatów samopodpisanych lub lokalnego urzędu certyfikacji (CA) na potrzeby prac programistycznych.
* Podczas ocen bezpieczeństwa zaleca się analizowanie ruchu sieciowego aplikacji w celu sprawdzenia, czy jakakolwiek jego część jest przesyłana za pośrednictwem nieszyfrowanych kanałów komunikacji.

**Dobre praktyki właściwe dla systemu iOS**

Domyślne klasy w najnowszej wersji systemu iOS bardzo dobrze obsługują negocjowanie siły szyfrowania SSL. Problemy pojawiają się, gdy programiści tymczasowo dodają kod omijający te domyślne mechanizmy w celu przezwyciężenia trudności napotykanych podczas tworzenia oprogramowania. Oprócz przedstawionych powyżej ogólnych praktyk:

* Upewnij się, że certyfikaty są ważne, i zapewnij odmowę nawiązania połączenia w przypadku niepowodzenia weryfikacji certyfikatu (fail closed).
* Podczas korzystania z `CFNetwork` rozważ użycie Secure Transport API w celu wskazania zaufanych certyfikatów klienta. W niemal wszystkich przypadkach należy stosować `NSStreamSocketSecurityLevelTLSv1` w celu zapewnienia wyższego standardu siły szyfrowania.
* Po zakończeniu prac programistycznych upewnij się, że żadne wywołania `NSURL` (lub funkcji opakowujących `NSURL`) nie dopuszczają certyfikatów samopodpisanych lub nieprawidłowych, na przykład poprzez użycie metody klasy `NSURL` o nazwie `setAllowsAnyHTTPSCertificate`.
* Rozważ stosowanie przypinania certyfikatów w następujący sposób: wyeksportuj certyfikat, dołącz go do pakietu aplikacji i ustanów go jako kotwicę zaufania dla obiektu zaufania. Zastosowanie metody NSURL `connection:willSendRequestForAuthenticationChallenge` umożliwi akceptowanie tego certyfikatu.

**Dobre praktyki właściwe dla systemu Android**

* Po zakończeniu cyklu wytwarzania oprogramowania usuń cały kod, który może umożliwiać aplikacji akceptowanie wszystkich certyfikatów, taki jak org.apache.http.conn.ssl.AllowAllHostnameVerifier lub SSLSocketFactory.ALLOW_ALL_HOSTNAME_VERIFIER. Mechanizmy te są równoważne z obdarzaniem zaufaniem wszystkich certyfikatów.
* Jeżeli korzystasz z klasy rozszerzającej SSLSocketFactory, upewnij się, że metoda checkServerTrusted została prawidłowo zaimplementowana, aby certyfikat serwera był właściwie sprawdzany.
* Unikaj nadpisywania `onReceivedSslError` w celu umożliwienia akceptowania nieprawidłowych certyfikatów SSL.

# Przykładowe scenariusze ataków

Istnieje kilka typowych scenariuszy, które osoby przeprowadzające testy penetracyjne często identyfikują podczas sprawdzania bezpieczeństwa komunikacji aplikacji mobilnej:

**Brak sprawdzania certyfikatów**

Aplikacja mobilna i endpoint pomyślnie nawiązują połączenie i przeprowadzają uzgadnianie TLS (TLS handshake) w celu ustanowienia bezpiecznego kanału komunikacji. Aplikacja mobilna nie sprawdza jednak certyfikatu przedstawionego przez serwer i bezwarunkowo akceptuje każdy przedstawiony jej przez serwer certyfikat. Uniemożliwia to wzajemne uwierzytelnianie aplikacji mobilnej i endpointu. Aplikacja mobilna jest podatna na ataki Man-in-the-Middle przeprowadzane za pośrednictwem serwera proxy TLS.

**Negocjowanie słabych parametrów podczas uzgadniania połączenia**

Aplikacja mobilna i endpoint pomyślnie nawiązują połączenie i negocjują zestaw szyfrów w ramach uzgadniania połączenia. Klient pomyślnie uzgadnia z serwerem wykorzystanie słabego zestawu szyfrów, co prowadzi do zastosowania słabego szyfrowania, które atakujący może z łatwością odszyfrować. Zagraża to poufności kanału komunikacji między aplikacją mobilną a endpointem.

**Wyciek danych związanych z prywatnością**

Aplikacja mobilna przesyła dane osobowe umożliwiające identyfikację do endpointu za pośrednictwem niezabezpieczonych kanałów komunikacji zamiast z wykorzystaniem SSL/TLS. Zagraża to poufności wszelkich danych związanych z prywatnością przesyłanych między aplikacją mobilną a endpointem.

**Wyciek danych uwierzytelniających**

Aplikacja mobilna przesyła dane uwierzytelniające użytkownika do endpointu za pośrednictwem niezabezpieczonych kanałów komunikacji zamiast z wykorzystaniem SSL/TLS. Umożliwia to atakującemu przechwycenie tych danych uwierzytelniających w postaci tekstu jawnego.

**Obejście uwierzytelniania dwuskładnikowego**

Aplikacja mobilna otrzymuje identyfikator sesji z endpointu za pośrednictwem niezabezpieczonych kanałów komunikacji zamiast z wykorzystaniem SSL/TLS. Umożliwia to atakującemu obejście uwierzytelniania dwuskładnikowego poprzez wykorzystanie przechwyconego identyfikatora sesji.

# Źródła

- OWASP
  - [OWASP](https://www.owasp.org/)
- Zewnętrzne
  - [Źródła zewnętrzne](http://cwe.mitre.org/)
