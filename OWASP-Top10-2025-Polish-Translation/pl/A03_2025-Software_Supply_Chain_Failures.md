# A03:2025 Naruszenia bezpieczeństwa łańcucha dostaw oprogramowania ![icon](../assets/TOP_10_Icons_Final_Vulnerable_Outdated_Components.png){: style="height:80px;width:80px" align="right"}


## Informacje ogólne.

Kategoria ta zajęła pierwsze miejsce w badaniu społeczności Top 10, przy czym dokładnie 50% respondentów umieściło ją na pierwszej pozycji. Od czasu jej pierwszego pojawienia się w zestawieniu Top 10 w 2013 roku jako „A9 – Wykorzystywanie komponentów ze znanymi podatnościami” zakres tego ryzyka rozszerzył się na wszystkie naruszenia bezpieczeństwa łańcucha dostaw, a nie tylko te związane ze znanymi podatnościami. Pomimo rozszerzenia zakresu identyfikowanie naruszeń bezpieczeństwa łańcucha dostaw nadal stanowi wyzwanie, ponieważ jedynie 11 CVE (Common Vulnerabilities and Exposures) jest powiązanych z odpowiednimi CWE. Jednak w przypadku przeprowadzonych testów, których wyniki uwzględniono w przekazanych danych, kategoria ta charakteryzuje się najwyższym średnim wskaźnikiem występowania, wynoszącym 5,19%. Istotne CWE to *CWE-477: Używanie przestarzałej funkcji, CWE-1104: Używanie nieutrzymywanych komponentów stron trzecich*, CWE-1329: *Poleganie na komponencie, którego nie można aktualizować*, oraz *CWE-1395: Zależność od podatnego komponentu strony trzeciej*.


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
   <td>6
   </td>
   <td>9,56%
   </td>
   <td>5,72%
   </td>
   <td>65,42%
   </td>
   <td>27,47%
   </td>
   <td>8,17
   </td>
   <td>5,23
   </td>
   <td>215 248
   </td>
   <td>11
   </td>
  </tr>
</table>



## Opis.

Naruszenia bezpieczeństwa łańcucha dostaw oprogramowania to nieprawidłowości lub inne formy kompromitacji procesów budowania, dystrybucji lub aktualizowania oprogramowania. Często wynikają one z podatności lub złośliwych zmian w kodzie, narzędziach lub innych zależnościach pochodzących od stron trzecich, na których polega system.

Twój system prawdopodobnie jest podatny, jeżeli:

* Nie monitorujesz dokładnie wersji wszystkich wykorzystywanych komponentów (zarówno po stronie klienta, jak i serwera). Dotyczy to zarówno komponentów wykorzystywanych bezpośrednio, jak i zależności zagnieżdżonych (przechodnich).
* Oprogramowanie zawiera podatności, nie jest już objęte wsparciem lub jest nieaktualne. Dotyczy to systemu operacyjnego (OS), serwera webowego lub aplikacyjnego, systemu zarządzania bazą danych (DBMS), aplikacji, API i wszystkich komponentów, środowisk wykonawczych oraz bibliotek.
* Nie przeprowadzasz regularnego skanowania pod kątem podatności i nie subskrybujesz biuletynów bezpieczeństwa dotyczących wykorzystywanych komponentów.
* Nie dysponujesz procesem zarządzania zmianami ani mechanizmem monitorowania zmian w łańcuchu dostaw, obejmującym między innymi IDE, rozszerzenia IDE i ich aktualizacje, zmiany w repozytorium kodu organizacji, środowiska sandbox, repozytoria obrazów i bibliotek oraz sposób tworzenia i przechowywania artefaktów. Każdy element łańcucha dostaw powinien być udokumentowany, ze szczególnym uwzględnieniem wprowadzanych zmian.
* Nie przeprowadzono utwardzania wszystkich elementów łańcucha dostaw, ze szczególnym uwzględnieniem kontroli dostępu i stosowania zasady najmniejszych uprawnień.
* W systemach łańcucha dostaw nie stosuje się zasady rozdzielenia obowiązków. Żadna osoba nie powinna mieć możliwości samodzielnego napisania kodu i przeprowadzenia go przez wszystkie etapy aż do wdrożenia w środowisku produkcyjnym bez nadzoru innej osoby.
* Komponenty pochodzące z niezaufanych źródeł, niezależnie od ich miejsca w stosie technologicznym, są wykorzystywane w środowiskach produkcyjnych lub mogą na nie wpływać.
* Nie usuwasz podatności ani nie aktualizujesz platformy bazowej, frameworków i zależności w odpowiednim czasie, z uwzględnieniem poziomu ryzyka. Często zdarza się to w środowiskach, w których instalowanie poprawek odbywa się co miesiąc lub co kwartał w ramach procesu kontroli zmian, narażając organizacje na niepotrzebne ryzyko przez wiele dni lub miesięcy przed usunięciem podatności.
* Programiści nie testują kompatybilności bibliotek po ich aktualizacji, podniesieniu wersji lub zainstalowaniu poprawek.
* Nie zabezpieczasz konfiguracji wszystkich elementów systemu (zob. [A02:2025 – Nieprawidłowa konfiguracja zabezpieczeń](https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/)).
* Potok CI/CD ma niższy poziom bezpieczeństwa niż systemy, które buduje i wdraża, szczególnie jeżeli jest złożony.


## Jak zapobiegać.

Należy wdrożyć proces zarządzania poprawkami, który umożliwia:



* Centralne generowanie i zarządzanie SBOM (Software Bill of Materials) dla całego oprogramowania.
* Monitorowanie nie tylko bezpośrednich zależności, lecz także ich zależności przechodnich na kolejnych poziomach.
* Ograniczanie powierzchni ataku poprzez usuwanie nieużywanych zależności, zbędnych funkcji, komponentów, plików i dokumentacji.
* Ciągłe aktualizowanie inwentarza wersji komponentów po stronie klienta i serwera (np. frameworków i bibliotek) oraz ich zależności za pomocą takich narzędzi jak OWASP Dependency Track, OWASP Dependency Check, retire.js itp.
* Ciągłe monitorowanie źródeł takich jak Common Vulnerabilities and Exposures (CVE), National Vulnerability Database (NVD) oraz [Open Source Vulnerabilities (OSV)](https://osv.dev/) pod kątem podatności w wykorzystywanych komponentach. Korzystaj z narzędzi do analizy składu oprogramowania, narzędzi związanych z bezpieczeństwem łańcucha dostaw oprogramowania lub narzędzi SBOM ukierunkowanych na bezpieczeństwo, aby zautomatyzować ten proces. Subskrybuj alerty dotyczące podatności w wykorzystywanych komponentach.
* Pozyskiwanie komponentów wyłącznie z oficjalnych (zaufanych) źródeł za pośrednictwem bezpiecznych połączeń. Preferuj podpisane pakiety, aby ograniczyć prawdopodobieństwo dołączenia zmodyfikowanego, złośliwego komponentu (zob. [A08:2025 – Naruszenia integralności oprogramowania lub danych](https://owasp.org/Top10/2025/A08_2025-Software_or_Data_Integrity_Failures/)).
* Świadomy wybór wersji wykorzystywanych zależności i przeprowadzanie aktualizacji do nowszych wersji tylko wtedy, gdy jest to konieczne.
* Monitorowanie bibliotek i komponentów, które nie są już utrzymywane lub dla których nie są wydawane poprawki bezpieczeństwa starszych wersji. Jeżeli zainstalowanie poprawki nie jest możliwe, rozważ migrację do alternatywnego rozwiązania. Jeżeli również to nie jest możliwe, rozważ wdrożenie wirtualnej poprawki (virtual patch), umożliwiającej monitorowanie, wykrywanie lub ochronę przed skutkami zidentyfikowanej podatności.
* Regularne aktualizowanie CI/CD, IDE oraz wszystkich innych narzędzi programistycznych.
* Unikanie jednoczesnego wdrażania aktualizacji we wszystkich systemach. Stosuj wdrożenia etapowe lub wdrożenia kanarkowe (canary deployments), aby ograniczyć ekspozycję w przypadku skompromitowania zaufanego dostawcy.


Należy wdrożyć proces zarządzania zmianami lub system monitorowania zmian w następujących obszarach:

* Ustawienia CI/CD (wszystkie narzędzia i potoki budowania oprogramowania).
* Repozytoria kodu.
* Środowiska sandbox.
* IDE wykorzystywane przez programistów.
* Narzędzia SBOM oraz utworzone artefakty.
* Systemy rejestrowania zdarzeń i logi.
* Integracje ze stronami trzecimi, takie jak SaaS.
* Repozytoria artefaktów.
* Rejestry kontenerów.


Przeprowadź utwardzanie następujących systemów, uwzględniając włączenie uwierzytelniania wieloskładnikowego (MFA) oraz stosowanie restrykcyjnych mechanizmów zarządzania tożsamością i dostępem (IAM):

* Repozytorium kodu (w tym niedopuszczanie do zapisywania sekretów w repozytorium, ochrona gałęzi i tworzenie kopii zapasowych).
* Stacje robocze programistów (regularne instalowanie poprawek, MFA, monitorowanie i inne działania).
* Serwer budowania oprogramowania i CI/CD (rozdzielenie obowiązków, kontrola dostępu, podpisywanie wyników procesu budowania, sekrety przypisane do konkretnych środowisk, logi umożliwiające wykrycie nieautoryzowanych modyfikacji i inne działania).
* Artefakty (zapewnienie integralności poprzez dokumentowanie pochodzenia, podpisywanie i znakowanie czasem, dopuszczanie tych samych artefaktów do kolejnych etapów procesu wdrażania zamiast ponownego budowania dla każdego środowiska oraz zapewnienie niezmienności wyników procesu budowania).
* Infrastruktura jako kod (IaC), zarządzana w taki sam sposób jak pozostały kod, w tym z wykorzystaniem propozycji zmian (PR) i kontroli wersji.

Każda organizacja musi zapewnić stały plan monitorowania, wstępnej oceny i ustalania priorytetów oraz wdrażania aktualizacji lub zmian konfiguracji przez cały cykl życia aplikacji lub portfela aplikacji.


## Przykładowe scenariusze ataków.

**Scenariusz nr 1:** Zaufany dostawca zostaje skompromitowany za pomocą złośliwego oprogramowania, co prowadzi do kompromitacji Twoich systemów informatycznych podczas aktualizacji. Prawdopodobnie najbardziej znanym przykładem jest:



* Kompromitacja SolarWinds w 2019 roku, która doprowadziła do skompromitowania około 18 000 organizacji. [https://www.npr.org/2021/04/16/985439655/a-worst-nightmare-cyberattack-the-untold-story-of-the-solarwinds-hack](https://www.npr.org/2021/04/16/985439655/a-worst-nightmare-cyberattack-the-untold-story-of-the-solarwinds-hack)

**Scenariusz nr 2:** Zaufany dostawca zostaje skompromitowany w taki sposób, że dostarczane przez niego oprogramowanie wykonuje złośliwe działania wyłącznie w określonych warunkach.



* Kradzież 1,5 miliarda dolarów amerykańskich z Bybit w 2025 roku była wynikiem [ataku na łańcuch dostaw oprogramowania portfela kryptowalutowego](https://www.sygnia.co/blog/sygnia-investigation-bybit-hack/), który uruchamiał się wyłącznie podczas korzystania z portfela będącego celem ataku.

**Scenariusz nr 3:** [Atak na łańcuch dostaw `Shai-Hulud`](https://www.cisa.gov/news-events/alerts/2025/09/23/widespread-supply-chain-compromise-impacting-npm-ecosystem) w 2025 roku był pierwszym skutecznym atakiem wykorzystującym samorozprzestrzeniającego się robaka npm. Atakujący rozpowszechniali złośliwe wersje popularnych pakietów, które wykorzystywały skrypt uruchamiany po instalacji do pozyskiwania i eksfiltracji danych wrażliwych do publicznych repozytoriów GitHub. Złośliwe oprogramowanie wykrywało również tokeny npm w środowisku ofiary i automatycznie wykorzystywało je do publikowania złośliwych wersji pakietów, do których uzyskało dostęp. Robak objął ponad 500 wersji pakietów, zanim jego rozprzestrzenianie zostało powstrzymane przez npm. Atak ten był zaawansowany, szybko się rozprzestrzeniał i powodował znaczne szkody. Obierając za cel komputery programistów, wykazał, że sami programiści stali się jednymi z głównych celów ataków na łańcuch dostaw.

**Scenariusz nr 4:** Komponenty zazwyczaj działają z takimi samymi uprawnieniami jak sama aplikacja, dlatego błędy w dowolnym komponencie mogą mieć poważne konsekwencje. Błędy te mogą być przypadkowe (np. błąd w kodzie) lub celowe (np. backdoor w komponencie). Przykłady wykrytych podatności komponentów, które można wykorzystać w atakach, obejmują:

* CVE-2017-5638, podatność w Struts 2 umożliwiająca zdalne wykonanie kodu (RCE), pozwalająca na wykonanie dowolnego kodu na serwerze, była wskazywana jako przyczyna poważnych naruszeń bezpieczeństwa.
* CVE-2021-44228 („Log4Shell”), podatność typu zero-day w Apache Log4j umożliwiająca zdalne wykonanie kodu, była wskazywana jako przyczyna kampanii ransomware, nieautoryzowanego wydobywania kryptowalut i innych kampanii ataków.


## Źródła

* [OWASP Application Security Verification Standard: V15 Secure Coding and Architecture](https://owasp.org/www-project-application-security-verification-standard/)
* [OWASP Cheat Sheet Series: Dependency Graph SBOM](https://cheatsheetseries.owasp.org/cheatsheets/Dependency_Graph_SBOM_Cheat_Sheet.html)
* [OWASP Cheat Sheet Series: Vulnerable Dependency Management](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerable_Dependency_Management_Cheat_Sheet.html)
* [OWASP Dependency-Track](https://owasp.org/www-project-dependency-track/)
* [OWASP CycloneDX](https://owasp.org/www-project-cyclonedx/)
* [OWASP Application Security Verification Standard: V1 Architecture, design and threat modelling](https://owasp-aasvs.readthedocs.io/en/latest/v1.html)
* [OWASP Dependency Check (dla bibliotek Java i .NET)](https://owasp.org/www-project-dependency-check/)
* OWASP Testing Guide - Map Application Architecture (OTG-INFO-010)
* [OWASP Virtual Patching Best Practices](https://owasp.org/www-community/Virtual_Patching_Best_Practices)
* [The Unfortunate Reality of Insecure Libraries](https://www.scribd.com/document/105692739/JeffWilliamsPreso-Sm)
* [Wyszukiwarka MITRE Common Vulnerabilities and Exposures (CVE)](https://www.cve.org)
* [National Vulnerability Database (NVD)](https://nvd.nist.gov)
* [Retire.js do wykrywania bibliotek JavaScript ze znanymi podatnościami](https://retirejs.github.io/retire.js/)
* [GitHub Advisory Database](https://github.com/advisories)
* Ruby Libraries Security Advisory Database and Tools
* [SAFECode Software Integrity Controls (PDF)](https://safecode.org/publication/SAFECode_Software_Integrity_Controls0610.pdf)
* [Atak Glassworm na łańcuch dostaw](https://thehackernews.com/2025/10/self-spreading-glassworm-infects-vs.html)
* [Kampania ataków PhantomRaven na łańcuch dostaw](https://thehackernews.com/2025/10/phantomraven-malware-found-in-126-npm.html)


## Lista powiązanych CWE

* [CWE-447 Używanie przestarzałej funkcji](https://cwe.mitre.org/data/definitions/447.html)

* [CWE-1035 Top 10 2017 A9: Wykorzystywanie komponentów ze znanymi podatnościami](https://cwe.mitre.org/data/definitions/1035.html)

* [CWE-1104 Używanie nieutrzymywanych komponentów stron trzecich](https://cwe.mitre.org/data/definitions/1104.html)

* [CWE-1329 Poleganie na komponencie, którego nie można aktualizować](https://cwe.mitre.org/data/definitions/1329.html)

* [CWE-1357 Poleganie na komponencie o niewystarczającym poziomie zaufania](https://cwe.mitre.org/data/definitions/1357.html)

* [CWE-1395 Zależność od podatnego komponentu strony trzeciej](https://cwe.mitre.org/data/definitions/1395.html)
