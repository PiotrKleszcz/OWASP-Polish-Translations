# A02:2025 Nieprawidłowa konfiguracja zabezpieczeń ![icon](../assets/TOP_10_Icons_Final_Security_Misconfiguration.png){: style="height:80px;width:80px" align="right"}


## Informacje ogólne.

Kategoria ta awansowała z piątej pozycji w poprzednim wydaniu. W 100% przetestowanych aplikacji wykryto nieprawidłowości w konfiguracji, przy średnim wskaźniku występowania wynoszącym 3,00% i ponad 719 000 wystąpień podatności odpowiadających CWE (Common Weakness Enumeration) przypisanym do tej kategorii ryzyka. Wraz z rosnącą popularnością oprogramowania oferującego szerokie możliwości konfiguracji awans tej kategorii nie jest zaskoczeniem. Na szczególną uwagę zasługują *CWE-16 Konfiguracja* oraz *CWE-611 Nieprawidłowe ograniczenie odwołań do zewnętrznych encji XML (XXE)*.


## Tabela punktacji.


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
   <td>27,70%
   </td>
   <td>3,00%
   </td>
   <td>100,00%
   </td>
   <td>52,35%
   </td>
   <td>7,96
   </td>
   <td>3,97
   </td>
   <td>719 084
   </td>
   <td>1 375
   </td>
  </tr>
</table>



## Opis.

Nieprawidłowa konfiguracja zabezpieczeń występuje wtedy, gdy system, aplikacja lub usługa chmurowa są skonfigurowane w sposób niewłaściwy z punktu widzenia bezpieczeństwa, co prowadzi do powstawania podatności.

Aplikacja może być podatna, jeżeli:



* W dowolnej części stosu aplikacji brakuje odpowiedniego utwardzania zabezpieczeń lub uprawnienia w usługach chmurowych są nieprawidłowo skonfigurowane.
* Zbędne funkcje lub komponenty są włączone bądź zainstalowane (np. niepotrzebne porty, usługi, strony, konta, frameworki testowe lub uprawnienia).
* Domyślne konta pozostają aktywne, a ich hasła nie zostały zmienione.
* Brakuje centralnej konfiguracji umożliwiającej przechwytywanie zbyt szczegółowych komunikatów o błędach. Mechanizmy obsługi błędów ujawniają użytkownikom ślady stosu lub inne komunikaty o błędach zawierające nadmierną ilość informacji.
* W zaktualizowanych systemach najnowsze funkcje bezpieczeństwa są wyłączone lub nie zostały bezpiecznie skonfigurowane.
* Nadawanie nadmiernego priorytetu kompatybilności wstecznej prowadzi do niebezpiecznej konfiguracji.
* Ustawienia bezpieczeństwa serwerów aplikacyjnych, frameworków aplikacyjnych (np. Struts, Spring, ASP.NET), bibliotek, baz danych itp. nie mają bezpiecznych wartości.
* Serwer nie przesyła nagłówków bezpieczeństwa lub dyrektyw albo ich wartości nie zapewniają odpowiedniego bezpieczeństwa.

Bez skoordynowanego, powtarzalnego procesu utwardzania konfiguracji zabezpieczeń aplikacji systemy są narażone na większe ryzyko.


## Jak zapobiegać.

Należy wdrożyć bezpieczne procesy instalacji, obejmujące:



* Powtarzalny proces utwardzania, umożliwiający szybkie i łatwe wdrażanie kolejnych odpowiednio zabezpieczonych środowisk. Środowiska deweloperskie, zapewnienia jakości (QA) i produkcyjne powinny być skonfigurowane identycznie, przy czym w każdym z nich należy stosować odrębne poświadczenia. Proces ten powinien zostać zautomatyzowany, aby zminimalizować nakład pracy potrzebny do skonfigurowania nowego, bezpiecznego środowiska.
* Platformę o minimalnym zakresie funkcjonalności, pozbawioną zbędnych funkcji, komponentów, dokumentacji i przykładów. Usuń nieużywane funkcje i frameworki lub nie instaluj ich.
* Przegląd i aktualizację konfiguracji z uwzględnieniem wszystkich komunikatów dotyczących bezpieczeństwa, aktualizacji i poprawek w ramach procesu zarządzania poprawkami (zob. [A03 Naruszenia bezpieczeństwa łańcucha dostaw oprogramowania](A03_2025-Software_Supply_Chain_Failures.md)). Przeglądaj uprawnienia dostępu do pamięci masowej w chmurze (np. uprawnienia do zasobników S3).
* Segmentowaną architekturę aplikacji, zapewniającą skuteczną i bezpieczną separację komponentów lub najemców za pomocą segmentacji, konteneryzacji lub chmurowych grup bezpieczeństwa (ACL).
* Przesyłanie klientom dyrektyw bezpieczeństwa, np. nagłówków bezpieczeństwa.
* Zautomatyzowany proces weryfikacji skuteczności konfiguracji i ustawień we wszystkich środowiskach.
* Zapobiegawcze wdrożenie centralnej konfiguracji przechwytującej zbyt szczegółowe komunikaty o błędach jako dodatkowego mechanizmu ochronnego.
* Jeżeli procesy weryfikacji nie są zautomatyzowane, należy przeprowadzać je ręcznie co najmniej raz w roku.
* Stosowanie federacji tożsamości, poświadczeń o krótkim okresie ważności lub mechanizmów kontroli dostępu opartych na rolach, udostępnianych przez platformę bazową, zamiast umieszczania statycznych kluczy lub sekretów w kodzie, plikach konfiguracyjnych lub potokach.


## Przykładowe scenariusze ataków.

**Scenariusz nr 1:** Serwer aplikacyjny jest dostarczany z przykładowymi aplikacjami, które nie zostały usunięte z serwera produkcyjnego. Aplikacje te zawierają znane błędy bezpieczeństwa, które atakujący wykorzystują do skompromitowania serwera. Załóżmy, że jedną z tych aplikacji jest konsola administracyjna, a konfiguracja domyślnych kont nie została zmieniona. W takim przypadku atakujący loguje się przy użyciu domyślnego hasła i przejmuje kontrolę.

**Scenariusz nr 2:** Listowanie katalogów na serwerze nie zostało wyłączone. Atakujący odkrywa, że może swobodnie przeglądać zawartość katalogów. Odnajduje i pobiera skompilowane klasy Java, które następnie dekompiluje i poddaje inżynierii wstecznej w celu przeanalizowania kodu. W rezultacie wykrywa poważny błąd w mechanizmach kontroli dostępu aplikacji.

**Scenariusz nr 3:** Konfiguracja serwera aplikacyjnego umożliwia zwracanie użytkownikom szczegółowych komunikatów o błędach, takich jak ślady stosu. Może to prowadzić do ujawnienia informacji wrażliwych lub istniejących błędów bezpieczeństwa, np. poprzez ujawnienie wersji komponentów zawierających znane podatności.

**Scenariusz nr 4:** Dostawca usług chmurowych (CSP) domyślnie konfiguruje uprawnienia udostępniania w taki sposób, że zasoby są publicznie dostępne przez Internet. Umożliwia to uzyskanie dostępu do danych wrażliwych przechowywanych w chmurze.


## Źródła.

* [OWASP Testing Guide: Configuration Management](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/README)
* [OWASP Testing Guide: Testing for Error Codes](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/08-Testing_for_Error_Handling/01-Testing_For_Improper_Error_Handling)
* [Application Security Verification Standard V13 Configuration](https://github.com/OWASP/ASVS/blob/master/5.0/en/0x22-V13-Configuration.md)
* [NIST Guide to General Server Hardening](https://csrc.nist.gov/publications/detail/sp/800-123/final)
* [CIS Security Configuration Guides/Benchmarks](https://www.cisecurity.org/cis-benchmarks/)
* [Amazon S3 Bucket Discovery and Enumeration](https://blog.websecurify.com/2017/10/aws-s3-bucket-discovery.html)
* ScienceDirect: Security Misconfiguration

## Lista powiązanych CWE

* [CWE-5 Nieprawidłowa konfiguracja J2EE: przesyłanie danych bez szyfrowania](https://cwe.mitre.org/data/definitions/5.html)

* [CWE-11 Nieprawidłowa konfiguracja ASP.NET: tworzenie pliku binarnego w trybie debugowania](https://cwe.mitre.org/data/definitions/11.html)

* [CWE-13 Nieprawidłowa konfiguracja ASP.NET: hasło w pliku konfiguracyjnym](https://cwe.mitre.org/data/definitions/13.html)

* [CWE-15 Zewnętrzna kontrola nad ustawieniami systemowymi lub konfiguracyjnymi](https://cwe.mitre.org/data/definitions/15.html)

* [CWE-16 Konfiguracja](https://cwe.mitre.org/data/definitions/16.html)

* [CWE-260 Hasło w pliku konfiguracyjnym](https://cwe.mitre.org/data/definitions/260.html)

* [CWE-315 Przechowywanie informacji wrażliwych w postaci jawnej w pliku cookie](https://cwe.mitre.org/data/definitions/315.html)

* [CWE-489 Aktywny kod debugowania](https://cwe.mitre.org/data/definitions/489.html)

* [CWE-526 Ujawnienie informacji wrażliwych za pośrednictwem zmiennych środowiskowych](https://cwe.mitre.org/data/definitions/526.html)

* [CWE-547 Stosowanie stałych istotnych dla bezpieczeństwa, osadzonych bezpośrednio w kodzie](https://cwe.mitre.org/data/definitions/547.html)

* [CWE-611 Nieprawidłowe ograniczenie odwołań do zewnętrznych encji XML](https://cwe.mitre.org/data/definitions/611.html)

* [CWE-614 Plik cookie zawierający dane wrażliwe w sesji HTTPS bez atrybutu „Secure”](https://cwe.mitre.org/data/definitions/614.html)

* [CWE-776 Nieprawidłowe ograniczenie rekurencyjnych odwołań do encji w DTD (XML Entity Expansion)](https://cwe.mitre.org/data/definitions/776.html)

* [CWE-942 Zbyt liberalna polityka komunikacji między domenami obejmująca niezaufane domeny](https://cwe.mitre.org/data/definitions/942.html)

* [CWE-1004 Plik cookie zawierający dane wrażliwe bez flagi „HttpOnly”](https://cwe.mitre.org/data/definitions/1004.html)

* [CWE-1174 Nieprawidłowa konfiguracja ASP.NET: nieprawidłowa walidacja modelu](https://cwe.mitre.org/data/definitions/1174.html)
