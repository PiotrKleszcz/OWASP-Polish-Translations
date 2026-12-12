# Kolejne kroki

Z założenia OWASP Top 10 ogranicza się do dziesięciu najistotniejszych ryzyk. W każdej edycji OWASP Top 10 występują ryzyka znajdujące się „na granicy zakwalifikowania”, których uwzględnienie jest szczegółowo rozważane, lecz ostatecznie nie trafiają one do zestawienia. Pozostałe ryzyka charakteryzowały się większą powszechnością występowania i większym wpływem.

Identyfikacja i usuwanie poniższych trzech problemów są zdecydowanie warte wysiłku ze strony organizacji dążących do osiągnięcia dojrzałego programu bezpieczeństwa aplikacji, firm konsultingowych zajmujących się bezpieczeństwem oraz dostawców narzędzi, którzy chcą rozszerzyć zakres pokrycia oferowanych rozwiązań.


## X01:2025 Brak odporności aplikacji { #x012025-lack-of-application-resilience }

### Informacje ogólne.

Jest to zmieniona nazwa kategorii Denial of Service (odmowa usługi) z 2021 roku. Nazwę zmieniono, ponieważ opisywała ona objaw, a nie przyczynę źródłową. Kategoria ta koncentruje się na CWE opisujących nieprawidłowości związane z problemami dotyczącymi odporności. Punktacja tej kategorii była bardzo zbliżona do punktacji kategorii A10:2025 – Nieprawidłowa obsługa wyjątków i sytuacji błędnych. Do istotnych CWE należą: *CWE-400 Niekontrolowane zużycie zasobów, CWE-409 Nieprawidłowa obsługa danych o wysokim stopniu kompresji (amplifikacja danych), CWE-674 Niekontrolowana rekurencja* oraz *CWE-835 Pętla z nieosiągalnym warunkiem zakończenia („pętla nieskończona”).*


### Tabela punktacji.


<table>
  <tr>
   <td>Powiązane CWE
   </td>
   <td>Maks. wskaźnik występowania
   </td>
   <td>Śr. wskaźnik występowania
   </td>
   <td>Maks. pokrycie testami
   </td>
   <td>Śr. pokrycie testami
   </td>
   <td>Śr. ważona ocena możliwości wykorzystania
   </td>
   <td>Śr. ważona ocena wpływu
   </td>
   <td>Łączna liczba wystąpień
   </td>
   <td>Łączna liczba CVE
   </td>
  </tr>
  <tr>
   <td>16
   </td>
   <td>20,05%
   </td>
   <td>4,55%
   </td>
   <td>86,01%
   </td>
   <td>41,47%
   </td>
   <td>7,92
   </td>
   <td>3,49
   </td>
   <td>865 066
   </td>
   <td>4 423
   </td>
  </tr>
</table>



### Opis.

Kategoria ta reprezentuje systemową słabość w sposobie reagowania aplikacji na obciążenia, awarie i przypadki brzegowe, wskutek której aplikacja nie jest w stanie przywrócić prawidłowego działania po awarii. Gdy aplikacja nie obsługuje w kontrolowany sposób nieoczekiwanych warunków, ograniczeń zasobów i innych niekorzystnych zdarzeń, nie jest w stanie ich przetrwać lub przywrócić po nich prawidłowego działania, może to łatwo prowadzić do problemów z dostępnością (najczęściej), ale również do uszkodzenia danych, ujawnienia danych wrażliwych, awarii kaskadowych lub obejścia mechanizmów bezpieczeństwa.

Ponadto [X02:2025 Błędy zarządzania pamięcią](#x022025-memory-management-failures) mogą również prowadzić do awarii aplikacji, a nawet całego systemu.

### Jak zapobiegać

Aby zapobiegać tego rodzaju podatnościom, należy projektować systemy z uwzględnieniem możliwości wystąpienia awarii oraz przywracania prawidłowego działania.

* Wprowadź ograniczenia, limity przydziału zasobów oraz mechanizmy przełączania awaryjnego (failover), zwracając szczególną uwagę na operacje zużywające najwięcej zasobów
* Zidentyfikuj strony intensywnie wykorzystujące zasoby i odpowiednio wcześniej zaplanuj działania: ogranicz powierzchnię ataku, w szczególności nie udostępniając nieznanym lub niezaufanym użytkownikom zbędnych „gadżetów” i funkcji wymagających znacznych zasobów (np. CPU, pamięci)
* Przeprowadzaj rygorystyczną walidację danych wejściowych z wykorzystaniem list dozwolonych wartości i ograniczeń rozmiaru, a następnie przeprowadzaj dokładne testy
* Ograniczaj rozmiary odpowiedzi i nigdy nie przesyłaj nieprzetworzonych odpowiedzi z powrotem do klienta (przetwarzaj je po stronie serwera)
* Domyślnie stosuj bezpieczny, zamknięty stan (nigdy otwarty), domyślnie odmawiaj dostępu i wycofuj operacje w przypadku wystąpienia błędu
* Unikaj blokujących wywołań synchronicznych w wątkach obsługujących żądania (stosuj wywołania asynchroniczne lub nieblokujące, limity czasu, ograniczenia współbieżności itp.)
* Dokładnie testuj funkcjonalność obsługi błędów
* Implementuj wzorce odporności, takie jak circuit breaker, bulkhead, logika ponawiania prób oraz kontrolowana degradacja funkcjonalności (graceful degradation)
* Przeprowadzaj testy wydajnościowe i obciążeniowe; stosuj również inżynierię chaosu (chaos engineering), jeżeli Twój apetyt na ryzyko na to pozwala
* Wdrażaj redundancję i projektuj architekturę z jej uwzględnieniem tam, gdzie jest to uzasadnione i możliwe pod względem finansowym
* Wdrażaj monitorowanie, obserwowalność i alertowanie
* Filtruj nieprawidłowe adresy źródłowe zgodnie z RFC 2267
* Blokuj znane botnety na podstawie odcisków cyfrowych, adresów IP lub dynamicznie na podstawie ich zachowania
* Proof-of-Work (dowód wykonania pracy): inicjuj operacje zużywające zasoby po stronie *atakujących*, które nie mają znaczącego wpływu na zwykłych użytkowników, lecz wpływają na boty próbujące wysyłać ogromną liczbę żądań. Zwiększaj trudność Proof-of-Work, jeżeli ogólne obciążenie systemu wzrasta, szczególnie w przypadku systemów mniej godnych zaufania lub wykazujących cechy botów
* Ograniczaj czas trwania sesji po stronie serwera na podstawie okresu nieaktywności oraz bezwzględnego limitu czasu trwania sesji
* Ograniczaj przechowywanie informacji powiązanych z sesją


### Przykładowe scenariusze ataków.

**Scenariusz nr 1:** Atakujący celowo zużywają zasoby aplikacji w celu wywołania awarii w systemie, prowadząc do odmowy usługi. Może to obejmować wyczerpanie pamięci, zapełnienie przestrzeni dyskowej, pełne wykorzystanie zasobów CPU lub otwieranie nieograniczonej liczby połączeń.

**Scenariusz nr 2:** Fuzzing danych wejściowych prowadzący do uzyskania specjalnie spreparowanych odpowiedzi, które zakłócają logikę biznesową aplikacji.

**Scenariusz nr 3:** Atakujący koncentrują się na zależnościach aplikacji, powodując niedostępność API lub innych usług zewnętrznych, wskutek czego aplikacja nie jest w stanie kontynuować działania.


### Źródła.

* [OWASP Cheat Sheet: Denial of Service](https://cheatsheetseries.owasp.org/cheatsheets/Denial_of_Service_Cheat_Sheet.html)
* [OWASP MASVS-RESILIENCE](https://mas.owasp.org/MASVS/11-MASVS-RESILIENCE/)
* [ASP.NET Core Best Practices (Microsoft)](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/best-practices?view=aspnetcore-9.0)
* [Resilience in Microservices: Bulkhead vs Circuit Breaker (Parser)](https://medium.com/@parserdigital/resilience-in-microservices-bulkhead-vs-circuit-breaker-54364c1f9d53)
* [Bulkhead Pattern (Geeks for Geeks)](https://www.geeksforgeeks.org/system-design/bulkhead-pattern/)
* [NIST Cybersecurity Framework (CSF)](https://www.nist.gov/cyberframework)
* [Avoid Blocking Calls: Go Async in Java (Devlane)](https://www.devlane.com/blog/avoid-blocking-calls-go-async-in-java)

### Lista powiązanych CWE
* [CWE-73  Zewnętrzna kontrola nazwy pliku lub ścieżki](https://cwe.mitre.org/data/definitions/73.html)
* [CWE-183 Zbyt liberalna lista dozwolonych danych wejściowych](https://cwe.mitre.org/data/definitions/183.html)
* [CWE-256 Przechowywanie hasła w postaci jawnej](https://cwe.mitre.org/data/definitions/256.html)
* [CWE-266 Nieprawidłowe przypisywanie uprawnień](https://cwe.mitre.org/data/definitions/266.html)
* [CWE-269 Nieprawidłowe zarządzanie uprawnieniami](https://cwe.mitre.org/data/definitions/269.html)
* [CWE-286 Nieprawidłowe zarządzanie użytkownikami](https://cwe.mitre.org/data/definitions/286.html)
* [CWE-311 Brak szyfrowania danych wrażliwych](https://cwe.mitre.org/data/definitions/311.html)
* [CWE-312 Przechowywanie informacji wrażliwych w postaci jawnej](https://cwe.mitre.org/data/definitions/312.html)
* [CWE-313 Przechowywanie danych w postaci jawnej w pliku lub na dysku](https://cwe.mitre.org/data/definitions/313.html)
* [CWE-316 Przechowywanie informacji wrażliwych w postaci jawnej w pamięci](https://cwe.mitre.org/data/definitions/316.html)
* [CWE-362 Współbieżne wykonywanie operacji wykorzystujących współdzielony zasób z nieprawidłową synchronizacją („Race Condition”)](https://cwe.mitre.org/data/definitions/362.html)
* [CWE-382 Nieprawidłowe praktyki J2EE: wykorzystanie System.exit()](https://cwe.mitre.org/data/definitions/382.html)
* [CWE-419 Niezabezpieczony kanał podstawowy](https://cwe.mitre.org/data/definitions/419.html)
* [CWE-434 Nieograniczone przesyłanie pliku niebezpiecznego typu](https://cwe.mitre.org/data/definitions/434.html)
* [CWE-436 Konflikt interpretacji](https://cwe.mitre.org/data/definitions/436.html)
* [CWE-444 Niespójna interpretacja żądań HTTP („HTTP Request/Response Smuggling”)](https://cwe.mitre.org/data/definitions/444.html)
* [CWE-451 Nieprawidłowe przedstawianie krytycznych informacji w interfejsie użytkownika (UI)](https://cwe.mitre.org/data/definitions/451.html)
* [CWE-454 Zewnętrzna inicjalizacja zaufanych zmiennych lub magazynów danych](https://cwe.mitre.org/data/definitions/454.html)
* [CWE-472 Zewnętrzna kontrola parametru webowego uznawanego za niezmienny](https://cwe.mitre.org/data/definitions/472.html)
* [CWE-501 Naruszenie granicy zaufania](https://cwe.mitre.org/data/definitions/501.html)
* [CWE-522 Niewystarczająco chronione poświadczenia](https://cwe.mitre.org/data/definitions/522.html)
* [CWE-525 Wykorzystywanie pamięci podręcznej przeglądarki internetowej zawierającej informacje wrażliwe](https://cwe.mitre.org/data/definitions/525.html)
* [CWE-539 Wykorzystywanie trwałych plików cookie zawierających informacje wrażliwe](https://cwe.mitre.org/data/definitions/539.html)
* [CWE-598 Wykorzystywanie metody żądania GET z ciągami zapytań zawierającymi informacje wrażliwe](https://cwe.mitre.org/data/definitions/598.html)
* [CWE-602 Egzekwowanie mechanizmów bezpieczeństwa serwera po stronie klienta](https://cwe.mitre.org/data/definitions/602.html)
* [CWE-628 Wywołanie funkcji z nieprawidłowo określonymi argumentami](https://cwe.mitre.org/data/definitions/628.html)
* [CWE-642 Zewnętrzna kontrola krytycznych danych stanu](https://cwe.mitre.org/data/definitions/642.html)
* [CWE-646 Poleganie na nazwie lub rozszerzeniu pliku dostarczonego z zewnątrz](https://cwe.mitre.org/data/definitions/646.html)
* [CWE-653 Nieprawidłowa izolacja ogólna lub izolacja komponentów](https://cwe.mitre.org/data/definitions/653.html)
* [CWE-656 Poleganie na bezpieczeństwie przez ukrywanie](https://cwe.mitre.org/data/definitions/656.html)
* [CWE-657 Naruszenie zasad bezpiecznego projektowania](https://cwe.mitre.org/data/definitions/657.html)
* [CWE-676 Wykorzystywanie potencjalnie niebezpiecznej funkcji](https://cwe.mitre.org/data/definitions/676.html)
* [CWE-693 Awaria mechanizmu ochronnego](https://cwe.mitre.org/data/definitions/693.html)
* [CWE-799 Nieprawidłowa kontrola częstotliwości interakcji](https://cwe.mitre.org/data/definitions/799.html)
* [CWE-807 Poleganie na niezaufanych danych wejściowych podczas podejmowania decyzji dotyczącej bezpieczeństwa](https://cwe.mitre.org/data/definitions/807.html)
* [CWE-841 Nieprawidłowe egzekwowanie przebiegu procesu](https://cwe.mitre.org/data/definitions/841.html)
* [CWE-1021 Nieprawidłowe ograniczanie renderowanych warstw lub ramek interfejsu użytkownika](https://cwe.mitre.org/data/definitions/1021.html)
* [CWE-1022 Wykorzystywanie odnośnika webowego do niezaufanego celu z dostępem do window.opener](https://cwe.mitre.org/data/definitions/1022.html)
* [CWE-1125 Nadmierna powierzchnia ataku](https://cwe.mitre.org/data/definitions/1125.html)


## X02:2025 Błędy zarządzania pamięcią { #x022025-memory-management-failures }

### Informacje ogólne.

Języki takie jak Java, C#, JavaScript/TypeScript (node.js), Go oraz „bezpieczny” Rust zapewniają bezpieczeństwo pamięci. Problemy związane z zarządzaniem pamięcią występują zazwyczaj w językach niezapewniających bezpieczeństwa pamięci, takich jak C i C++. Kategoria ta uzyskała najniższą punktację w badaniu społeczności oraz niską punktację na podstawie danych, pomimo zajmowania trzeciego miejsca pod względem liczby powiązanych CVE. Uważamy, że wynika to z przewagi aplikacji webowych nad bardziej tradycyjnymi aplikacjami desktopowymi. Podatności związane z zarządzaniem pamięcią często uzyskują najwyższe oceny CVSS.


### Tabela punktacji.


<table>
  <tr>
   <td>Powiązane CWE
   </td>
   <td>Maks. wskaźnik występowania
   </td>
   <td>Śr. wskaźnik występowania
   </td>
   <td>Maks. pokrycie testami
   </td>
   <td>Śr. pokrycie testami
   </td>
   <td>Śr. ważona ocena możliwości wykorzystania
   </td>
   <td>Śr. ważona ocena wpływu
   </td>
   <td>Łączna liczba wystąpień
   </td>
   <td>Łączna liczba CVE
   </td>
  </tr>
  <tr>
   <td>24
   </td>
   <td>2,96%
   </td>
   <td>1,13%
   </td>
   <td>55,62%
   </td>
   <td>28,45%
   </td>
   <td>6,75
   </td>
   <td>4,82
   </td>
   <td>220 414
   </td>
   <td>30 978
   </td>
  </tr>
</table>



### Opis.

Gdy aplikacja musi samodzielnie zarządzać pamięcią, bardzo łatwo jest popełnić błędy. Języki zapewniające bezpieczeństwo pamięci są wykorzystywane coraz częściej, jednak na całym świecie nadal eksploatowanych jest wiele systemów starszej generacji. Powstają również nowe systemy niskopoziomowe wymagające wykorzystania języków niezapewniających bezpieczeństwa pamięci oraz aplikacje webowe współpracujące z komputerami mainframe, urządzeniami IoT, oprogramowaniem układowym i innymi systemami, które mogą być zmuszone do samodzielnego zarządzania pamięcią. Reprezentatywnymi CWE są *CWE-120 Kopiowanie do bufora bez sprawdzania rozmiaru danych wejściowych („klasyczne przepełnienie bufora”)* oraz *CWE-121 Przepełnienie bufora na stosie*.

Błędy zarządzania pamięcią mogą wystąpić, gdy:

* Nie przydzielasz wystarczającej ilości pamięci dla zmiennej
* Nie przeprowadzasz walidacji danych wejściowych, powodując przepełnienie sterty, stosu lub bufora
* Przechowujesz wartość danych przekraczającą zakres wartości, które może pomieścić typ zmiennej
* Próbujesz korzystać z nieprzydzielonej pamięci lub przestrzeni adresowych
* Popełniasz błędy typu off-by-one (liczenie od 1 zamiast od zera)
* Próbujesz uzyskać dostęp do obiektu po zwolnieniu zajmowanej przez niego pamięci
* Korzystasz z niezainicjalizowanych zmiennych
* Powodujesz wycieki pamięci lub w inny sposób wskutek błędu wyczerpujesz całą dostępną pamięć, aż do wystąpienia awarii aplikacji

Błędy zarządzania pamięcią mogą prowadzić do awarii aplikacji, a nawet całego systemu, zob. również [X01:2025 Brak odporności aplikacji](#x012025-lack-of-application-resilience)


### Jak zapobiegać.

Najlepszym sposobem zapobiegania błędom zarządzania pamięcią jest stosowanie języka zapewniającego bezpieczeństwo pamięci. Przykładami są Rust, Java, Go, C#, Python, Swift, Kotlin, JavaScript itp. Podczas tworzenia nowych aplikacji dołóż wszelkich starań, aby przekonać swoją organizację, że warto podjąć wysiłek związany z nauką języka zapewniającego bezpieczeństwo pamięci i przejściem na jego stosowanie. W przypadku przeprowadzania pełnej refaktoryzacji dąż do ponownego napisania oprogramowania w języku zapewniającym bezpieczeństwo pamięci, jeżeli jest to możliwe i wykonalne.

Jeżeli nie możesz korzystać z języka zapewniającego bezpieczeństwo pamięci, wykonaj następujące działania:

* Włącz następujące mechanizmy serwera utrudniające wykorzystywanie błędów zarządzania pamięcią: randomizację układu przestrzeni adresowej (ASLR), ochronę przed wykonywaniem danych (DEP) oraz ochronę przed nadpisaniem mechanizmu strukturalnej obsługi wyjątków (SEHOP).
* Monitoruj aplikację pod kątem wycieków pamięci.
* Bardzo dokładnie przeprowadzaj walidację wszystkich danych wejściowych przekazywanych do systemu i odrzucaj wszystkie dane wejściowe, które nie spełniają oczekiwań.
* Przeanalizuj wykorzystywany język programowania i sporządź listę niebezpiecznych oraz bezpieczniejszych funkcji, a następnie udostępnij tę listę całemu zespołowi. Jeżeli jest to możliwe, uwzględnij ją w wytycznych lub standardzie tworzenia bezpiecznego kodu. Na przykład w języku C preferuj strncpy() zamiast strcpy() oraz strncat() zamiast strcat().
* Jeżeli wykorzystywany język lub framework oferuje biblioteki zapewniające bezpieczeństwo pamięci, korzystaj z nich. Na przykład: Safestringlib lub SafeStr.
* W miarę możliwości korzystaj z zarządzanych buforów i ciągów znaków zamiast bezpośredniego operowania na tablicach i wskaźnikach.
* Weź udział w szkoleniu z tworzenia bezpiecznego kodu, koncentrującym się na problemach związanych z pamięcią lub wybranym przez Ciebie języku programowania, bądź na obu tych zagadnieniach. Poinformuj prowadzącego szkolenie, że szczególnie interesują Cię błędy zarządzania pamięcią.
* Przeprowadzaj przeglądy kodu lub analizy statyczne, bądź stosuj obie te metody.
* Korzystaj z narzędzi kompilatora wspomagających zarządzanie pamięcią, takich jak StackShield, StackGuard i Libsafe.
* Przeprowadzaj fuzzing wszystkich danych wejściowych przekazywanych do systemu.
* Jeżeli zlecasz przeprowadzenie testów penetracyjnych, poinformuj osobę przeprowadzającą testy, że szczególnie istotne są dla Ciebie błędy zarządzania pamięcią i że powinna zwrócić na nie szczególną uwagę podczas testowania.
*  Usuń wszystkie błędy *i* ostrzeżenia kompilatora. Nie ignoruj ostrzeżeń tylko dlatego, że program się kompiluje.
* Upewnij się, że infrastruktura bazowa jest regularnie aktualizowana za pomocą poprawek, skanowana i utwardzana.
* Monitoruj infrastrukturę bazową, zwracając szczególną uwagę na potencjalne podatności związane z pamięcią oraz inne awarie.
* Rozważ stosowanie [wartości kontrolnych (canaries)](https://en.wikipedia.org/wiki/Buffer_overflow_protection#Canaries) w celu ochrony stosu adresów przed atakami wykorzystującymi przepełnienie.

### Przykładowe scenariusze ataków.

**Scenariusz nr 1:** Przepełnienie bufora jest najbardziej znaną podatnością związaną z pamięcią. Jest to sytuacja, w której atakujący przekazuje do pola więcej informacji, niż może ono przyjąć, powodując przepełnienie bufora utworzonego dla powiązanej zmiennej. W przypadku skutecznego ataku nadmiarowe znaki nadpisują wskaźnik stosu, umożliwiając atakującemu umieszczenie złośliwych instrukcji w programie.

**Scenariusz nr 2:** Use-After-Free (UAF) występuje na tyle często, że jest stosunkowo częstym przedmiotem zgłoszeń dotyczących przeglądarek w programach bug bounty. Wyobraź sobie przeglądarkę internetową przetwarzającą kod JavaScript, który manipuluje elementami DOM. Atakujący przygotowuje specjalnie spreparowany ładunek JavaScript, który tworzy obiekt (np. element DOM) i uzyskuje odwołania do niego. Poprzez odpowiednie manipulacje powoduje zwolnienie przez przeglądarkę pamięci zajmowanej przez obiekt, przy jednoczesnym zachowaniu wiszącego wskaźnika (dangling pointer) do tego obiektu. Zanim przeglądarka rozpozna, że pamięć została zwolniona, atakujący przydziela nowy obiekt zajmujący *tę samą* przestrzeń pamięci. Gdy przeglądarka próbuje wykorzystać pierwotny wskaźnik, wskazuje on teraz na dane kontrolowane przez atakującego. Jeżeli wskaźnik ten wskazywał na tablicę funkcji wirtualnych, atakujący może przekierować wykonywanie kodu do swojego ładunku.

**Scenariusz nr 3:** Usługa sieciowa przyjmuje dane wejściowe użytkownika, nie przeprowadza ich prawidłowej walidacji ani sanityzacji, a następnie przekazuje je bezpośrednio do funkcji rejestrowania zdarzeń. Dane wejściowe użytkownika są przekazywane do funkcji rejestrowania zdarzeń w postaci syslog(user_input) zamiast syslog("%s", user_input), przez co format nie zostaje określony. Atakujący przesyła złośliwe ładunki zawierające specyfikatory formatu, takie jak %x, w celu odczytania pamięci stosu (ujawnienie danych wrażliwych) lub %n w celu zapisywania danych pod adresami pamięci. Poprzez łączenie wielu specyfikatorów formatu atakujący mogą odtworzyć układ stosu, zlokalizować istotne adresy, a następnie je nadpisać. Jest to podatność typu Format String (niekontrolowany ciąg formatujący).

Uwaga: współczesne przeglądarki wykorzystują wiele warstw mechanizmów ochronnych zabezpieczających przed takimi atakami, w tym [izolację przeglądarki w środowisku sandbox (browser sandboxing)](https://www.geeksforgeeks.org/ethical-hacking/what-is-browser-sandboxing/#types-of-browser-sandboxing), ASLR, DEP/NX, RELRO oraz PIE. Przeprowadzenie ataku na przeglądarkę wykorzystującego błędy zarządzania pamięcią nie jest proste.

### Źródła.

* [Strony społeczności OWASP: Wyciek pamięci,](https://owasp.org/www-community/vulnerabilities/Memory_leak) [Podwójne zwolnienie pamięci,](https://owasp.org/www-community/vulnerabilities/Doubly_freeing_memory) [oraz przepełnienie bufora](https://owasp.org/www-community/vulnerabilities/Buffer_Overflow)
* [Awesome Fuzzing: lista zasobów dotyczących fuzzingu](https://github.com/secfigo/Awesome-Fuzzing)
* [Project Zero Blog](https://googleprojectzero.blogspot.com)
* [Microsoft MSRC Blog](https://www.microsoft.com/en-us/msrc/blog)

### Lista powiązanych CWE
* [CWE-14 Usuwanie przez kompilator kodu służącego do czyszczenia buforów](https://cwe.mitre.org/data/definitions/14.html)
* [CWE-119 Nieprawidłowe ograniczanie operacji do granic bufora pamięci](https://cwe.mitre.org/data/definitions/119.html)
* [CWE-120 Kopiowanie do bufora bez sprawdzania rozmiaru danych wejściowych („klasyczne przepełnienie bufora”)](https://cwe.mitre.org/data/definitions/120.html)
* [CWE-121 Przepełnienie bufora na stosie](https://cwe.mitre.org/data/definitions/121.html)
* [CWE-122 Przepełnienie bufora na stercie](https://cwe.mitre.org/data/definitions/122.html)
* [CWE-124 Zapis przed początkiem bufora („Buffer Underflow”)](https://cwe.mitre.org/data/definitions/124.html)
* [CWE-125 Odczyt poza granicami pamięci](https://cwe.mitre.org/data/definitions/125.html)
* [CWE-126 Odczyt poza końcem bufora](https://cwe.mitre.org/data/definitions/126.html)
* [CWE-190 Przepełnienie typu całkowitego lub zawinięcie wartości](https://cwe.mitre.org/data/definitions/190.html)
* [CWE-191 Niedomiar typu całkowitego (zawinięcie wartości)](https://cwe.mitre.org/data/definitions/191.html)
* [CWE-196 Błąd konwersji z typu bez znaku na typ ze znakiem](https://cwe.mitre.org/data/definitions/196.html)
* [CWE-367 Race Condition pomiędzy momentem sprawdzenia a momentem użycia (TOCTOU)](https://cwe.mitre.org/data/definitions/367.html)
* [CWE-415 Podwójne zwolnienie pamięci](https://cwe.mitre.org/data/definitions/415.html)
* [CWE-416 Użycie pamięci po jej zwolnieniu](https://cwe.mitre.org/data/definitions/416.html)
* [CWE-457 Użycie niezainicjalizowanej zmiennej](https://cwe.mitre.org/data/definitions/457.html)
* [CWE-459 Niekompletne czynności porządkowe](https://cwe.mitre.org/data/definitions/459.html)
* [CWE-467 Użycie sizeof() na typie wskaźnikowym](https://cwe.mitre.org/data/definitions/467.html)
* [CWE-787 Zapis poza granicami pamięci](https://cwe.mitre.org/data/definitions/787.html)
* [CWE-788 Dostęp do obszaru pamięci poza końcem bufora](https://cwe.mitre.org/data/definitions/788.html)
* [CWE-824 Dostęp do niezainicjalizowanego wskaźnika](https://cwe.mitre.org/data/definitions/824.html)



## X03:2025 Nieuzasadnione zaufanie do kodu generowanego przez AI („Vibe Coding”)

### Informacje ogólne.

Obecnie cały świat mówi o sztucznej inteligencji (AI) i korzysta z niej, dotyczy to również programistów. Chociaż obecnie nie istnieją CVE ani CWE związane z kodem generowanym przez AI, powszechnie wiadomo i udokumentowano, że kod generowany przez AI często zawiera więcej podatności niż kod napisany przez ludzi.


### Opis.

Obserwujemy zmiany w praktykach tworzenia oprogramowania, które obejmują nie tylko kod tworzony przy wsparciu AI, ale również kod tworzony i zatwierdzany w repozytorium niemal całkowicie bez nadzoru człowieka (często określane jako vibe coding). Podobnie jak bezrefleksyjne kopiowanie fragmentów kodu z blogów lub witryn internetowych nigdy nie było dobrym pomysłem, w tym przypadku problem jest jeszcze bardziej nasilony. Dobre, bezpieczne fragmenty kodu były i nadal są rzadkością, a ze względu na ograniczenia systemowe AI może statystycznie pomijać je podczas generowania kodu.


### Jak zapobiegać.

Zachęcamy wszystkie osoby tworzące kod do uwzględnienia poniższych zaleceń podczas korzystania z AI:

* Powinieneś być w stanie przeczytać i w pełni zrozumieć cały przekazywany przez siebie kod, nawet jeżeli został napisany przez AI lub skopiowany z forum internetowego. Ponosisz odpowiedzialność za cały kod, który zatwierdzasz w repozytorium.
* Powinieneś dokładnie przeglądać cały kod tworzony przy wsparciu AI pod kątem podatności, najlepiej zarówno samodzielnie, jak i za pomocą przeznaczonych do tego narzędzi bezpieczeństwa (takich jak analiza statyczna). Rozważ stosowanie klasycznych technik przeglądu kodu, opisanych w [OWASP Cheat Sheet Series: Secure Code Review](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html).
* W idealnym przypadku twórz własny kod, pozwól AI proponować ulepszenia, sprawdzaj kod wygenerowany przez AI i pozwól AI wprowadzać poprawki, aż uzyskasz zadowalający rezultat.
* Rozważ wykorzystanie serwera generowania wspomaganego wyszukiwaniem informacji (Retrieval Augmented Generation, RAG), zawierającego samodzielnie zgromadzone i zweryfikowane przykłady bezpiecznego kodu oraz dokumentację, taką jak obowiązujące w Twojej organizacji wytyczne, standardy lub polityki tworzenia bezpiecznego kodu. Skonfiguruj serwer RAG tak, aby egzekwował przestrzeganie tych polityk lub standardów.
* Rozważ zakup narzędzi implementujących mechanizmy ochronne (guardrails) w zakresie prywatności i bezpieczeństwa, przeznaczonych do współpracy z wybranymi rozwiązaniami AI.
* Rozważ zakup prywatnego rozwiązania AI, najlepiej na podstawie umowy (obejmującej również postanowienia dotyczące prywatności), która zapewnia, że AI nie będzie trenowana na danych, zapytaniach, kodzie ani żadnych innych informacjach wrażliwych Twojej organizacji.
* Rozważ wdrożenie serwera Model Context Protocol (MCP) pomiędzy środowiskiem IDE a AI, a następnie skonfiguruj go tak, aby wymuszał korzystanie z wybranych narzędzi bezpieczeństwa.
* Wdróż polityki i procesy w ramach cyklu życia tworzenia systemów (SDLC), informujące programistów (oraz wszystkich pracowników) o tym, w jaki sposób powinni i nie powinni korzystać z AI w Twojej organizacji.
* Opracuj listę dobrych i skutecznych poleceń (prompts), uwzględniających najlepsze praktyki bezpieczeństwa IT. W idealnym przypadku powinny one również uwzględniać wewnętrzne wytyczne dotyczące tworzenia bezpiecznego kodu. Programiści mogą wykorzystywać te polecenia jako punkt wyjścia podczas tworzenia swoich programów.
* AI prawdopodobnie stanie się częścią każdej fazy cyklu życia tworzenia systemów, w której należy uwzględnić zarówno skuteczne, jak i bezpieczne jej wykorzystywanie. Korzystaj z niej rozważnie.
* W rzeczywistości **<u>nie</u>** zaleca się stosowania vibe coding do tworzenia złożonych funkcji, programów krytycznych dla działalności biznesowej ani programów wykorzystywanych przez długi czas.
* Wdróż techniczne mechanizmy weryfikacji i zabezpieczenia przeciwdziałające wykorzystywaniu nieautoryzowanych rozwiązań AI (Shadow AI).
* Szkol programistów w zakresie obowiązujących polityk, bezpiecznego korzystania z AI oraz najlepszych praktyk wykorzystywania AI podczas tworzenia oprogramowania.


### Źródła.

* [OWASP Cheat Sheet: Secure Code Review](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html)


### Lista powiązanych CWE
-brak-
