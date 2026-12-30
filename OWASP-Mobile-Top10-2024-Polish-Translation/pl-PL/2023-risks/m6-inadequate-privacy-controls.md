---
layout: col-sidebar
title: "M6: Niedostateczne mechanizmy ochrony prywatności"
---

# Źródła zagrożeń

**Zależne od aplikacji**

Mechanizmy ochrony prywatności dotyczą ochrony danych osobowych umożliwiających identyfikację (Personally Identifiable Information, PII), takich jak imiona i nazwiska, adresy, dane kart kredytowych, adresy e-mail i adresy IP oraz informacje dotyczące zdrowia, religii, seksualności i poglądów politycznych.

Informacje te są wartościowe dla atakujących z kilku powodów. Przykładowo atakujący może:
- Podszywać się pod ofiarę w celu popełnienia oszustwa;
- Niewłaściwie wykorzystywać dane płatnicze ofiary;
- Szantażować ofiarę przy użyciu informacji wrażliwych; lub
- Wyrządzić szkodę ofierze poprzez zniszczenie jej danych krytycznych lub manipulowanie nimi.

Ogólnie rzecz biorąc, dane PII mogą zostać ujawnione (naruszenie poufności), zmodyfikowane (naruszenie integralności) lub zniszczone bądź zablokowane (naruszenie dostępności).

# Wektory ataku

**Możliwość wykorzystania: ŚREDNIA**

Typowe źródła danych PII są dobrze chronione, np. izolowane środowisko aplikacji (sandbox), komunikacja sieciowa z serwerem, logi aplikacji i kopie zapasowe. Niektóre źródła są słabiej chronione, lecz nadal trudno dostępne, np. parametry zapytania URL i zawartość schowka.

Pozyskanie danych PII wymaga zatem od atakującego wcześniejszego przełamania zabezpieczeń na innym poziomie. Atakujący mogą podsłuchiwać komunikację sieciową, uzyskiwać dostęp do systemu plików, schowka lub logów przy użyciu konia trojańskiego bądź uzyskać fizyczny dostęp do urządzenia mobilnego i utworzyć kopię zapasową w celu jej analizy. Ponieważ dane PII są danymi, które można przechowywać, przetwarzać i przesyłać za pomocą wszystkich środków dostępnych na urządzeniach mobilnych, istnieje wiele możliwości ich pozyskiwania lub manipulowania nimi.

# Słaby punkt bezpieczeństwa

**Powszechność: CZĘSTA**

**Wykrywalność: ŁATWA**

Niemal wszystkie aplikacje przetwarzają pewnego rodzaju dane PII. Wiele z nich gromadzi i przetwarza nawet więcej danych, niż jest to niezbędne do realizacji ich przeznaczenia, co bez uzasadnienia biznesowego czyni je atrakcyjniejszym celem ataków.

Ryzyko naruszenia prywatności wzrasta w wyniku nieostrożnego postępowania programistów z danymi PII. Dane PII należy zawsze przetwarzać z uwzględnieniem możliwości uzyskania przez atakującego dostępu do komunikacji i nośników danych.

Aplikacja jest zatem podatna na naruszenia prywatności, jeżeli niektóre gromadzone przez nią dane osobowe stanowią dla atakującego zachętę do manipulowania tymi danymi lub ich niewłaściwego wykorzystywania za pośrednictwem niewystarczająco zabezpieczonego nośnika danych lub medium transmisyjnego.

# Wpływ techniczny

**Wpływ: NISKI**

Naruszenia prywatności zazwyczaj mają niewielki wpływ techniczny na system jako całość. Jedynie w przypadku, gdy dane PII obejmują informacje takie jak dane uwierzytelniające, naruszenia te mogą wpływać na niektóre ogólne właściwości bezpieczeństwa systemu, np. możliwość prześledzenia działań.

Manipulowanie danymi użytkownika może uniemożliwić mu korzystanie z systemu. Nieprawidłowo sformowane dane mogą również zakłócić działanie backendu, jeżeli brakuje w nim prawidłowej sanityzacji i obsługi wyjątków.

# Wpływ biznesowy

**Wpływ: POWAŻNY**

Zakres i powaga wpływu biznesowego naruszenia prywatności w znacznym stopniu zależą od liczby użytkowników, których ono dotyczy, krytyczności danych objętych naruszeniem oraz przepisów dotyczących ochrony danych obowiązujących w miejscu, w którym doszło do naruszenia. Wpływ biznesowy naruszeń prywatności zazwyczaj obejmuje co najmniej następujące konsekwencje:

**Naruszenie przepisów prawa:** przepisy prawa stanowią największe wyzwanie związane z mechanizmami ochrony prywatności. RODO (GDPR, Europa), CCPA (Kalifornia, USA), PDPA (Singapur), PIPEDA (Kanada), LGPD (Brazylia), Data Protection Act 2018 (Wielka Brytania), POPIA (Republika Południowej Afryki) oraz PDPL (Chiny) to przykłady odpowiednich przepisów przewidujących sankcje wobec przedsiębiorstw, które nie zapewniają ochrony danych swoich użytkowników.

**Szkody finansowe wynikające z pozwów sądowych wnoszonych przez poszkodowanych:** każda osoba bezpośrednio dotknięta naruszeniem prywatności może pozwać dostawcę aplikacji, który dopuścił do tego naruszenia. Pozwy te mogą zakończyć się powodzeniem w zależności od obowiązujących przepisów prawa oraz możliwości wykazania przez dostawcę, że stosował odpowiednie i aktualne mechanizmy ochrony.

**Szkody wizerunkowe:** jeżeli naruszenie prywatności dotyczy użytkowników na dużą skalę, informacje o nim prawdopodobnie zostaną opublikowane w mediach, powodując negatywny rozgłos medialny dla dostawcy aplikacji. W konsekwencji sprzedaż i wykorzystanie aplikacji, a nawet innych, niezwiązanych z nią produktów tego samego dostawcy, mogą się zmniejszyć.

**Utrata lub kradzież danych PII:** skradzione informacje mogą zostać niewłaściwie wykorzystane, nawet do przeprowadzania ataków na dostawcę aplikacji. Przykładowo określone dane użytkownika mogą zostać wykorzystane do przeprowadzenia ataku wykorzystującego inżynierię społeczną na dostawcę poprzez podszywanie się pod ofiarę.

# Czy moja aplikacja jest podatna na zagrożenie „Niedostateczne mechanizmy ochrony prywatności”?

Aplikacja może być podatna na zagrożenia wynikające z niedostatecznych mechanizmów ochrony prywatności wyłącznie wtedy, gdy przetwarza pewnego rodzaju dane osobowe umożliwiające identyfikację. Dzieje się tak niemal zawsze: adresy IP aplikacji klienckich widoczne dla serwera, logi dotyczące użytkowania aplikacji oraz metadane przesyłane wraz z raportami o awariach lub danymi analitycznymi stanowią dane PII występujące w większości aplikacji. Zazwyczaj aplikacja gromadzi i przetwarza dodatkowe, bardziej wrażliwe dane PII swoich użytkowników, takie jak dane kont, dane płatnicze, dane lokalizacyjne i inne informacje.

Aplikacja wykorzystująca dane PII może je ujawnić w taki sam sposób jak wszelkie inne dane wrażliwe. Dzieje się tak przede wszystkim poprzez:

- Niezabezpieczone przechowywanie danych i niezabezpieczoną komunikację (por. [M5](m5-insecure-communication.md), [M9](m9-insecure-data-storage.md));
- Dostęp do danych przy niedostatecznie zabezpieczonym uwierzytelnianiu i autoryzacji (por. [M3](m3-insecure-authentication-authorization.md), [M1](m1-improper-credential-usage.md)); oraz
- Ataki wewnętrzne na izolowane środowisko aplikacji (por. [M2](m2-inadequate-supply-chain-security.md), [M4](m4-insufficient-input-output-validation.md), [M8](m8-security-misconfiguration.md)).

Pozostałe kategorie zagrożeń OWASP Mobile Top 10 dostarczają bardziej szczegółowych informacji na temat podatności aplikacji na poszczególne wektory ataku.

# Jak zapobiegać zagrożeniom wynikającym z niedostatecznych mechanizmów ochrony prywatności?

Nie można zaatakować czegoś, co nie istnieje, dlatego najbezpieczniejszym podejściem do zapobiegania naruszeniom prywatności jest minimalizowanie ilości i różnorodności przetwarzanych danych PII. Wymaga to pełnej świadomości wszystkich zasobów obejmujących dane osobowe umożliwiające identyfikację w danej aplikacji. Dysponując tą wiedzą, należy rozważyć następujące pytania:

- Czy wszystkie przetwarzane dane PII są rzeczywiście niezbędne, np. imię i nazwisko, adres, płeć, wiek?
- Czy niektóre dane PII można zastąpić informacjami o mniejszej krytyczności, np. precyzyjne dane lokalizacyjne przybliżonymi danymi lokalizacyjnymi?
- Czy można ograniczyć ilość niektórych danych PII, np. aktualizować dane lokalizacyjne co godzinę zamiast co minutę?
- Czy niektóre dane PII można poddać anonimizacji lub rozmywaniu, np. poprzez obliczanie wartości skrótu, grupowanie danych w przedziały lub dodawanie szumu?
- Czy niektóre dane PII można usunąć po upływie określonego okresu, np. przechowywać wyłącznie dane dotyczące zdrowia z ostatniego tygodnia?
- Czy użytkownicy mogą wyrazić zgodę na opcjonalne wykorzystywanie danych PII, np. w celu uzyskania lepszej jakości usług, będąc jednocześnie świadomymi dodatkowego ryzyka?

Pozostałe dane PII nie powinny być przechowywane ani przesyłane, chyba że jest to bezwzględnie konieczne. Jeżeli muszą być przechowywane lub przesyłane, dostęp do nich musi być chroniony za pomocą prawidłowego uwierzytelniania oraz, w razie potrzeby, autoryzacji. W przypadku szczególnie krytycznych danych należy również rozważyć zastosowanie ochrony wielowarstwowej (defense in depth). Przykładowo dane dotyczące zdrowia mogą być dodatkowo szyfrowane przy użyciu klucza zabezpieczonego mechanizmem sealing w module TPM urządzenia, niezależnie od ich przechowywania w izolowanym środowisku aplikacji. Dzięki temu nawet jeżeli atakującemu uda się obejść ograniczenia izolowanego środowiska, dane nadal pozostaną niemożliwe do odczytania. Pozostałe kategorie zagrożeń OWASP Mobile Top 10 wskazują środki umożliwiające bezpieczne przechowywanie i przesyłanie danych wrażliwych, uzyskiwanie do nich dostępu oraz inne sposoby postępowania z nimi.

Modelowanie zagrożeń (threat modeling) może zostać wykorzystane do określenia najbardziej prawdopodobnych sposobów wystąpienia naruszeń prywatności w danej aplikacji. Działania związane z zabezpieczaniem danych PII można następnie skoncentrować na tych zagrożeniach.

Narzędzia statycznej i dynamicznej analizy bezpieczeństwa mogą ujawniać typowe błędy, takie jak rejestrowanie danych wrażliwych w logach lub ich wyciek do schowka bądź parametrów zapytania URL.

# Przykładowe scenariusze ataków

Poniższe scenariusze przedstawiają niedostateczne mechanizmy ochrony prywatności w aplikacjach mobilnych:

**Scenariusz nr 1:** Niewystarczająca sanityzacja logów i komunikatów o błędach.

Raportowanie logów i wyjątków ma zasadnicze znaczenie dla zapewniania jakości aplikacji działającej w środowisku produkcyjnym. Raporty o awariach i inne dane dotyczące użytkowania pomagają programistom usuwać błędy i poznawać sposoby korzystania z ich aplikacji. Logi i komunikaty o błędach mogą jednak zawierać dane PII, jeżeli programiści zdecydowali się umieścić te dane w logach lub komunikatach o błędach. Biblioteki podmiotów trzecich również mogą uwzględniać dane PII w swoich komunikatach o błędach i logach. Przykładem często występującego problemu są wyjątki bazy danych ujawniające część zapytania lub jego wyniku. Informacje te najprawdopodobniej będą widoczne dla każdego dostawcy platformy wykorzystywanej do gromadzenia i oceny raportów o awariach. Mogą również stać się widoczne dla użytkownika, jeżeli błąd zostanie wyświetlony na ekranie, lub dla atakujących, którzy mogą odczytywać logi urządzenia. Programiści powinni zachować szczególną ostrożność w odniesieniu do informacji zapisywanych w logach oraz zapewnić sanityzację komunikatów o wyjątkach przed ich wyświetleniem użytkownikowi lub przesłaniem do serwera.

**Scenariusz nr 2:** Wykorzystywanie danych PII w parametrach zapytania URL.

Parametry zapytania URL są często wykorzystywane do przesyłania argumentów żądania do serwera. Parametry zapytania URL są jednak widoczne co najmniej w logach serwera, a często również w danych analitycznych witryny internetowej i potencjalnie w lokalnej historii przeglądania. Dlatego informacje wrażliwe nigdy nie powinny być przesyłane jako parametry zapytania. Zamiast tego należy je przesyłać w nagłówku lub jako część treści żądania.

**Scenariusz nr 3:** Wykluczanie danych osobowych z kopii zapasowych/brak ustawienia hasFragileUserData.

Większość danych PII przetwarzanych przez aplikację jest przechowywana w jej izolowanym środowisku. Aplikacja powinna jawnie określać w swojej konfiguracji, które dane należy uwzględniać w kopiach zapasowych urządzenia. Atakujący może uzyskać dostęp do urządzenia i utworzyć kopię zapasową lub pozyskać kopię zapasową z innego źródła, a następnie wydobyć z niej zawartość izolowanego środowiska aplikacji.

Alternatywnie, poprzez ustawienie wartości hasFragileUserData na „true” w systemie Android, aplikacja może zachować swoje dane po odinstalowaniu. Atakujący, któremu uda się później zainstalować złośliwą aplikację o tym samym identyfikatorze pakietu, może uzyskać dostęp do tych danych.

Dlatego oba ustawienia powinny być jawnie określone dla aplikacji, aby zapewnić przejrzystość intencji programistów oraz kontrolować przepływ informacji poprzez kopie zapasowe lub między kolejnymi instalacjami aplikacji.

# Źródła

- OWASP
  - [User Privacy Protection Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/User_Privacy_Protection_Cheat_Sheet.html)
  - [Testing User Privacy Protection (MASTG)](https://mas.owasp.org/MASTG/General/0x04i-Testing-User-Privacy-Protection/)
  - [OWASP Top 10 Privacy Risks](https://owasp.org/www-project-top-10-privacy-risks/)
  - [OWASP Top 10 for Large Language Models: LLM06: Sensitive Information Disclosure](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- Zewnętrzne
  - [Ogólne rozporządzenie UE o ochronie danych (RODO)](https://gdpr.eu/)
