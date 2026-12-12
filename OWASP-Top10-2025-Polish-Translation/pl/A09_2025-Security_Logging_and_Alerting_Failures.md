# A09:2025 Błędy rejestrowania zdarzeń bezpieczeństwa i alertowania ![icon](../assets/TOP_10_Icons_Final_Security_Logging_and_Monitoring_Failures.png){: style="height:80px;width:80px" align="right"}


## Informacje ogólne.

Błędy rejestrowania zdarzeń bezpieczeństwa i alertowania utrzymują się na dziewiątej pozycji. Nazwę kategorii nieznacznie zmieniono, aby podkreślić znaczenie funkcji alertowania, niezbędnej do inicjowania działań w odpowiedzi na istotne zarejestrowane zdarzenia. Kategoria ta zawsze będzie niedostatecznie reprezentowana w danych i po raz trzeci znalazła się w zestawieniu w wyniku głosowania uczestników badania społeczności. Kategoria ta jest niezwykle trudna do testowania i jest w niewielkim stopniu reprezentowana w danych CVE/CVSS (jedynie 723 CVE). Może jednak mieć bardzo duże znaczenie dla widoczności zdarzeń, alertowania o incydentach oraz informatyki śledczej. Kategoria ta obejmuje problemy związane z *prawidłowym kodowaniem danych wyjściowych zapisywanych w plikach logów (CWE-117), umieszczaniem danych wrażliwych w plikach logów (CWE-532) oraz niewystarczającym rejestrowaniem zdarzeń (CWE-778).*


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
   <td>5
   </td>
   <td>11,33%
   </td>
   <td>3,91%
   </td>
   <td>85,96%
   </td>
   <td>46,48%
   </td>
   <td>7,19
   </td>
   <td>2,65
   </td>
   <td>260 288
   </td>
   <td>723
   </td>
  </tr>
</table>



## Opis.

Bez rejestrowania zdarzeń i monitorowania nie można wykrywać ataków i naruszeń bezpieczeństwa, natomiast bez alertowania szybkie i skuteczne reagowanie podczas incydentu bezpieczeństwa jest bardzo trudne. Niewystarczające rejestrowanie zdarzeń, ciągłe monitorowanie, wykrywanie oraz alertowanie mające na celu inicjowanie aktywnych działań w odpowiedzi występują, gdy:


* Zdarzenia podlegające audytowi, takie jak logowania, nieudane próby logowania oraz transakcje o wysokiej wartości, nie są rejestrowane lub są rejestrowane w sposób niespójny (np. rejestrowane są wyłącznie pomyślne logowania, ale nie nieudane próby).
* Ostrzeżenia i błędy nie generują komunikatów w logach lub generują komunikaty niewystarczające bądź niejasne.
* Integralność logów nie jest odpowiednio chroniona przed nieautoryzowanymi modyfikacjami.
* Logi aplikacji i API nie są monitorowane pod kątem podejrzanej aktywności.
* Logi są przechowywane wyłącznie lokalnie, a ich kopie zapasowe nie są prawidłowo tworzone.
* Odpowiednie progi alertowania oraz procesy eskalacji reakcji nie zostały wdrożone lub są nieskuteczne. Alerty nie są odbierane ani analizowane w odpowiednim czasie.
* Testy penetracyjne i skanowanie za pomocą narzędzi do dynamicznego testowania bezpieczeństwa aplikacji (DAST), takich jak Burp lub ZAP, nie wyzwalają alertów.
* Aplikacja nie jest w stanie wykrywać trwających ataków, eskalować ich obsługi ani generować dotyczących ich alertów w czasie rzeczywistym lub zbliżonym do rzeczywistego.
* Aplikacja jest podatna na wyciek informacji wrażliwych wskutek udostępniania użytkownikowi lub atakującemu informacji o rejestrowanych zdarzeniach i alertach (zob. [A01:2025 – Niewłaściwa kontrola dostępu](A01_2025-Broken_Access_Control.md)) lub wskutek rejestrowania informacji wrażliwych, które nie powinny być rejestrowane, takich jak informacje umożliwiające identyfikację osoby (PII) lub chronione informacje zdrowotne (PHI).
* Systemy rejestrowania zdarzeń lub monitorowania są podatne na wstrzykiwanie lub inne ataki, jeżeli dane w logach nie są prawidłowo kodowane.
* Aplikacja nie obsługuje błędów i innych sytuacji wyjątkowych lub obsługuje je nieprawidłowo, wskutek czego system nie jest świadomy wystąpienia błędu, a tym samym nie jest w stanie zarejestrować problemu.
* Odpowiednie „przypadki użycia” dotyczące generowania alertów nie zostały zdefiniowane lub są nieaktualne, co uniemożliwia rozpoznawanie szczególnych sytuacji.
* Zbyt duża liczba fałszywie pozytywnych alertów uniemożliwia odróżnienie istotnych alertów od nieistotnych, w wyniku czego są one rozpoznawane zbyt późno lub wcale (przeciążenie zespołu SOC).
* Wykryte alerty nie mogą być prawidłowo obsługiwane, ponieważ procedura reagowania (playbook) dotycząca danego przypadku użycia jest niekompletna, nieaktualna lub nie istnieje.


## Jak zapobiegać.

Programiści powinni wdrożyć niektóre lub wszystkie poniższe mechanizmy bezpieczeństwa, w zależności od ryzyka związanego z aplikacją:


* Upewnij się, że wszystkie niepowodzenia logowania, kontroli dostępu oraz walidacji danych wejściowych po stronie serwera mogą być rejestrowane z wystarczającym kontekstem dotyczącym użytkownika, umożliwiającym identyfikowanie podejrzanych kont lub kont wykorzystywanych do złośliwych działań. Przechowuj te informacje przez okres wystarczający do przeprowadzenia analizy śledczej w późniejszym czasie.
* Upewnij się, że działanie każdego mechanizmu bezpieczeństwa w aplikacji jest rejestrowane, niezależnie od tego, czy zakończyło się powodzeniem, czy niepowodzeniem.
* Upewnij się, że logi są generowane w formacie, który może być łatwo przetwarzany przez rozwiązania do zarządzania logami.
* Upewnij się, że dane w logach są prawidłowo kodowane, aby zapobiegać wstrzykiwaniu lub atakom na systemy rejestrowania zdarzeń bądź monitorowania.
* Upewnij się, że wszystkie transakcje posiadają ścieżkę audytu wyposażoną w mechanizmy kontroli integralności zapobiegające nieautoryzowanym modyfikacjom lub usuwaniu danych, np. tabele bazy danych umożliwiające wyłącznie dopisywanie danych (append-only) lub podobne rozwiązania.
* Upewnij się, że wszystkie transakcje zgłaszające błąd są wycofywane i rozpoczynane od nowa. Zawsze stosuj zasadę pozostawania w stanie zamkniętym w przypadku awarii (fail-closed).
* Jeżeli aplikacja lub jej użytkownicy zachowują się podejrzanie, wygeneruj alert. Opracuj wytyczne dla programistów dotyczące tego zagadnienia, aby mogli zaimplementować odpowiednie mechanizmy lub zakupić przeznaczony do tego system.
* Zespoły DevSecOps i zespoły bezpieczeństwa powinny opracować skuteczne przypadki użycia dotyczące monitorowania i alertowania, wraz z procedurami reagowania, tak aby podejrzana aktywność była szybko wykrywana i obsługiwana przez zespół centrum operacji bezpieczeństwa (Security Operations Center, SOC).
* Umieść w aplikacji „honeytokens” jako pułapki na atakujących, np. w bazie danych, w danych, w postaci rzeczywistych lub technicznych tożsamości użytkowników. Ponieważ nie są one wykorzystywane w normalnej działalności biznesowej, każdy dostęp do nich generuje dane w logach, na podstawie których można wyzwalać alerty przy niemal całkowitym braku wyników fałszywie pozytywnych.
* Analiza zachowania i wsparcie AI mogą opcjonalnie stanowić dodatkową technikę pozwalającą utrzymywać niski wskaźnik fałszywie pozytywnych alertów.
* Opracuj lub przyjmij plan reagowania na incydenty i odtwarzania po incydentach, np. zgodny z National Institute of Standards and Technology (NIST) 800-61r2 lub nowszą wersją. Naucz programistów rozpoznawać ataki na aplikacje i incydenty, aby mogli je zgłaszać.

Istnieją komercyjne i otwartoźródłowe produkty służące do ochrony aplikacji, takie jak OWASP ModSecurity Core Rule Set, oraz otwartoźródłowe oprogramowanie do korelacji logów, takie jak stos Elasticsearch, Logstash, Kibana (ELK), oferujące konfigurowalne pulpity nawigacyjne i funkcje alertowania, które mogą pomóc w przeciwdziałaniu tym problemom. Istnieją również komercyjne narzędzia zapewniające obserwowalność, które mogą pomóc w reagowaniu na ataki lub ich blokowaniu w czasie zbliżonym do rzeczywistego.


## Przykładowe scenariusze ataków.

**Scenariusz nr 1:** Operator witryny internetowej dostawcy programu opieki zdrowotnej dla dzieci nie był w stanie wykryć naruszenia bezpieczeństwa z powodu braku monitorowania i rejestrowania zdarzeń. Podmiot zewnętrzny poinformował dostawcę programu opieki zdrowotnej, że atakujący uzyskał dostęp do tysięcy wrażliwych rekordów medycznych dotyczących ponad 3,5 miliona dzieci i zmodyfikował je. Przegląd po incydencie wykazał, że programiści witryny nie usunęli istotnych podatności. Ponieważ system nie był monitorowany, a zdarzenia nie były rejestrowane, naruszenie ochrony danych mogło trwać od 2013 roku, czyli przez ponad siedem lat.

**Scenariusz nr 2:** Duża indyjska linia lotnicza doświadczyła naruszenia ochrony danych obejmującego dane osobowe milionów pasażerów zgromadzone przez ponad dziesięć lat, w tym dane paszportowe i dane kart kredytowych. Do naruszenia ochrony danych doszło u zewnętrznego dostawcy usług hostingowych w chmurze, który poinformował linię lotniczą o naruszeniu dopiero po pewnym czasie.

**Scenariusz nr 3:** Duża europejska linia lotnicza doświadczyła naruszenia ochrony danych podlegającego obowiązkowi zgłoszenia zgodnie z RODO. Według doniesień naruszenie było spowodowane podatnościami w zabezpieczeniach aplikacji płatniczej, wykorzystanymi przez atakujących, którzy pozyskali ponad 400 000 rekordów płatności klientów. W rezultacie organ nadzorczy ds. ochrony danych osobowych nałożył na linię lotniczą karę w wysokości 20 milionów funtów.


## Źródła.

-   [OWASP Proactive Controls: C9: Implement Logging and Monitoring](https://top10proactive.owasp.org/archive/2024/the-top-10/c9-security-logging-and-monitoring/)

-   [OWASP Application Security Verification Standard: V16 Security Logging and Error Handling](https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x25-V16-Security-Logging-and-Error-Handling.md)

-   [OWASP Cheat Sheet: Application Logging Vocabulary](https://cheatsheetseries.owasp.org/cheatsheets/Application_Logging_Vocabulary_Cheat_Sheet.html)

-   [OWASP Cheat Sheet: Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

-   [Data Integrity: Recovering from Ransomware and Other Destructive Events](https://csrc.nist.gov/publications/detail/sp/1800-11/final)

-   [Data Integrity: Identifying and Protecting Assets Against Ransomware and Other Destructive Events](https://csrc.nist.gov/publications/detail/sp/1800-25/final)

-   [Data Integrity: Detecting and Responding to Ransomware and Other Destructive Events](https://csrc.nist.gov/publications/detail/sp/1800-26/final)

-   [Rzeczywisty przykład takich błędów w przypadku naruszenia ochrony danych Snowflake](https://www.huntress.com/threat-library/data-breach/snowflake-data-breach)


## Lista powiązanych CWE

* [CWE-117 Nieprawidłowa neutralizacja danych wyjściowych zapisywanych w logach](https://cwe.mitre.org/data/definitions/117.html)

* [CWE-221 Utrata informacji wskutek pominięcia](https://cwe.mitre.org/data/definitions/221.html)

* [CWE-223 Pominięcie informacji istotnych dla bezpieczeństwa](https://cwe.mitre.org/data/definitions/223.html)

* [CWE-532 Umieszczanie informacji wrażliwych w pliku logów](https://cwe.mitre.org/data/definitions/532.html)

* [CWE-778 Niewystarczające rejestrowanie zdarzeń](https://cwe.mitre.org/data/definitions/778.html)
