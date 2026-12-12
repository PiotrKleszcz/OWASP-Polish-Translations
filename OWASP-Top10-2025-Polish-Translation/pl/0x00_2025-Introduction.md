![Logo OWASP](../assets/TOP_10_logo_Final_Logo_Colour.png)

# Dziesięć najbardziej krytycznych ryzyk związanych z bezpieczeństwem aplikacji webowych

# Wprowadzenie

Witamy w ósmym wydaniu OWASP Top Ten!

Serdecznie dziękujemy wszystkim, którzy przekazali dane oraz podzielili się swoimi spostrzeżeniami w badaniu społeczności. Bez Was to wydanie nie byłoby możliwe. **DZIĘKUJEMY!**


## Przedstawiamy OWASP Top 10:2025



* [A01:2025 - Niewłaściwa kontrola dostępu](A01_2025-Broken_Access_Control.md)
* [A02:2025 - Nieprawidłowa konfiguracja zabezpieczeń](A02_2025-Security_Misconfiguration.md)
* [A03:2025 - Naruszenia bezpieczeństwa łańcucha dostaw oprogramowania](A03_2025-Software_Supply_Chain_Failures.md)
* [A04:2025 - Błędy kryptograficzne](A04_2025-Cryptographic_Failures.md)
* [A05:2025 - Wstrzykiwanie](A05_2025-Injection.md)
* [A06:2025 - Niebezpieczny projekt](A06_2025-Insecure_Design.md)
* [A07:2025 - Błędy uwierzytelniania](A07_2025-Authentication_Failures.md)
* [A08:2025 - Naruszenia integralności oprogramowania lub danych](A08_2025-Software_or_Data_Integrity_Failures.md)
* [A09:2025 - Błędy rejestrowania zdarzeń bezpieczeństwa i alertowania](A09_2025-Security_Logging_and_Alerting_Failures.md)
* [A10:2025 - Nieprawidłowa obsługa wyjątków i sytuacji błędnych](A10_2025-Mishandling_of_Exceptional_Conditions.md)


## Co zmieniło się w Top 10 w 2025 roku

W wydaniu Top Ten z 2025 roku pojawiły się dwie nowe kategorie oraz dokonano jednego scalenia kategorii. Staraliśmy się w możliwie największym stopniu koncentrować na przyczynach źródłowych, a nie na objawach. Ze względu na złożoność inżynierii oprogramowania i jego bezpieczeństwa stworzenie dziesięciu kategorii bez pewnego stopnia nakładania się ich zakresów jest praktycznie niemożliwe.

![Mapowanie kategorii](../assets/2025-mappings.png)

* **[A01:2025 - Niewłaściwa kontrola dostępu](A01_2025-Broken_Access_Control.md)** utrzymuje pierwszą pozycję jako najpoważniejsze ryzyko związane z bezpieczeństwem aplikacji. Przekazane dane wskazują, że średnio w 3,73% testowanych aplikacji występowała co najmniej jedna z 40 słabości ujętych w klasyfikacji Common Weakness Enumeration (CWE) należących do tej kategorii. Jak wskazuje przerywana linia na powyższym rysunku, Server-Side Request Forgery (SSRF) zostało włączone do tej kategorii.
* **[A02:2025 - Nieprawidłowa konfiguracja zabezpieczeń](A02_2025-Security_Misconfiguration.md)** awansowała z piątej pozycji w 2021 roku na drugą w 2025 roku. Nieprawidłowe konfiguracje występują częściej w danych zgromadzonych na potrzeby tej edycji. W 3,00% testowanych aplikacji występowała co najmniej jedna z 16 słabości CWE należących do tej kategorii. Nie jest to zaskakujące, ponieważ rozwój inżynierii oprogramowania prowadzi do tego, że coraz większa część zachowania aplikacji zależy od jej konfiguracji.
* **[A03:2025 - Naruszenia bezpieczeństwa łańcucha dostaw oprogramowania](A03_2025-Software_Supply_Chain_Failures.md)** stanowi rozszerzenie kategorii [A06:2021 - Podatne i przestarzałe komponenty](https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/), obejmujące szerszy zakres przypadków kompromitacji występujących w obrębie poszczególnych elementów lub całego ekosystemu zależności oprogramowania, systemów budowania oprogramowania i infrastruktury dystrybucji. W badaniu społeczności zdecydowaną większością głosów uznano tę kategorię za jeden z najważniejszych problemów. Kategoria obejmuje 5 słabości CWE i jest w ograniczonym stopniu reprezentowana w zgromadzonych danych. Uważamy jednak, że wynika to z trudności związanych z testowaniem, i mamy nadzieję, że metody testowania w tym obszarze zostaną odpowiednio rozwinięte. Kategoria ta charakteryzuje się najmniejszą liczbą wystąpień w danych, ale jednocześnie najwyższymi średnimi ocenami możliwości wykorzystania i wpływu, wynikającymi z danych CVE.
* **[A04:2025 - Błędy kryptograficzne](A04_2025-Cryptographic_Failures.md)** spadła o dwie pozycje w rankingu, z drugiej na czwartą. Przekazane dane wskazują, że średnio w 3,80% aplikacji występuje co najmniej jedna z 32 słabości CWE należących do tej kategorii. Kategoria ta często prowadzi do ujawnienia danych wrażliwych lub kompromitacji systemu.
* **[A05:2025 - Wstrzykiwanie](A05_2025-Injection.md)** spadła o dwie pozycje w rankingu, z trzeciej na piątą, zachowując swoją pozycję względem kategorii Błędy kryptograficzne i Niebezpieczny projekt. Wstrzykiwanie jest jedną z najczęściej testowanych kategorii, z największą liczbą CVE powiązanych z 38 słabościami CWE należącymi do tej kategorii. Wstrzykiwanie obejmuje szereg problemów, od podatności Cross-Site Scripting (duża częstotliwość występowania, mały wpływ) po podatności SQL Injection (mała częstotliwość występowania, duży wpływ).
* **[A06:2025 - Niebezpieczny projekt](A06_2025-Insecure_Design.md)** spadła o dwie pozycje w rankingu, z czwartej na szóstą, ponieważ wyprzedziły ją kategorie Nieprawidłowa konfiguracja zabezpieczeń oraz Naruszenia bezpieczeństwa łańcucha dostaw oprogramowania. Kategoria ta została wprowadzona w 2021 roku. Od tego czasu zaobserwowaliśmy w branży zauważalną poprawę w zakresie modelowania zagrożeń oraz większy nacisk na bezpieczne projektowanie.
* **[A07:2025 - Błędy uwierzytelniania](A07_2025-Authentication_Failures.md)** utrzymuje siódmą pozycję, z niewielką zmianą nazwy (poprzednio „[Błędy identyfikacji i uwierzytelniania](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/)”), aby dokładniej odzwierciedlać zakres 36 słabości CWE należących do tej kategorii. Kategoria ta pozostaje istotna, jednak coraz szersze stosowanie ustandaryzowanych frameworków uwierzytelniania wydaje się korzystnie wpływać na ograniczenie występowania błędów uwierzytelniania.
* **[A08:2025 - Naruszenia integralności oprogramowania lub danych](A08_2025-Software_or_Data_Integrity_Failures.md)** nadal zajmuje ósmą pozycję na liście. Kategoria ta koncentruje się na nieprzestrzeganiu granic zaufania oraz braku weryfikacji integralności oprogramowania, kodu i artefaktów danych na niższym poziomie niż w przypadku kategorii Naruszenia bezpieczeństwa łańcucha dostaw oprogramowania.
* **[A09:2025 - Błędy rejestrowania zdarzeń bezpieczeństwa i alertowania](A09_2025-Security_Logging_and_Alerting_Failures.md)** utrzymuje dziewiątą pozycję. Nazwa tej kategorii została nieznacznie zmieniona (poprzednio „[Błędy rejestrowania i monitorowania zdarzeń bezpieczeństwa](https://owasp.org/Top10/A09_2021-Security_Logging_and_Monitoring_Failures/)”), aby podkreślić znaczenie funkcjonalności alertowania, niezbędnej do podejmowania odpowiednich działań w reakcji na istotne zarejestrowane zdarzenia. Nawet doskonałe rejestrowanie zdarzeń bez alertowania ma minimalną wartość w identyfikowaniu incydentów bezpieczeństwa. Kategoria ta zawsze będzie niedostatecznie reprezentowana w danych i ponownie znalazła się na liście dzięki głosom uczestników badania społeczności.
* **[A10:2025 - Nieprawidłowa obsługa wyjątków i sytuacji błędnych](A10_2025-Mishandling_of_Exceptional_Conditions.md)** jest nową kategorią w edycji z 2025 roku. Kategoria ta obejmuje 24 słabości CWE, koncentrując się na nieprawidłowej obsłudze błędów, błędach logicznych, pozostawaniu w stanie otwartym w przypadku awarii (fail-open) oraz innych powiązanych scenariuszach wynikających z warunków nieprawidłowych, które mogą wystąpić podczas działania systemów.


## Metodologia

Niniejsze wydanie Top Ten nadal opiera się na danych, jednak nie jest bezkrytycznie przez nie sterowane. Utworzyliśmy ranking 12 kategorii na podstawie przekazanych danych, umożliwiając awansowanie lub wyróżnienie dwóch kategorii na podstawie odpowiedzi uzyskanych w badaniu społeczności. Robimy to z fundamentalnego powodu: analizowanie przekazanych danych jest w istocie spojrzeniem w przeszłość. Badacze bezpieczeństwa aplikacji poświęcają czas na identyfikowanie nowych podatności oraz opracowywanie nowych metod testowania. Zintegrowanie tych testów z narzędziami i procesami zajmuje od kilku tygodni do kilku lat. Zanim będziemy w stanie wiarygodnie testować daną słabość na dużą skalę, może upłynąć kilka lat. Istnieją również istotne ryzyka, których być może nigdy nie będziemy w stanie wiarygodnie testować i które w konsekwencji nie znajdą odzwierciedlenia w danych. Aby zrównoważyć tę perspektywę, przeprowadzamy badanie społeczności, w którym pytamy specjalistów bezpośrednio zajmujących się bezpieczeństwem i tworzeniem aplikacji o to, jakie istotne ryzyka dostrzegają, a które mogą być niedostatecznie reprezentowane w danych pochodzących z testów.


## Struktura kategorii

Kilka kategorii uległo zmianie w stosunku do poprzedniego wydania OWASP Top Ten. Poniżej przedstawiono ogólne podsumowanie zmian w kategoriach.

W tej edycji zwróciliśmy się z prośbą o przekazanie danych, nie nakładając ograniczeń dotyczących CWE, jak miało to miejsce w edycji z 2021 roku. Poprosiliśmy o podanie liczby aplikacji przetestowanych w danym roku (począwszy od 2021 roku) oraz liczby aplikacji, w których podczas testowania wykryto co najmniej jedno wystąpienie danej słabości CWE. Taki format pozwala nam określić powszechność występowania poszczególnych słabości CWE w populacji aplikacji. Na potrzeby naszej analizy pomijamy częstotliwość występowania; chociaż może ona być istotna w innych sytuacjach, w tym przypadku jedynie zaciera obraz rzeczywistej powszechności występowania słabości w populacji aplikacji. To, czy w aplikacji występują cztery przypadki danej słabości CWE, czy 4 000 przypadków, nie jest uwzględniane w obliczeniach na potrzeby Top Ten. Ma to szczególne znaczenie, ponieważ osoby przeprowadzające testy manualne zazwyczaj odnotowują podatność tylko raz, niezależnie od liczby jej wystąpień w aplikacji, podczas gdy frameworki do testowania automatycznego traktują każde wystąpienie podatności jako odrębny przypadek. Liczba słabości CWE poddawanych analizie w zbiorze danych wzrosła z około 30 w 2017 roku do niemal 400 w 2021 roku, a w niniejszym wydaniu wynosi 589. W przyszłości planujemy przeprowadzenie dodatkowej analizy danych jako uzupełnienia. Ten znaczący wzrost liczby słabości CWE wymaga zmian w strukturze kategorii.

Poświęciliśmy kilka miesięcy na grupowanie i kategoryzowanie słabości CWE i moglibyśmy kontynuować te prace przez kolejne miesiące. W pewnym momencie musieliśmy jednak je zakończyć. Wśród CWE występują zarówno słabości będące przyczynami źródłowymi, jak i słabości będące objawami. Do pierwszej grupy należą takie słabości jak „Błąd kryptograficzny” i „Nieprawidłowa konfiguracja”, natomiast do drugiej – „Ujawnienie danych wrażliwych” i „Odmowa usługi”. Zdecydowaliśmy się koncentrować na przyczynach źródłowych wszędzie tam, gdzie jest to możliwe, ponieważ takie podejście jest bardziej logiczne z punktu widzenia udzielania wskazówek dotyczących identyfikacji i usuwania podatności. Koncentrowanie się na przyczynach źródłowych zamiast na objawach nie jest nową koncepcją; Top Ten obejmował dotychczas zarówno objawy, jak i przyczyny źródłowe. CWE również obejmuje zarówno objawy, jak i przyczyny źródłowe; obecnie po prostu bardziej świadomie podkreślamy to rozróżnienie. W niniejszym wydaniu na każdą kategorię przypada średnio 25 słabości CWE, przy czym ich liczba wynosi od 5 w kategoriach A03:2025 – Naruszenia bezpieczeństwa łańcucha dostaw oprogramowania oraz A09:2025 – Błędy rejestrowania zdarzeń bezpieczeństwa i alertowania do 40 w kategorii A01:2025 – Niewłaściwa kontrola dostępu. Podjęliśmy decyzję o ograniczeniu maksymalnej liczby słabości CWE w jednej kategorii do 40. Zaktualizowana struktura kategorii zapewnia dodatkowe korzyści szkoleniowe, ponieważ przedsiębiorstwa mogą koncentrować się na słabościach CWE istotnych dla danego języka programowania lub frameworka.

Pytano nas, dlaczego nie zastąpimy Top 10 listą dziesięciu słabości CWE, podobną do MITRE Top 25 Most Dangerous Software Weaknesses. Istnieją dwa główne powody, dla których w poszczególnych kategoriach uwzględniamy wiele słabości CWE. Po pierwsze, nie wszystkie słabości CWE występują we wszystkich językach programowania lub frameworkach. Powoduje to problemy związane z narzędziami oraz programami szkoleniowymi i podnoszenia świadomości, ponieważ część Top Ten może nie mieć zastosowania. Drugim powodem jest istnienie wielu słabości CWE odpowiadających powszechnie występującym podatnościom. Przykładowo istnieje wiele słabości CWE dotyczących ogólnie rozumianego wstrzykiwania, wstrzykiwania poleceń (Command Injection), Cross-Site Scripting, haseł zapisanych na stałe w kodzie, braku walidacji, przepełnienia bufora, przechowywania informacji wrażliwych w postaci jawnej oraz wielu innych problemów. W zależności od organizacji lub osoby przeprowadzającej testy mogą być stosowane różne identyfikatory CWE. Dzięki stosowaniu kategorii obejmujących wiele słabości CWE możemy przyczynić się do podniesienia podstawowego poziomu wiedzy i zwiększenia świadomości różnych rodzajów słabości, które mogą występować pod wspólną nazwą kategorii. W niniejszym wydaniu Top Ten 2025 dziesięć kategorii obejmuje 248 słabości CWE. W momencie publikacji niniejszego wydania [słownik MITRE dostępny do pobrania](https://cwe.mitre.org) zawiera łącznie 968 słabości CWE.


## Jak wykorzystywane są dane do wyboru kategorii

Podobnie jak w przypadku edycji z 2021 roku wykorzystaliśmy dane CVE do oceny *Możliwości wykorzystania* oraz *Wpływu (technicznego)*. Pobraliśmy OWASP Dependency Check i wyodrębniliśmy oceny możliwości wykorzystania oraz wpływu według CVSS, grupując je według odpowiednich CWE powiązanych z CVE. Wymagało to znacznego nakładu pracy i badań, ponieważ wszystkie CVE mają oceny CVSSv2, jednak CVSSv2 zawiera błędy, które CVSSv3 powinien eliminować. Od pewnego momentu wszystkim CVE przypisywana jest również ocena CVSSv3. Ponadto pomiędzy CVSSv2 a CVSSv3 zmieniono zakresy punktacji oraz wzory obliczeniowe.

W CVSSv2 zarówno możliwość wykorzystania, jak i wpływ (techniczny) mogły osiągnąć wartość 10,0, jednak zastosowany wzór ograniczał ich udział odpowiednio do 60% w przypadku możliwości wykorzystania i 40% w przypadku wpływu. W CVSSv3 teoretyczna wartość maksymalna została ograniczona do 6,0 dla możliwości wykorzystania i 4,0 dla wpływu. Po uwzględnieniu wag ocena wpływu w CVSSv3 wzrosła średnio o niemal półtora punktu, natomiast ocena możliwości wykorzystania spadła średnio o niemal pół punktu.

W National Vulnerability Database (NVD) znajduje się około 175 000 rekordów CVE powiązanych z CWE (wzrost ze 125 000 w 2021 roku), wyodrębnionych za pomocą OWASP Dependency Check. Ponadto istnieją 643 unikalne CWE powiązane z CVE (wzrost z 241 w 2021 roku). Spośród niemal 220 000 wyodrębnionych CVE 160 000 miało oceny CVSS v2, 156 000 miało oceny CVSS v3, a 6 000 miało oceny CVSS v4. Wiele CVE ma więcej niż jedną ocenę, dlatego ich łączna liczba przekracza 220 000.

Na potrzeby Top Ten 2025 obliczyliśmy średnie oceny możliwości wykorzystania i wpływu w następujący sposób. Pogrupowaliśmy wszystkie CVE posiadające oceny CVSS według CWE, a następnie obliczyliśmy średnią ważoną ocen możliwości wykorzystania i wpływu, uwzględniając procent populacji posiadającej oceny CVSSv3 oraz pozostałą część populacji posiadającą oceny CVSSv2, aby uzyskać średnią ogólną. Przypisaliśmy te średnie do odpowiednich CWE w zbiorze danych, aby wykorzystać je jako oceny możliwości wykorzystania i wpływu (technicznego), stanowiące drugą połowę równania ryzyka.

Można zapytać, dlaczego nie wykorzystaliśmy CVSS v4.0. Wynika to z faktu, że algorytm punktacji został zasadniczo zmieniony i nie dostarcza już w prosty sposób ocen *Możliwości wykorzystania* ani *Wpływu*, tak jak ma to miejsce w CVSS v2 i CVSSv3. W przyszłych wydaniach Top Ten podejmiemy próbę opracowania sposobu wykorzystania punktacji CVSS v4.0, jednak nie udało nam się znaleźć odpowiedniego rozwiązania w terminie umożliwiającym jego zastosowanie w edycji z 2025 roku.


## Dlaczego przeprowadzamy badanie społeczności

Wyniki zawarte w danych są w dużej mierze ograniczone do tego, co branża jest w stanie testować w sposób zautomatyzowany. Doświadczeni specjaliści ds. bezpieczeństwa aplikacji (AppSec) mogą wskazać problemy, które wykrywają, oraz trendy, które obserwują, a które nie znajdują jeszcze odzwierciedlenia w danych. Opracowanie metodologii testowania określonych rodzajów podatności wymaga czasu, podobnie jak późniejsze zautomatyzowanie tych testów i przeprowadzenie ich na dużej populacji aplikacji. Wszystkie uzyskiwane przez nas wyniki odzwierciedlają przeszłość i mogą nie uwzględniać trendów z ostatniego roku, które nie znajdują odzwierciedlenia w danych.

Dlatego na podstawie danych wybieramy tylko osiem z dziesięciu kategorii, ponieważ dane te są niekompletne. Pozostałe dwie kategorie pochodzą z badania społeczności Top 10. Umożliwia ono specjalistom bezpośrednio zajmującym się bezpieczeństwem aplikacji głosowanie na ryzyka, które uważają za najpoważniejsze, a które mogą nie znajdować odzwierciedlenia w danych (i mogą nigdy nie zostać w nich odzwierciedlone).


## Podziękowania dla podmiotów przekazujących dane

Poniższe organizacje (wraz z kilkoma anonimowymi podmiotami przekazującymi dane) uprzejmie udostępniły dane dotyczące ponad 2,8 miliona aplikacji, umożliwiając stworzenie największego i najbardziej kompleksowego zbioru danych dotyczących bezpieczeństwa aplikacji. Bez Was nie byłoby to możliwe.

* Accenture (Prague)
* Anonymous (multiple)
* Bugcrowd
* Contrast Security
* CryptoNet Labs
* Intuitor SoftTech Services
* Orca Security
* Probely
* Semgrep
* Sonar
* usd AG
* Veracode
* Wallarm

## Główni autorzy
* Andrew van der Stock - X: [@vanderaj](https://x.com/vanderaj)
* Brian Glas - X: [@infosecdad](https://x.com/infosecdad)
* Neil Smithline - X: [@appsecneil](https://x.com/appsecneil)
* Tanya Janca - X: [@shehackspurple](https://x.com/shehackspurple)
* Torsten Gigler - Mastodon: [@torsten_gigler@infosec.exchange](https://infosec.exchange/@torsten_gigler)

## Zgłaszanie problemów (Issue) i propozycji zmian (Pull Request)

Prosimy o zgłaszanie wszelkich poprawek lub problemów:

### Odnośniki do projektu:
* [Strona główna](https://owasp.org/www-project-top-ten/)
* [Repozytorium GitHub](https://github.com/OWASP/Top10)
