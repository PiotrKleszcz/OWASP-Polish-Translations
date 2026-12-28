---

layout: col-sidebar
title: "M9: Niezabezpieczone przechowywanie danych"
---

# Źródła zagrożeń

**Zależne od aplikacji**

Niezabezpieczone przechowywanie danych w aplikacji mobilnej może przyciągać różne podmioty stanowiące zagrożenie, które dążą do wykorzystania podatności i uzyskania nieautoryzowanego dostępu do informacji wrażliwych. Do podmiotów tych należą wykwalifikowani atakujący obierający za cel aplikacje mobilne w celu pozyskania wartościowych danych, osoby wewnątrz organizacji lub zespołu programistycznego działające w złej wierze i nadużywające swoich uprawnień, podmioty wspierane przez państwa prowadzące cyberszpiegostwo, cyberprzestępcy dążący do uzyskania korzyści finansowych poprzez kradzież danych lub wymuszanie okupu, script kiddies (niedoświadczeni atakujący korzystający z gotowych narzędzi) przeprowadzający proste ataki, brokerzy danych dążący do wykorzystania niezabezpieczonego przechowywania danych w celu sprzedaży informacji osobowych, konkurenci i szpiedzy przemysłowi dążący do uzyskania przewagi konkurencyjnej, a także aktywiści lub haktywiści kierujący się motywacjami ideologicznymi.

Podmioty te wykorzystują podatności takie jak słabe szyfrowanie, niewystarczająca ochrona danych, niezabezpieczone mechanizmy przechowywania danych oraz nieprawidłowe postępowanie z danymi uwierzytelniającymi użytkowników. W celu ograniczenia ryzyka związanego z niezabezpieczonym przechowywaniem danych kluczowe znaczenie ma wdrażanie przez twórców aplikacji mobilnych i organizacje skutecznych środków bezpieczeństwa, takich jak silne szyfrowanie, praktyki bezpiecznego przechowywania danych oraz przestrzeganie dobrych praktyk bezpieczeństwa aplikacji mobilnych.

# Wektory ataku

**Możliwość wykorzystania: ŁATWA**

Niezabezpieczone przechowywanie danych w aplikacji mobilnej naraża ją na różne wektory ataku umożliwiające podmiotom stanowiącym zagrożenie wykorzystanie podatności. Wektory ataku obejmują nieautoryzowany dostęp do systemu plików urządzenia za pomocą środków fizycznych lub zdalnych, wykorzystywanie słabego szyfrowania lub jego braku, przechwytywanie transmisji danych oraz wykorzystywanie złośliwego oprogramowania lub złośliwych aplikacji zainstalowanych na urządzeniu. Ponadto urządzenia z uprawnieniami root lub urządzenia po jailbreaku umożliwiają atakującym obejście mechanizmów bezpieczeństwa i uzyskanie bezpośredniego dostępu do danych wrażliwych. Inne wektory ataku obejmują techniki inżynierii społecznej wykorzystywane do nakłaniania użytkowników do udostępniania swoich danych lub manipulowanie zachowaniem aplikacji.

Ogólnie rzecz biorąc, niezabezpieczone przechowywanie danych w aplikacji mobilnej stwarza możliwości przeprowadzania ataków, począwszy od bezpośredniego pozyskiwania danych, a skończywszy na przechwytywaniu informacji wrażliwych. Podkreśla to kluczowe znaczenie stosowania silnego szyfrowania, bezpiecznych protokołów transmisji oraz kompleksowych środków bezpieczeństwa podczas tworzenia aplikacji mobilnych.

# Słaby punkt bezpieczeństwa

**Powszechność: CZĘSTA**

**Wykrywalność: ŚREDNIA**

Niezabezpieczone przechowywanie danych w aplikacji mobilnej obejmuje różne słabe punkty bezpieczeństwa, które mogą zagrażać poufności i integralności przechowywanych informacji. Słabe punkty te obejmują stosowanie słabego szyfrowania lub całkowity brak szyfrowania, co umożliwia atakującym łatwe uzyskiwanie dostępu do danych wrażliwych i ich odszyfrowywanie. Ponadto przechowywanie danych w łatwo dostępnych miejscach systemu plików urządzenia, np. w plikach zawierających tekst jawny lub niezabezpieczonych bazach danych, naraża je na nieautoryzowane pozyskiwanie lub manipulację. Niewystarczające mechanizmy kontroli dostępu i uwierzytelniania użytkowników dodatkowo pogłębiają problem, umożliwiając nieuprawnionym osobom uzyskanie dostępu do danych wrażliwych.

Ponadto brak bezpiecznych protokołów transmisji danych naraża dane na przechwycenie podczas komunikacji między aplikacją mobilną a serwerami zewnętrznymi. Łącznie te słabe punkty bezpieczeństwa związane z przechowywaniem danych w aplikacjach mobilnych stwarzają możliwości naruszenia bezpieczeństwa danych, uzyskania nieautoryzowanego dostępu i manipulowania danymi. Podkreśla to kluczowe znaczenie stosowania silnego szyfrowania, praktyk bezpiecznego przechowywania danych oraz rygorystycznych mechanizmów kontroli dostępu w celu ograniczenia tego ryzyka.

# Wpływ techniczny

**Wpływ: POWAŻNY**

Niezabezpieczone przechowywanie danych w aplikacji mobilnej może mieć znaczące konsekwencje techniczne, które negatywnie wpływają na ogólne bezpieczeństwo i funkcjonalność aplikacji. Konsekwencje te obejmują:

**Naruszenia bezpieczeństwa danych:** niezabezpieczone przechowywanie danych naraża informacje wrażliwe na nieautoryzowany dostęp i naruszenia bezpieczeństwa danych. Atakujący mogą wykorzystywać podatności w celu pozyskiwania danych wrażliwych lub manipulowania nimi, co może prowadzić do naruszeń prywatności i utraty informacji poufnych.

**Skompromitowane konta użytkowników:** niewystarczające praktyki przechowywania danych mogą prowadzić do kompromitacji kont użytkowników. Atakujący mogą uzyskać dostęp do danych uwierzytelniających wykorzystywanych podczas logowania lub do informacji osobowych przechowywanych w niezabezpieczony sposób, co może prowadzić do nieautoryzowanego dostępu do kont, kradzieży tożsamości lub wykonywania nieautoryzowanych działań w imieniu użytkownika.

**Manipulacja danymi i problemy z integralnością:** bez odpowiednich środków ochrony danych atakujący mogą modyfikować przechowywane dane lub nimi manipulować. Może to prowadzić do problemów z integralnością danych, występowania niedokładnych informacji lub wstrzykiwania złośliwych treści do magazynów danych aplikacji.

**Nieautoryzowany dostęp do zasobów aplikacji:** niezabezpieczone przechowywanie danych może umożliwić atakującym uzyskanie nieautoryzowanego dostępu do krytycznych zasobów aplikacji. Obejmuje to pliki zawierające dane wrażliwe, pliki konfiguracyjne lub klucze kryptograficzne przechowywane w aplikacji, które mogą zostać wykorzystane do naruszenia bezpieczeństwa funkcjonalności aplikacji lub wykorzystania podatności systemów stanowiących podstawę jej działania.

**Szkody wizerunkowe i utrata zaufania:** wykrycie niezabezpieczonego przechowywania danych w aplikacji może poważnie zaszkodzić reputacji twórcy aplikacji lub organizacji oraz podważyć zaufanie do nich. Użytkownicy mogą utracić zaufanie do bezpieczeństwa aplikacji, co może prowadzić do zmniejszenia stopnia jej upowszechnienia wśród użytkowników oraz potencjalnych konsekwencji prawnych i regulacyjnych.

**Naruszenia wymagań zgodności:** niezabezpieczone przechowywanie danych może prowadzić do niezgodności z przepisami branżowymi i standardami ochrony danych. Twórcy aplikacji mogą podlegać sankcjom lub działaniom prawnym, jeżeli nie zapewnią odpowiedniej ochrony danych użytkowników i nie będą przestrzegać praktyk bezpiecznego przechowywania danych.

# Wpływ biznesowy

**Wpływ: POWAŻNY**

Wpływ biznesowy niezabezpieczonego przechowywania danych w aplikacji mobilnej może być znaczący i rozległy. Poniżej przedstawiono niektóre kluczowe konsekwencje biznesowe:

**Szkody wizerunkowe:** niezabezpieczone przechowywanie danych może prowadzić do naruszeń bezpieczeństwa danych i kompromitacji kont użytkowników, co może poważnie zaszkodzić reputacji organizacji oraz podważyć zaufanie do niej. Informacje o naruszeniach bezpieczeństwa danych mogą szybko się rozprzestrzeniać, powodując negatywny rozgłos medialny, niezadowolenie klientów oraz potencjalną utratę możliwości biznesowych.

**Utrata zaufania klientów:** jeżeli bezpieczeństwo danych wrażliwych klientów zostanie naruszone w wyniku niezabezpieczonego przechowywania danych, klienci mogą utracić zaufanie do zdolności organizacji do ochrony ich informacji. Utrata zaufania może prowadzić do zmniejszenia lojalności klientów, zwiększonego odpływu klientów oraz negatywnego wpływu na ich ogólne zadowolenie.

**Konsekwencje prawne i regulacyjne:** niewystarczające praktyki przechowywania danych mogą prowadzić do niezgodności z przepisami branżowymi i przepisami dotyczącymi ochrony danych. Organizacje mogą ponosić konsekwencje prawne, w tym kary finansowe, sankcje lub konsekwencje pozwów sądowych, z powodu niezapewnienia odpowiedniej ochrony danych użytkowników. Naruszenia wymagań zgodności mogą również zaszkodzić reputacji organizacji oraz jej wiarygodności w oczach klientów i partnerów biznesowych.

**Konsekwencje finansowe:** naruszenia bezpieczeństwa danych i wynikające z nich następstwa mogą mieć znaczące konsekwencje finansowe dla organizacji. Obejmuje to koszty związane z badaniem naruszenia, powiadamianiem klientów, których ono dotyczy, zapewnianiem usług ochrony przed kradzieżą tożsamości, potencjalnymi ugodami sądowymi i pozasądowymi oraz utratą możliwości biznesowych.

**Osłabienie pozycji konkurencyjnej:** w dzisiejszym wysoce konkurencyjnym środowisku organizacje, w których dochodzi do naruszeń bezpieczeństwa danych lub które są znane z niezabezpieczonego przechowywania danych, mogą doświadczyć osłabienia swojej pozycji konkurencyjnej. Klienci zwracają coraz większą uwagę na bezpieczeństwo swoich danych i mogą wybierać konkurentów, którzy wykazali się większą skutecznością w ochronie informacji wrażliwych.

# Czy moja aplikacja jest podatna na zagrożenie „Niezabezpieczone przechowywanie danych”?

Niezabezpieczone przechowywanie danych i niezamierzony wyciek danych w aplikacji mobilnej mogą przejawiać się na różne sposoby, prowadząc do potencjalnych naruszeń prywatności i nieautoryzowanego dostępu do informacji wrażliwych. Poniżej przedstawiono typowe przejawy tych problemów:

**Brak mechanizmów kontroli dostępu:** niewystarczające mechanizmy kontroli dostępu w aplikacji mogą umożliwiać nieuprawnionym użytkownikom lub atakującym uzyskanie dostępu do danych wrażliwych przechowywanych na urządzeniu lub w bazach danych aplikacji.

**Niewystarczające szyfrowanie:** brak prawidłowego szyfrowania danych wrażliwych może prowadzić do niezamierzonego wycieku danych, jeżeli atakujący uzyska dostęp do miejsca ich przechowywania. Bez szyfrowania dane można z łatwością odczytać i niewłaściwie wykorzystać.

**Niezamierzone ujawnienie danych:** aplikacje mobilne mogą nieumyślnie ujawniać dane wrażliwe za pośrednictwem logów aplikacji, komunikatów o błędach lub funkcji debugowania, umożliwiając nieuprawnionym osobom wyświetlanie lub przechwytywanie informacji wrażliwych.

**Niewystarczająco zabezpieczone zarządzanie sesjami:** słabe mechanizmy zarządzania sesjami mogą prowadzić do niezamierzonego wycieku danych. Jeżeli tokeny sesji lub informacje wykorzystywane do uwierzytelniania użytkowników nie są odpowiednio chronione lub zarządzane, mogą zostać przechwycone lub poddane manipulacji, umożliwiając nieautoryzowany dostęp do danych wrażliwych.

**Niewystarczająca walidacja danych wejściowych:** niewystarczająca walidacja danych wejściowych i sanityzacja danych mogą prowadzić do niezamierzonego wycieku danych. Atakujący mogą wykorzystać ten słaby punkt do wstrzykiwania złośliwych skryptów lub pozyskiwania danych wrażliwych poprzez manipulowanie polami danych wejściowych.

**Błędne konfiguracje pamięci masowej w chmurze:** jeżeli aplikacja mobilna wykorzystuje usługi pamięci masowej w chmurze do przechowywania danych, a konfiguracje tych usług są niewłaściwie zarządzane lub błędnie skonfigurowane, może to prowadzić do niezamierzonego ujawnienia przechowywanych danych lub uzyskania do nich nieautoryzowanego dostępu.

**Podatności bibliotek podmiotów trzecich:** niezabezpieczone biblioteki podmiotów trzecich wykorzystywane w aplikacji mobilnej mogą zawierać podatności prowadzące do niezamierzonego wycieku danych. Atakujący mogą wykorzystywać te podatności w celu uzyskania nieautoryzowanego dostępu do informacji wrażliwych.

**Niezamierzone udostępnianie danych:** nieprawidłowa obsługa funkcji udostępniania danych w aplikacji może prowadzić do niezamierzonego wycieku danych. Jeżeli dane wrażliwe zostaną udostępnione niezamierzonym odbiorcom lub proces udostępniania nie zostanie odpowiednio zabezpieczony, może to prowadzić do naruszeń prywatności.

# Jak zapobiegać zagrożeniom wynikającym z niezabezpieczonego przechowywania danych?

Aby zapobiegać niezabezpieczonemu przechowywaniu danych w aplikacji mobilnej i zapewnić ochronę danych wrażliwych, należy wdrożyć następujące środki bezpieczeństwa:

**Stosuj silne szyfrowanie:** wdrażaj silne algorytmy i praktyki szyfrowania w celu ochrony danych wrażliwych zarówno w spoczynku (data at rest), jak i podczas transmisji (data in transit). Stosuj algorytmy szyfrowania zgodne ze standardami branżowymi i zapewnij bezpieczne przechowywanie kluczy szyfrujących oraz zarządzanie nimi.

**Zabezpieczaj transmisję danych:** stosuj bezpieczne protokoły komunikacyjne (np. HTTPS, SSL/TLS) w celu ochrony danych podczas transmisji między aplikacją mobilną a serwerami backendowymi. Unikaj przesyłania danych wrażliwych za pośrednictwem niezabezpieczonych kanałów komunikacji.

**Wdrażaj mechanizmy bezpiecznego przechowywania danych:** przechowuj dane wrażliwe w bezpiecznych miejscach przechowywania danych, niedostępnych dla nieuprawnionych użytkowników. Korzystaj z mechanizmów bezpiecznego przechowywania danych właściwych dla danej platformy, udostępnianych przez mobilny system operacyjny, takich jak Keychain (iOS) lub Keystore (Android).

**Stosuj odpowiednie mechanizmy kontroli dostępu:** wdrażaj skuteczne mechanizmy kontroli dostępu w celu ograniczenia nieautoryzowanego dostępu do danych wrażliwych. Bezpiecznie uwierzytelniaj użytkowników, egzekwuj mechanizmy kontroli dostępu oparte na rolach (RBAC) i weryfikuj uprawnienia użytkowników przed przyznaniem dostępu do informacji wrażliwych.

**Waliduj dane wejściowe i przeprowadzaj sanityzację danych:** wdrażaj techniki walidacji danych wejściowych i sanityzacji danych w celu zapobiegania atakom polegającym na wstrzykiwaniu oraz zapewnienia, że przechowywane są wyłącznie prawidłowe i oczekiwane dane. Waliduj dane wejściowe użytkowników, aby ograniczyć ryzyko wstrzyknięcia złośliwego kodu lub niezamierzonego wycieku danych.

**Stosuj bezpieczne zarządzanie sesjami:** wdrażaj techniki bezpiecznego zarządzania sesjami, takie jak wykorzystywanie losowo generowanych tokenów sesji, ustawianie odpowiednich limitów czasu trwania sesji oraz bezpieczne przechowywanie danych sesji po stronie klienta i serwera.

**Regularnie aktualizuj zależności i stosuj poprawki bezpieczeństwa:** utrzymuj wszystkie biblioteki, frameworki i zależności podmiotów trzecich w aktualnym stanie, ponieważ mogą one zawierać podatności bezpieczeństwa prowadzące do niezabezpieczonego przechowywania danych. Regularnie stosuj poprawki bezpieczeństwa i aktualizacje udostępniane przez odpowiednich dostawców.

**Bądź na bieżąco:** śledź najnowsze zagrożenia bezpieczeństwa i podatności w środowisku aplikacji mobilnych. Monitoruj fora poświęcone bezpieczeństwu, komunikaty dotyczące bezpieczeństwa oraz aktualizacje platform mobilnych, aby zapewnić odpowiednio szybkie ograniczanie pojawiających się zagrożeń.

# Przykładowe scenariusze ataków

Poniżej przedstawiono kilka przykładowych scenariuszy ilustrujących potencjalne przypadki niezabezpieczonego przechowywania danych w aplikacji mobilnej:

**Przechowywanie haseł w postaci tekstu jawnego:** aplikacja mobilna przechowuje hasła użytkowników w postaci tekstu jawnego w lokalnej bazie danych lub pliku, co umożliwia atakującemu łatwe pozyskanie i niewłaściwe wykorzystanie tych danych uwierzytelniających w przypadku uzyskania nieautoryzowanego dostępu do urządzenia.

**Niezabezpieczone lokalne przechowywanie danych:** aplikacja mobilna przechowuje dane wrażliwe użytkowników, takie jak dane osobowe umożliwiające identyfikację (PII), lokalnie na urządzeniu bez stosowania odpowiednich mechanizmów kontroli dostępu lub szyfrowania. Umożliwia to każdej osobie posiadającej fizyczny dostęp do urządzenia pozyskanie i wyświetlenie tych danych.

**Niezabezpieczone przechowywanie danych w pamięci podręcznej:** aplikacja mobilna przechowuje dane wrażliwe, takie jak tokeny uwierzytelniające użytkowników lub informacje dotyczące sesji, w pamięci podręcznej (cache) bez wdrożenia odpowiednich środków bezpieczeństwa. Jeżeli atakujący uzyska dostęp do pamięci podręcznej urządzenia, może pozyskać te dane uwierzytelniające i podszywać się pod użytkownika.

**Niezabezpieczone rejestrowanie zdarzeń:** aplikacja mobilna rejestruje w logach dane wrażliwe, w tym działania użytkowników, odpowiedzi API lub komunikaty o błędach, bez odpowiednich mechanizmów bezpieczeństwa. Może to prowadzić do niezamierzonego ujawnienia informacji wrażliwych, jeżeli atakujący uzyska dostęp do urządzenia lub przechwyci pliki logów.

**Niezabezpieczona konfiguracja pamięci masowej w chmurze:** aplikacja mobilna wykorzystuje usługi pamięci masowej w chmurze do przechowywania danych użytkowników, lecz nieprawidłowo konfiguruje uprawnienia dostępu do pamięci masowej, umożliwiając nieautoryzowany dostęp do przechowywanych informacji. Może to prowadzić do wycieku danych lub nieautoryzowanego ujawnienia danych wrażliwych.

**Nieprawidłowa obsługa plików tymczasowych:** aplikacja mobilna tworzy pliki tymczasowe w celu przetwarzania lub przechowywania danych wrażliwych, lecz nie zapewnia prawidłowej obsługi tych plików ani ich późniejszego usuwania. Powoduje to ujawnienie informacji wrażliwych i naraża je na nieautoryzowany dostęp.

# Źródła

- OWASP
  - [OWASP](https://www.owasp.org/)
- Zewnętrzne
  - [Źródła zewnętrzne](http://cwe.mitre.org/)
