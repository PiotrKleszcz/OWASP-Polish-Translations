

# Dodatek C: Bezpieczne tworzenie kodu wspomagane przez AI

<!-- markdownlint-disable-next-line MD013 -->
<!-- cspell:words SSDF SAMM CICD PBAC Pulumi Conftest tfsec KICS Allstar unreviewed weaponization stylometric -->

## Cel

Niniejszy dodatek zawiera wykaz zabezpieczeń organizacyjnych dotyczących bezpiecznego korzystania z narzędzi AI wspomagających tworzenie kodu. Obejmuje zabezpieczenia od poziomu podstawowego do zaawansowanego. Zakres dodatku obejmuje tworzenie kodu, przeglądy kodu oraz pozostałe etapy bezpiecznego cyklu życia wytwarzania oprogramowania (SSDLC).

---

## AC.1 Proces bezpiecznego tworzenia kodu wspomaganego przez AI

Narzędzia AI muszą zostać włączone do istniejącego SSDLC bez osłabiania już stosowanych mechanizmów kontroli bezpieczeństwa. Równie ważne jest udokumentowanie scenariuszy zagrożeń adwersarialnych związanych z AI, które uzasadniają stosowanie poszczególnych zabezpieczeń. Zrobienie tego na początku jest znacznie łatwiejsze niż późniejsze odtwarzanie przyjętych założeń.

<!-- markdownlint-disable MD013 -->
| # | Opis | Poziom |
| --- | --- | --- |
| **AC.1.1** | **Zweryfikuj, że** istnieje udokumentowany proces określający, kiedy narzędzia AI mogą generować, refaktoryzować lub analizować kod. Proces wskazuje zatwierdzone narzędzia, zabronione zastosowania oraz klasy danych dopuszczonych jako dane wejściowe. | 1 |
| **AC.1.2** | **Zweryfikuj, że** proces obejmuje wszystkie etapy SSDLC, od projektowania i implementacji przez przegląd kodu, testowanie i wdrażanie aż po monitorowanie powdrożeniowe, oraz wskazuje mechanizmy kontroli bezpieczeństwa, które pozostają obowiązkowe niezależnie od wykorzystania AI. | 2 |
| **AC.1.3** | **Zweryfikuj, że** proces wskazuje scenariusze zagrożeń adwersarialnych związanych z AI, którym ma przeciwdziałać. Wykaz powinien obejmować ataki prompt injection przeprowadzane za pośrednictwem zawartości PR, złośliwe ładunki ataków na łańcuch dostaw generowane przez AI, zatwierdzanie własnych działań przez autonomicznych agentów, eksfiltrację sekretów za pośrednictwem PR pochodzących z forków oraz naruszenie bezpieczeństwa łańcucha dostaw modeli. | 2 |
| **AC.1.4** | **Zweryfikuj, że** gromadzone są metryki dotyczące kodu wygenerowanego przez AI oraz kodu powstałego przy udziale AI, a wyniki są porównywane z wartościami referencyjnymi uzyskanymi dla kodu tworzonego wyłącznie przez ludzi. Przydatne metryki obejmują gęstość podatności, średni czas wykrycia, odsetek defektów przypisywanych AI, skuteczność wykrywania prompt injection oraz odsetek odrzucanych PR pochodzących z forków. | 3 |

**Powiązania i źródła:**

* **AC.1.1:** NIST SSDF PO.1 (Define Security Requirements for Software Development); ISO/IEC 42001 Clauses 6, 8; OWASP SAMM Strategy & Metrics (SM), Policy & Compliance (PC).
* **AC.1.2:** NIST SSDF PW.1, PW.7; OWASP SAMM Education & Guidance (EG); ISO/IEC 5338 Clause 6.
* **AC.1.3:** MITRE ATLAS (Reconnaissance & Initial Access tactics); NIST AI 600-1 GOVERN; OWASP LLM Top 10 (2025) LLM03; OWASP Agentic Top 10 (2026) ASI04.
* **AC.1.4:** NIST AI RMF MEASURE; ISO/IEC 42001 Clause 9; OWASP SAMM Strategy & Metrics (SM).

---

## AC.2 Ocena narzędzi AI i modelowanie zagrożeń

Nie należy wdrażać narzędzia AI wspomagającego tworzenie kodu bez uprzedniej oceny. Szczególną uwagę należy poświęcić trzem obszarom: mechanizmom bezpieczeństwa narzędzia, jego odporności na adwersarialne dane wejściowe oraz ryzyku wynikającemu z łańcucha dostaw.

<!-- markdownlint-disable MD013 -->
| # | Opis | Poziom |
| --- | --- | --- |
| **AC.2.1** | **Zweryfikuj, że** dla każdego narzędzia AI, niezależnie od tego, czy jest asystentem, narzędziem do przeglądu kodu, agentem czy serwerem MCP, opracowano model zagrożeń. Model ten obejmuje niewłaściwe wykorzystanie narzędzia, ataki model inversion, wycieki danych treningowych, prompt injection pochodzące z niezaufanych danych wejściowych, niezabezpieczoną obsługę danych wyjściowych, nadmierną autonomię agenta oraz ryzyko wynikające z łańcucha zależności. | 1 |
| **AC.2.2** | **Zweryfikuj, że** ocena każdego narzędzia obejmuje komponenty lokalne (analizę statyczną i dynamiczną), punkty końcowe SaaS (TLS, uwierzytelnianie i autoryzację, rejestrowanie zdarzeń, lokalizację przechowywania danych) oraz łańcuch dostaw modeli dostawcy (pochodzenie danych treningowych, historię dostrajania, źródła RAG). Każdy z tych obszarów podlega przeglądowi, którego wyniki są dokumentowane. | 2 |
| **AC.2.3** | **Zweryfikuj, że** każde narzędzie przed dopuszczeniem do użytkowania przechodzi testy odporności na ataki adwersarialne. Testy są powtarzane po każdej istotnej zmianie modelu lub poleceń systemowych. Obejmują zautomatyzowane próby prompt injection, zestawy testów jailbreak oraz zbiory przypadków pośredniego prompt injection przekazywane za pośrednictwem realistycznych treści PR i zgłoszeń Issue. | 2 |
| **AC.2.4** | **Zweryfikuj, że** oceny przeprowadza się zgodnie z uznanymi ramami, takimi jak NIST AI RMF, NIST AI 600-1 Generative AI Profile lub ISO/IEC 42001. Oceny są powtarzane po istotnej zmianie wersji, incydencie bezpieczeństwa u dostawcy lub pojawieniu się nowych informacji o zagrożeniach istotnych dla danej kategorii narzędzi. | 3 |

**Powiązania i źródła:**

* **AC.2.1:** OWASP LLM Top 10 (2025) LLM01, LLM06; OWASP Agentic Top 10 (2026) ASI01, ASI02, ASI03; AISVS C9; MITRE ATLAS (Threat modeling).
* **AC.2.2:** OWASP LLM Top 10 (2025) LLM03; OWASP Agentic Top 10 (2026) ASI04; NIST SSDF PO.1, PO.5; ISO/IEC 42001 Clause 8.
* **AC.2.3:** MITRE ATLAS (Adversarial ML testing); AISVS C2.1, C11.1; NIST AI 600-1 MEASURE.
* **AC.2.4:** ISO/IEC 42001 Clause 9.2; NIST AI RMF GOVERN.

---

## AC.3 Bezpieczne zarządzanie poleceniami i kontekstem

Ta kategoria obejmuje dwa cele. Pierwszym jest zapobieganie wyciekom sekretów, zastrzeżonego kodu i danych osobowych przez polecenia przekazywane narzędziom AI. Drugim jest traktowanie wszystkich treści pochodzących z repozytorium, PR lub od podmiotów trzecich jako niezaufanych danych wejściowych. Każda z takich treści może zawierać ładunek prompt injection. Większość z nich zwykle nie zawiera złośliwych instrukcji, przez co nieliczne przypadki ataków mogą łatwo zostać przeoczone.

> **Powiązanie z AISVS C2.1:** Wymagania AC.3.3, AC.3.4 i AC.3.5 stosują zabezpieczenia z AISVS C2.1 (Prompt Injection Defenses) do bezpiecznego tworzenia kodu. Jeżeli wykryta niezgodność nie została wcześniej wyeliminowana podczas weryfikacji C2.1, należy uznać ją za dodatkową lukę dotyczącą konstruowania poleceń dla narzędzi wspomagających tworzenie kodu. Jeżeli została już uwzględniona w C2.1, nie należy liczyć jej ponownie.

<!-- markdownlint-disable MD013 -->
| # | Opis | Poziom |
| --- | --- | --- |
| **AC.3.1** | **Zweryfikuj, że** pisemne wytyczne zabraniają umieszczania sekretów, danych uwierzytelniających, PII lub danych niejawnych w jakichkolwiek poleceniach przekazywanych narzędziom AI. Przestrzeganie tych wytycznych jest egzekwowane przez hooki pre-commit, integracje z IDE oraz mechanizmy CI. | 1 |
| **AC.3.2** | **Zweryfikuj, że** zabezpieczenia techniczne automatycznie usuwają informacje wrażliwe z kontekstu przekazywanego narzędziu AI. Dopuszczalne rozwiązania obejmują maskowanie danych po stronie klienta, zatwierdzone filtry kontekstu oraz skanery sekretów z hookami uruchamianymi przed przekazaniem polecenia. | 1 |
| **AC.3.3** | **Zweryfikuj, że** każdy kontekst pochodzący ze źródeł zewnętrznych i przekazywany narzędziu AI jest traktowany jako niezaufany i sprawdzany pod kątem prompt injection przed włączeniem do polecenia. Sprawdzane źródła obejmują opisy i komentarze PR, różnice między wersjami kodu dostarczone przez forki, treść Issue, komunikaty commitów, dokumentację podmiotów trzecich, wyniki wyszukiwania internetowego oraz dane wyjściowe narzędzi MCP. | 1 |
| **AC.3.4** | **Zweryfikuj, że** narzędzie AI egzekwuje hierarchię instrukcji, w której wiadomości systemowe i deweloperskie mają pierwszeństwo przed niezaufanymi treściami repozytorium. Hierarchia musi być zachowana podczas wieloetapowych konwersacji i przepływów pracy wykorzystujących narzędzia. | 1 |
| **AC.3.5** | **Zweryfikuj, że** mechanizmy ograniczania długości danych wejściowych zapobiegają wypieraniu instrukcji systemowych lub dyrektyw bezpieczeństwa z efektywnego okna kontekstowego przez niezaufane treści PR lub repozytorium. Zbyt duże dane wejściowe są bezwarunkowo odrzucane. Niedopuszczalne jest ich niejawne obcinanie. | 2 |
| **AC.3.6** | **Zweryfikuj, że** polecenia i odpowiedzi AI są szyfrowane podczas przesyłania i przechowywania oraz zachowywane zgodnie z polityką klasyfikacji danych. Poszczególni dzierżawcy i projekty są od siebie odizolowani kryptograficznie. | 3 |

**Powiązania i źródła:**

* **AC.3.1:** OWASP LLM Top 10 (2025) LLM02 (Sensitive Information Disclosure); OWASP ASVS v5 V14 (Data Protection); ISO/IEC 27001:2022 A.8.12 (Data Leakage Prevention).
* **AC.3.2:** AISVS C2.2; OWASP LLM Top 10 (2025) LLM02; NIST SSDF PW.3.
* **AC.3.3:** AISVS C2.1; OWASP LLM Top 10 (2025) LLM01; OWASP Agentic Top 10 (2026) ASI06; MITRE ATLAS (Indirect prompt injection).
* **AC.3.4:** AISVS C2.1.2; OWASP LLM Top 10 (2025) LLM01; CISA Secure by Design.
* **AC.3.5:** OWASP LLM Top 10 (2025) LLM10; AISVS C2.1.4.
* **AC.3.6:** OWASP ASVS v5 V6 (Cryptography), V14 (Data Protection); ISO/IEC 27001:2022 A.8.24 (Use of Cryptography).

---

## AC.4 Walidacja kodu wygenerowanego przez AI

Wykrywanie podatności wprowadzanych przez kod wygenerowany przez AI i usuwanie ich przed scaleniem zmian lub wdrożeniem.

<!-- markdownlint-disable MD013 -->
| # | Opis | Poziom |
| --- | --- | --- |
| **AC.4.1** | **Zweryfikuj, że** kod wygenerowany przez AI zawsze przechodzi przegląd przeprowadzony przez wykwalifikowanego inżyniera. Osoba dokonująca przeglądu nie może być tym samym podmiotem, który zlecił wygenerowanie kodu (rozdzielenie obowiązków). Sam agent AI nie może pełnić funkcji recenzenta będącego człowiekiem. | 1 |
| **AC.4.2** | **Zweryfikuj, że** dla każdego PR zawierającego kod wygenerowany przez AI uruchamiane są zautomatyzowane testy bezpieczeństwa: SAST, IAST, DAST, skanowanie sekretów, skanowanie IaC oraz SCA. Jeżeli skanery obsługują reguły uwzględniające pochodzenie kodu od AI, reguły te są włączone. | 2 |
| **AC.4.3** | **Zweryfikuj, że** scalanie PR zawierających kod wygenerowany przez AI jest blokowane, jeżeli automatyczne skanowanie wykryje krytyczną podatność bezpieczeństwa, zdefiniowaną jako CVSS ≥ 9,0 lub równoważny próg określony w polityce klasyfikacji podatności organizacji. Ominięcie blokady wymaga pisemnego wyjątku zatwierdzonego przez upoważnioną osobę. | 2 |
| **AC.4.4** | **Zweryfikuj, że** pliki o krytycznym znaczeniu dla bezpieczeństwa, wygenerowane lub zmodyfikowane przez AI, podlegają bardziej rygorystycznym wymaganiom przeglądu: weryfikacji przez dwie osoby, zatwierdzeniu przez zespół bezpieczeństwa lub surowszym procedurom. Obejmuje to kod odpowiedzialny za uwierzytelnianie, autoryzację i kryptografię, polityki IAM, definicje przepływów pracy CI/CD, manifesty wdrożeniowe oraz artefakty polityk środowisk sandbox i sieci. | 2 |
| **AC.4.5** | **Zweryfikuj, że** różnicowe testy fuzzingowe lub testy oparte na właściwościach obejmują zachowania kodu wygenerowanego przez AI o krytycznym znaczeniu dla bezpieczeństwa: walidację danych wejściowych, logikę autoryzacji oraz bezpieczeństwo deserializacji. | 3 |

**Powiązania i źródła:**

* **AC.4.1:** NIST SSDF PW.7; OWASP ASVS v5 V10 (Coding Quality); ISO/IEC 27001:2022 A.5.3 (Segregation of Duties).
* **AC.4.2:** NIST SP 800-204D (Pipeline scanning controls); SLSA v1.2 Build Track L2; OWASP SAMM Security Testing (ST).
* **AC.4.3:** OWASP CI/CD Top 10 CICD-SEC-04 (Poisoned Pipeline Execution); NIST SSDF PW.7, PW.8.
* **AC.4.4:** NIST SSDF PW.4, PW.7; OWASP CI/CD Top 10 CICD-SEC-01 (Insufficient Flow Control); ISO/IEC 27001:2022 A.8.32 (Change Management).
* **AC.4.5:** NIST SSDF PW.8; OWASP ASVS v5 V11 (Business Logic).

---

## AC.5 Wyjaśnialność i możliwość prześledzenia pochodzenia sugestii dotyczących kodu

Audytorzy, specjaliści ds. bezpieczeństwa oraz sami programiści muszą mieć możliwość ustalenia, dlaczego AI przedstawiła określoną sugestię i w jaki sposób została ona uwzględniona w artefakcie przekazanym do wdrożenia.

<!-- markdownlint-disable MD013 -->
| # | Opis | Poziom |
| --- | --- | --- |
| **AC.5.1** | **Zweryfikuj, że** pary polecenie–odpowiedź są rejestrowane wraz ze stabilnymi identyfikatorami korelacji, umożliwiającymi późniejsze odtworzenie całego łańcucha: polecenie → odpowiedź → commit → proces budowania → wdrożenie. | 1 |
| **AC.5.2** | **Zweryfikuj, że** programiści mogą uzyskać dostęp do odwołań do źródeł (fragmentów danych treningowych, pobranych dokumentów, danych wyjściowych narzędzi MCP) stanowiących podstawę danej sugestii oraz że łańcuch odniesień do źródeł jest zachowywany wraz z artefaktem. | 3 |
| **AC.5.3** | **Zweryfikuj, że** raporty wyjaśnialności, dzienniki zdarzeń AI i zapisy odwołań do źródeł są przechowywane w sposób umożliwiający wykrycie nieautoryzowanych modyfikacji (magazyny umożliwiające wyłącznie dopisywanie, WORM lub niezmienne magazyny dzienników) oraz wykorzystywane podczas przeglądów bezpieczeństwa. | 3 |

**Powiązania i źródła:**

* **AC.5.1:** ISO/IEC 42001 Clause 7.5 (Documented Information); OWASP ASVS v5 V8 (Logging); NIST SP 800-218A (Generative AI logging guidance).
* **AC.5.2:** NIST AI RMF MEASURE; OWASP LLM Top 10 (2025) LLM03.
* **AC.5.3:** ISO/IEC 27001:2022 A.8.15 (Logging); NIST AI 600-1 MEASURE; ISO/IEC 42001 (traceability).

---

## AC.6 Ciągłe doskonalenie na podstawie informacji zwrotnych, testowanie adwersarialne i dostrajanie modeli

Ciągłe zwiększanie bezpieczeństwa modeli, monitorowanie niekorzystnych zmian ich zachowania oraz regularne przeprowadzanie testów red team narzędzi AI. Testy te dotyczą samych narzędzi AI; bezpieczeństwo bazowych systemów i usług, od których narzędzia zależą, jest oceniane w ramach odrębnych programów.

<!-- markdownlint-disable MD013 -->
| # | Opis | Poziom |
| --- | --- | --- |
| **AC.6.1** | **Zweryfikuj, że** programiści i osoby dokonujące przeglądu kodu mogą zgłaszać sugestie niezapewniające bezpieczeństwa lub niezgodne z wymaganiami, a każde zgłoszenie jest monitorowane aż do jego rozstrzygnięcia, z powiązaniem zarówno z pierwotnym poleceniem i odpowiedzią, jak i z powstałymi na ich podstawie artefaktami. | 1 |
| **AC.6.2** | **Zweryfikuj, że** zagregowane informacje zwrotne są wykorzystywane do okresowego aktualizowania poleceń systemowych lub do generowania wspomaganego wyszukiwaniem (RAG) na podstawie zweryfikowanych zbiorów materiałów dotyczących bezpiecznego tworzenia kodu (OWASP Cheat Sheets, wewnętrzne standardy programowania). Jeżeli organizacja kontroluje infrastrukturę treningową modelu, wymagane jest również dostrajanie modelu na podstawie tego samego zbioru informacji zwrotnych. | 2 |
| **AC.6.3** | **Zweryfikuj, że** zaplanowane ćwiczenia red team są ukierunkowane na same narzędzia AI. Ćwiczenia obejmują bezpośrednie i pośrednie próby prompt injection, przeprowadzane za pośrednictwem realistycznych treści PR, Issue i komentarzy, zestawy ataków jailbreak oraz generowanie złośliwych ładunków ataków na łańcuch dostaw. Wykryte problemy są usuwane w ramach monitorowanych terminów SLA zależnych od poziomu ich krytyczności. | 2 |
| **AC.6.4** | **Zweryfikuj, że** zautomatyzowany system oceny z zamkniętą pętlą informacji zwrotnych uruchamia testy regresyjne po każdym dostrojeniu modelu, zmianie polecenia systemowego lub aktualizacji modelu. Przed wdrożeniem metryki bezpieczeństwa muszą osiągać wartości co najmniej tak dobre jak poprzednio przyjęte wartości referencyjne. | 3 |

**Powiązania i źródła:**

* **AC.6.1:** NIST AI RMF MANAGE; ISO/IEC 42001 Clause 10; OWASP SAMM Defect Management (DM).
* **AC.6.2:** OWASP LLM Top 10 (2025) LLM03; NIST SSDF PO.3.
* **AC.6.3:** MITRE ATLAS (Adversarial ML lifecycle); NIST AI 600-1 MEASURE 2.7; OWASP SAMM Security Testing (ST).
* **AC.6.4:** ISO/IEC 42001 Clause 9.1; NIST AI RMF MEASURE.

---

## AC.7 Infrastruktura i artefakty potoków CI/CD generowane przez AI

Kod infrastruktury, pliki przepływów pracy CI/CD, manifesty wdrożeniowe oraz artefakty polityk bezpieczeństwa mogą powodować szczególnie poważne konsekwencje, jeżeli zawierają błędy. Dlatego artefakty wygenerowane przez AI wymagają bardziej rygorystycznej walidacji niż zwykły kod aplikacji.

<!-- markdownlint-disable MD013 -->
| # | Opis | Poziom |
| --- | --- | --- |
| **AC.7.1** | **Zweryfikuj, że** artefakty wygenerowane lub zmodyfikowane przez AI są jednoznacznie oznaczane, a ich pochodzenie jest rejestrowane. Zakres obejmuje infrastrukturę jako kod (Terraform, CloudFormation, Pulumi, Bicep), pliki przepływów pracy CI/CD (GitHub Actions, GitLab CI, Jenkinsfile, Argo Workflows, Tekton), manifesty kontenerów i orkiestracji (Dockerfile, Kubernetes, Helm) oraz artefakty polityk bezpieczeństwa (IAM, OPA/Rego, NetworkPolicy, kontrolery dopuszczające). | 1 |
| **AC.7.2** | **Zweryfikuj, że** konfiguracje infrastruktury i potoków CI/CD wygenerowane przez AI wymagają przeglądu i zatwierdzenia przez człowieka, zanim zostaną uruchomione w jakimkolwiek środowisku innym niż samowystarczalne, izolowane środowisko sandbox. | 2 |
| **AC.7.3** | **Zweryfikuj, że** zmiany infrastruktury i przepływów pracy wygenerowane przez AI podlegają egzekwowaniu polityk zapisanych jako kod (OPA, Conftest, Checkov, tfsec, KICS, kube-linter), na poziomie co najmniej równie rygorystycznym jak zmiany przygotowane przez człowieka. Naruszenia polityk blokują dopuszczenie zmian do kolejnego etapu. | 2 |
| **AC.7.4** | **Zweryfikuj, że** zmiany konfiguracji mechanizmów wyzwalających potoki CI/CD o dużym wpływie wymagają zarówno kontroli dwuosobowej, jak i przeglądu przez zespół bezpieczeństwa, niezależnie od tego, kto lub co przygotowało zmianę. Zakres obejmuje zdarzenia GitHub Actions `pull_request_target` i `workflow_run`, etykiety samodzielnie utrzymywanych środowisk wykonawczych, sekcje `permissions:` przepływów pracy, polityki zaufania OIDC oraz mapowania sekretów do środowisk. | 2 |
| **AC.7.5** | **Zweryfikuj, że** mechanizmy wykrywania dryfu porównują wdrożoną infrastrukturę i aktualne konfiguracje przepływów pracy z podpisanymi kryptograficznie konfiguracjami referencyjnymi zawierającymi informację o udziale AI oraz generują alerty dotyczące wszelkich nieautoryzowanych modyfikacji. | 3 |

**Powiązania i źródła:**

* **AC.7.1:** OWASP CI/CD Top 10 CICD-SEC-05 (Insufficient PBAC); SLSA v1.2 Build Track provenance; NIST SSDF PW.1.
* **AC.7.2:** NIST SP 800-204D (Approval gating); OWASP CI/CD Top 10 CICD-SEC-01; ISO/IEC 27001:2022 A.8.32 (Change Management).
* **AC.7.3:** OWASP ASVS v5 V10 (CI/CD Deployment Security); OWASP CI/CD Top 10 CICD-SEC-07 (Insecure System Configuration); NIST SSDF PW.4.
* **AC.7.4:** OWASP CI/CD Top 10 CICD-SEC-01, CICD-SEC-02; GitHub Security Lab "Preventing pwn requests" series; NIST SP 800-204D (Pipeline governance).
* **AC.7.5:** NIST SP 800-204D (Continuous monitoring); ISO/IEC 27001:2022 A.8.19.

---

## AC.8 Ograniczenia dotyczące kontroli zmian wprowadzanych przez autonomicznych agentów

Autonomiczne agenty AI generujące kod lub konfigurację podlegają takiej samej zasadzie rozdzielenia obowiązków jak ludzie. Nie mogą zatwierdzać, scalać ani dopuszczać do wdrożenia własnych zmian. Ograniczenie to musi być egzekwowane zarówno na poziomie polityk, jak i zabezpieczeń technicznych.

<!-- markdownlint-disable MD013 -->
| # | Opis | Poziom |
| --- | --- | --- |
| **AC.8.1** | **Zweryfikuj, że** autonomiczne agenty nie mogą zatwierdzać, scalać, podpisywać ani wdrażać artefaktów, które same wygenerowały, a ograniczenie to jest egzekwowane przez system kontroli wersji, system CI oraz rejestr artefaktów. Sama polityka organizacyjna nie spełnia tego wymagania. | 1 |
| **AC.8.2** | **Zweryfikuj, że** systemy AI działają z wykorzystaniem tożsamości innych niż tożsamości użytkowników, o ograniczonym zakresie uprawnień (konta usług, tożsamości obciążeń, krótkotrwałe tokeny wydawane przez OIDC), a tożsamości te nie mogą służyć do samodzielnego przenoszenia wygenerowanych artefaktów między środowiskami. | 2 |
| **AC.8.3** | **Zweryfikuj, że** autonomiczne agenty nie mogą omijać zabezpieczeń branchy, obowiązkowych przeglądów, wymaganych kontroli statusu, obowiązku podpisywania commitów ani kolejek scalania zmian. Każda próba zmiany tych ustawień przez agenta powoduje wygenerowanie alertu bezpieczeństwa. | 2 |
| **AC.8.4** | **Zweryfikuj, że** zasada rozdzielenia obowiązków jest zachowywana na wszystkich etapach wprowadzania zmian wygenerowanych przez AI. Każdy etap (generowanie, przegląd, zatwierdzenie, wdrożenie) jest wykonywany przez odrębny podmiot, będący człowiekiem lub systemem. | 3 |

**Powiązania i źródła:**

* **AC.8.1:** OWASP Agentic Top 10 (2026) ASI03 (Identity and Privilege Abuse), ASI10 (Rogue Agents); OWASP ASVS v5 V10; NIST SP 800-53r5 AC-5 (Separation of Duties).
* **AC.8.2:** NIST SP 800-207 (Zero Trust Architecture); OWASP CI/CD Top 10 CICD-SEC-02; ISO/IEC 27001:2022 A.5.15 (Access Control).
* **AC.8.3:** OWASP CI/CD Top 10 CICD-SEC-01; GitHub Docs (Branch protection rules and rulesets); OWASP Agentic Top 10 (2026) ASI03.
* **AC.8.4:** NIST SSDF PO.2; ISO/IEC 27001:2022 A.5.3; NIST SP 800-53r5 AC-5.

---

## AC.9 Weryfikacja pochodzenia artefaktów AI przed wdrożeniem

Potoki wdrażania i dopuszczania artefaktów do kolejnych środowisk muszą weryfikować ich pochodzenie kryptograficzne oraz historię generowania, zanim pozwolą na dalsze wykorzystanie artefaktu.

<!-- markdownlint-disable MD013 -->
| # | Opis | Poziom |
| --- | --- | --- |
| **AC.9.1** | **Zweryfikuj, że** artefakty wygenerowane przez AI zawierają podpisane kryptograficznie metadane pochodzenia i generowania (atestacje pochodzenia in-toto lub SLSA, wpisy AI BOM), identyfikujące system AI, który je wytworzył, kontekst generowania, uczestniczące w procesie osoby oraz powiązane zapisy audytowe. | 2 |
| **AC.9.2** | **Zweryfikuj, że** przed dopuszczeniem artefaktów wygenerowanych przez AI do kolejnego etapu procesu wdrażania potoki wdrożeniowe sprawdzają obecność, podpis oraz integralność metadanych pochodzenia i generowania za pomocą zaufanego mechanizmu weryfikującego (Sigstore/cosign, weryfikacja in-toto). | 3 |
| **AC.9.3** | **Zweryfikuj, że** artefakty pozbawione wymaganych informacji o pochodzeniu i generowaniu, podpisane niezaufanymi kluczami lub wytworzone przez niezatwierdzony system AI bądź w niezatwierdzonym środowisku są odrzucane podczas wdrażania i kierowane do kwarantanny w celu przeprowadzenia przeglądu. | 3 |

**Powiązania i źródła:**

* **AC.9.1:** SLSA v1.2 (Provenance attestations); CycloneDX ML-BOM; in-toto Attestation Framework.
* **AC.9.2:** SLSA v1.2 (Verification Summary Attestations); Sigstore/cosign (Signature verification); OWASP SCVS.
* **AC.9.3:** SLSA v1.2 (Verifier requirements); NIST SP 800-204D (Promotion gating).

---

## AC.10 Kompletność i walidacja ścieżki audytowej generowania

Artefakty wygenerowane przez AI muszą posiadać kompletne i spójne zapisy dotyczące pochodzenia i procesu generowania, zweryfikowane przed integracją lub wdrożeniem. Jest to istotne, ponieważ egzekwowanie polityk dotyczących śledzenia pochodzenia działa prawidłowo tylko wtedy, gdy zarejestrowane informacje są kompletne i spójne. Brakujące pola lub sprzeczności między zapisanymi wartościami mogą uniemożliwić wykrycie nieprawidłowości i spowodować luki w egzekwowaniu zabezpieczeń. Dlatego śledzenie pochodzenia stanowi tutaj samodzielny wymóg, a jego poprawność jest weryfikowana przed zaakceptowaniem artefaktu.

<!-- markdownlint-disable MD013 -->
| # | Opis | Poziom |
| --- | --- | --- |
| **AC.10.1** | **Zweryfikuj, że** artefakty wygenerowane przez AI zawierają wymagane pola opisujące pochodzenie i generowanie: tożsamość oraz wersję modelu, tożsamość narzędzia lub agenta, kontekst generowania, skrót kryptograficzny polecenia, informacje o udziale człowieka, identyfikatory sesji i identyfikatory korelacji. | 1 |
| **AC.10.2** | **Zweryfikuj, że** metadane pochodzenia i generowania są sprawdzane pod kątem kompletności i spójności: nie zawierają brakujących ani niejednoznacznych pól, wartości są normalizowane do jednej reprezentacji, a łańcuch podpisów można poprawnie zweryfikować aż do zaufanego korzenia łańcucha zaufania. | 2 |
| **AC.10.3** | **Zweryfikuj, że** artefakty o niekompletnych, niespójnych lub niemożliwych do zweryfikowania metadanych pochodzenia i generowania są odrzucane przed scaleniem lub wdrożeniem, a zdarzenia odrzucenia są rejestrowane w celu analizy trendów. Odrzucenie następuje po stronie mechanizmu weryfikującego, na podstawie modelu atestacji lub dowodu określonego w SLSA oraz kryteriów weryfikacji zawartych w ISO/IEC 42001. | 3 |

**Powiązania i źródła:**

* **AC.10.1:** CycloneDX ML-BOM schema; NIST SP 800-218A (Generative AI provenance); ISO/IEC 42001 Clause 7.5.
* **AC.10.2:** OWASP SCVS (Provenance and Pedigree); SLSA v1.2 VSA verification.
* **AC.10.3:** SLSA v1.2 (Verifier-side enforcement); ISO/IEC 42001 Clause 9.

---

## AC.11 Zabezpieczanie botów AI do przeglądu kodu i asystentów programistycznych

Boty AI do przeglądu kodu, boty komentujące PR, asystenci korzystający z MCP (Model Context Protocol) oraz asystenci programistyczni zintegrowani z IDE mogą otrzymywać niezaufane treści pochodzące z repozytorium. Obejmują one różnice między wersjami kodu w PR, opisy, komentarze, zgłoszenia Issue oraz wszelkie pliki przepływów pracy dostarczane przez forki. Ta kategoria dotyczy sytuacji, w której atakujący wykorzystuje jedną z tych powierzchni ataku, aby skłonić agenta AI działającego po stronie obrońcy do zatwierdzenia ataku na łańcuch dostaw, zignorowania go lub aktywnego wsparcia.

> **Powiązanie z AISVS C2.1, C9.3 i C9.5:** Wymagania od AC.11.1 do AC.11.5 stanowią zastosowanie trzech grup zabezpieczeń AISVS do szczególnego przypadku botów AI do przeglądu kodu i asystentów działających na niezaufanych treściach PR. Są to C2.1 (Prompt Injection Defenses), C9.3 (Component Isolation and Tool Authorization) oraz C9.5 (Agent Authorization, Delegation, and Continuous Enforcement). Niniejszy dodatek przedstawia je ponownie, uzupełniając o wytyczne dotyczące botów. Zasada liczenia niezgodności pozostaje taka sama jak w pozostałych częściach dokumentu: ustalenie stanowi dodatkową lukę, której nie wykryto podczas weryfikacji odpowiedniego rozdziału, albo zostało już uwzględnione w tym rozdziale. Nie należy liczyć go dwukrotnie.

<!-- markdownlint-disable MD013 -->
| # | Opis | Poziom |
| --- | --- | --- |
| **AC.11.1** | **Zweryfikuj, że** boty AI do przeglądu kodu i asystenci traktują wszystkie treści pochodzące z PR (różnice między wersjami kodu, tytuł, opis, komentarze, zawartość plików, komunikaty commitów i powiązane zewnętrzne adresy URL) jako niezaufane dane wejściowe oraz stosują zabezpieczenia AISVS C2.1 przed prompt injection: egzekwowanie hierarchii instrukcji, oczyszczanie treści i wykrywanie pośredniego prompt injection. | 1 |
| **AC.11.2** | **Zweryfikuj, że** integralność poleceń systemowych i konfiguracji polityk botów AI do przeglądu kodu oraz asystentów jest sprawdzana podczas ich ładowania (podpisy kryptograficzne, powiązanie z konkretną wartością skrótu kryptograficznego), a żadna treść repozytorium, zawartość brancha, zmienna środowiskowa pochodząca z PR ani inne dane kontrolowane przez użytkownika nie mogą ich modyfikować. | 1 |
| **AC.11.3** | **Zweryfikuj, że** boty AI do przeglądu kodu i asystenci generują wyłącznie ustrukturyzowane dane wyjściowe zgodne ze zweryfikowanym schematem (JSON z listą dozwolonych pól i działań). Wszelkie dane wyjściowe w postaci swobodnego tekstu są traktowane jako niezaufane i nigdy nie są wykonywane jako polecenie, zapytanie, fragment skryptu powłoki ani krok przepływu pracy. | 1 |
| **AC.11.4** | **Zweryfikuj, że** boty AI do przeglądu kodu i asystenci działają w izolowanych sieciowo środowiskach sandbox z minimalnymi uprawnieniami: dedykowana przestrzeń nazw, domyślna blokada wychodzącego ruchu sieciowego z listą dozwolonych zatwierdzonych interfejsów API, brak zamontowanych sekretów repozytorium i wyłącznie krótkotrwałe dane uwierzytelniające. | 2 |
| **AC.11.5** | **Zweryfikuj, że** każde uprzywilejowane działanie dostępne dla bota (zatwierdzanie PR, scalanie zmian, nadawanie etykiet, odrzucanie wyników przeglądów, publikowanie komentarzy poza jego środowiskiem sandbox, wywoływanie narzędzi zewnętrznych) przechodzi przez odrębny, audytowany mechanizm autoryzacji. Decyzję podejmuje silnik polityk, a nie LLM. | 2 |
| **AC.11.6** | **Zweryfikuj, że** boty AI do przeglądu kodu i asystenci rejestrują wszystkie polecenia (wraz z kontekstem pochodzącym ze źródeł zewnętrznych), wywołania narzędzi i dane wyjściowe w magazynie umożliwiającym wykrycie nieautoryzowanych modyfikacji. Wzorce wychodzącego ruchu sieciowego (adresy URL, adresy IP, zapytania DNS, rozmiary przesyłanych danych) są stale monitorowane pod kątem oznak eksfiltracji, a alerty uwzględniają szczególnie miejsca docelowe takie jak webhooki, serwisy do wklejania tekstu oraz usługi przechowywania i udostępniania danych. | 2 |
| **AC.11.7** | **Zweryfikuj, że** boty AI do przeglądu kodu działają w trybie analizy bez uprawnień do wprowadzania zmian (shadow mode), bez uprawnień i wyłącznie z dostępem do odczytu, podczas obsługi niezaufanych PR pochodzących z forków. W tym trybie ograniczona jest możliwość generowania komentarzy zawierających kod bezpośrednio przy jego fragmentach, a uprzywilejowane interakcje z przepływami pracy są zabronione, dopóki opiekun repozytorium nie zatwierdzi wstępnej weryfikacji osoby wnoszącej wkład po raz pierwszy. | 2 |
| **AC.11.8** | **Zweryfikuj, że** boty AI do przeglądu kodu i asystenci podlegają ciągłym testom adwersarialnym: zbiory przypadków pośredniego prompt injection są odtwarzane wobec botów za pośrednictwem symulowanych PR, Issue i komentarzy. Skuteczność wykrywania jest monitorowana w czasie, a regresja blokuje aktualizację modelu lub polecenia, która ją spowodowała. | 3 |

**Powiązania i źródła:**

* **AC.11.1:** AISVS C2.1; OWASP LLM Top 10 (2025) LLM01; OWASP Agentic Top 10 (2026) ASI01, ASI06.
* **AC.11.2:** AISVS C2.1; OWASP LLM Top 10 (2025) LLM01; OWASP Agentic Top 10 (2026) ASI01.
* **AC.11.3:** AISVS C7.1; OWASP LLM Top 10 (2025) LLM05; OWASP Agentic Top 10 (2026) ASI02, ASI05.
* **AC.11.4:** AISVS C9.3; OWASP Agentic Top 10 (2026) ASI02, ASI03, ASI05; NIST SP 800-204D (Workload isolation).
* **AC.11.5:** AISVS C9.5, C5.2.5; OWASP ASVS v5 V4 (Access Control); OWASP Agentic Top 10 (2026) ASI02, ASI03.
* **AC.11.6:** OWASP ASVS v5 V8 (Logging & Error Handling); OWASP LLM Top 10 (2025) LLM02; ISO/IEC 27001:2022 A.8.15, A.8.16.
* **AC.11.7:** GitHub Security Lab "Preventing pwn requests" series (Parts 1-4); OWASP Agentic Top 10 (2026) ASI01, ASI03, ASI09; OWASP CI/CD Top 10 CICD-SEC-01.
* **AC.11.8:** MITRE ATLAS (Indirect prompt injection); AISVS C2.1, C11.1; OWASP SAMM Security Testing (ST).

---

## AC.12 Zabezpieczenia potoków CI/CD związane z wykorzystaniem AI

Ta kategoria obejmuje dwa rodzaje zabezpieczeń potoków CI/CD: zabezpieczenia, których zastosowanie staje się konieczne w związku z wykorzystaniem AI, oraz zabezpieczenia, których skuteczność może zostać naruszona wskutek wykorzystania AI. Ogólne zasady zabezpieczania CI/CD pozostają poza zakresem tej kategorii, ponieważ omówiono je w innych dokumentach. Krótkotrwałe dane uwierzytelniające, przypisywanie akcji do niezmiennych wersji, ochrona branchy, atestacje pochodzenia SLSA Build Track L3 oraz zatwierdzanie wdrożeń produkcyjnych przez wiele osób są objęte wymaganiami OWASP ASVS v5 V10, OWASP Top 10 CI/CD Security Risks (od CICD-SEC-01 do CICD-SEC-10), NIST SP 800-204D i SLSA v1.2. Organizacje wdrażające zabezpieczenia stosują te wymagania podstawowe i weryfikują ich spełnienie zgodnie z odpowiednimi standardami źródłowymi. Niniejszy dodatek nie powtarza tej oceny.

<!-- markdownlint-disable MD013 -->
| # | Opis | Poziom |
| --- | --- | --- |
| **AC.12.1** | **Zweryfikuj, że** przepływy pracy uruchamiane przez niezaufane zmiany (GitHub Actions `pull_request_target`, `workflow_run` oraz równoważne mechanizmy uwzględniające forki w innych systemach CI) nigdy nie pobierają, nie budują, nie testują ani w żaden inny sposób nie wykonują niezaufanego kodu w kontekście zapewniającym uprawnienia zapisu do repozytorium lub dostęp do sekretów repozytorium, organizacji, rejestrów pakietów, chmury albo wdrożeń. Jeżeli wymagany jest kolejny etap uprzywilejowany, niezaufana zmiana jest najpierw przetwarzana w nieuprzywilejowanym przepływie pracy `pull_request`, a do odrębnego następczego uprzywilejowanego przepływu pracy przekazywane są wyłącznie zweryfikowane artefakty traktowane jako dane, bez wykonywania ich zawartości. | 1 |
| **AC.12.2** | **Zweryfikuj, że** sekrety, dane uwierzytelniające i tokeny zadań potoków nie są utrwalane w obszarach roboczych przetwarzających niezaufany kod utworzony lub zmodyfikowany przy udziale AI albo pochodzący z forków. Na przykład tam, gdzie platforma to obsługuje, podczas pobierania repozytorium należy ustawić `persist-credentials: false` oraz usunąć dane uwierzytelniające z pamięci podręcznych środowisk wykonawczych CI przed uruchomieniem narzędzi AI. | 1 |
| **AC.12.3** | **Zweryfikuj, że** sekrety nie są udostępniane przepływom pracy wykonującym kod pochodzący z forków lub od osób wnoszących wkład po raz pierwszy. Reguły ochrony środowisk (lub odpowiednie mechanizmy platformy, takie jak chronione zmienne i zatwierdzanie wdrożeń) wymagają ręcznego zatwierdzenia przed uruchomieniem jakiegokolwiek zadania mającego dostęp do sekretów w odniesieniu do takich zmian. Zabezpieczenie to uzupełnia AC.11.7 i AC.13.2. Egzekwowanie ograniczeń na poziomie bota zgodnie z AC.11.7 nie zastępuje wymaganego tutaj egzekwowania na poziomie platformy. | 1 |
| **AC.12.4** | **Zweryfikuj, że** samodzielnie utrzymywane lub trwałe środowiska wykonawcze używane przez narzędzia AI są efemeryczne (niszczone po każdym zadaniu), podlegają segmentacji sieciowej i są odizolowane od produkcyjnych danych uwierzytelniających. Trwałe lub długotrwale działające środowiska wykonawcze w żadnych okolicznościach nie przetwarzają PR pochodzących z forków ani niezaufanych artefaktów wygenerowanych przez AI. | 2 |
| **AC.12.5** | **Zweryfikuj, że** zmiany plików definiujących przepływy pracy (`.github/workflows/*`, `.gitlab-ci.yml`, `Jenkinsfile`, Argo, Tekton i odpowiedników) są wykrywane w każdym PR i kierowane do rozszerzonego procesu przeglądu obejmującego specjalistę ds. bezpieczeństwa, niezależnie od autora zmiany i tego, czy wykorzystano AI. Agentom AI nie wolno przyznawać uprawnień umożliwiających pominięcie tego przeglądu. | 2 |
| **AC.12.6** | **Zweryfikuj, że** dzienniki audytowe potoków (uruchomienia przepływów pracy, dostęp do sekretów, rejestracja środowisk wykonawczych, nadawanie uprawnień, wydawanie tokenów OIDC) są przesyłane w czasie rzeczywistym do scentralizowanego systemu monitorowania bezpieczeństwa. Reguły wykrywania są dostosowane do wzorców zagrożeń związanych z wykorzystaniem AI: masowego tworzenia PR przez nowe konta, modyfikowania plików przepływów pracy w PR pochodzących z forków, nieoczekiwanego dostępu do sekretów z grup środowisk wykonawczych AI oraz nietypowego ruchu wychodzącego (webhooki, serwisy do wklejania tekstu i usługi udostępniania danych) generowanego przez obciążenia AI. | 2 |
| **AC.12.7** | **Zweryfikuj, że** artefakty wytworzone przez niezaufane przepływy pracy PR są traktowane wyłącznie jako niezaufane dane, bez wykonywania ich zawartości, podczas przetwarzania ich przez kolejny uprzywilejowany przepływ pracy. Uprzywilejowany przepływ pracy nigdy nie wykonuje plików binarnych, skryptów, pakietów, zawartości pamięci podręcznych ani wygenerowanych fragmentów przepływów pracy pochodzących z niezaufanej zmiany. | 2 |
| **AC.12.8** | **Zweryfikuj, że** usunięcie podatności w przepływie pracy obejmuje również unieważnienie lub ponowną walidację wszystkich PR otwartych przed wdrożeniem poprawki. Bez tego działania późniejszy commit do tego samego PR może spowodować wykonanie nieaktualnej definicji przepływu pracy i obejście poprawki. | 2 |

**Powiązania i źródła:**

* **AC.12.1:** OWASP CI/CD Top 10 CICD-SEC-01, CICD-SEC-04; GitHub Security Lab "Preventing pwn requests" series; NIST SP 800-204D (Pipeline isolation).
* **AC.12.2:** OWASP CI/CD Top 10 CICD-SEC-02, CICD-SEC-06; GitHub Docs (Automatic token authentication and permissions); NIST SP 800-53r5 AC-6 (Least Privilege).
* **AC.12.3:** OWASP CI/CD Top 10 CICD-SEC-01; GitHub Docs (Approving workflow runs from public forks; Protected environments); GitLab Docs (Protected variables).
* **AC.12.4:** OWASP CI/CD Top 10 CICD-SEC-06; NIST SP 800-204D (Runner isolation); ISO/IEC 27001:2022 A.8.22 (Segregation of Networks).
* **AC.12.5:** OWASP CI/CD Top 10 CICD-SEC-01; NIST SSDF PW.7; ISO/IEC 27001:2022 A.8.32.
* **AC.12.6:** OWASP ASVS v5 V8 (Logging); OWASP CI/CD Top 10 CICD-SEC-10 (Insufficient Logging and Visibility); ISO/IEC 27001:2022 A.8.16.
* **AC.12.7:** GitHub Security Lab "Preventing pwn requests" series; OWASP CI/CD Top 10 CICD-SEC-01; NIST SP 800-204D (Cross-workflow trust boundaries).
* **AC.12.8:** GitHub Security Lab "Preventing pwn requests" Part 4 (Alvaro Munoz, 2025); OWASP CI/CD Top 10 CICD-SEC-01; NIST SSDF RV.1.

---

## AC.13 Wykrywanie adwersarialnego wykorzystania AI w przychodzących zmianach

Poprzednie kategorie koncentrowały się na ochronie własnych systemów AI przed nadużyciami. Ta kategoria przedstawia odwrotną perspektywę: AI znajduje się po stronie atakującego, a celem obrony jest identyfikowanie oznak ataku w przychodzących zmianach i treściach. Istotnym scenariuszem zagrożenia jest wykorzystywanie AI przez atakującego do prowadzenia masowych kampanii opartych na tworzeniu forków i zgłaszaniu PR, zawierających złośliwe ładunki dostosowane do konkretnego repozytorium.

<!-- markdownlint-disable MD013 -->
| # | Opis | Poziom |
| --- | --- | --- |
| **AC.13.1** | **Zweryfikuj, że** mechanizmy analizy częstotliwości wnoszenia zmian i reputacji autorów oznaczają anomalie: masowe tworzenie PR z nowo utworzonych kont, skoordynowane tworzenie forków bezpośrednio przed zgłoszeniem PR, liczby PR niezgodne z typową aktywnością człowieka oraz ponowne wykorzystywanie podobnych wzorców złośliwych ładunków w niepowiązanych repozytoriach. | 1 |
| **AC.13.2** | **Zweryfikuj, że** PR pochodzące od osób wnoszących wkład po raz pierwszy lub posiadających niską reputację wymagają zatwierdzenia przez opiekuna repozytorium, zanim zostaną przetworzone przez jakikolwiek uprzywilejowany przepływ pracy. Do takich przepływów należą boty AI do przeglądu kodu, zadania mające dostęp do sekretów i wywołania integracji zewnętrznych. | 1 |
| **AC.13.3** | **Zweryfikuj, że** automatyczne kontrole w potokach obsługujących PR wykrywają znane oznaki złośliwych ładunków wygenerowanych przez LLM lub z ich pomocą: nazwy zależności mogące zostać pomylone z nazwami w rejestrach lub wykorzystujące typosquatting, odwołania do pakietów nieistniejących w żadnej opublikowanej wersji oraz zależności, których daty utworzenia, pierwszej publikacji lub zmiany opiekuna są nietypowe w kontekście danego PR. | 2 |
| **AC.13.4** | **Zweryfikuj, że** reguły wykrywania są mapowane na MITRE ATT&CK (T1195 Supply Chain Compromise i podtechniki związane z CI/CD) oraz techniki MITRE ATLAS, utrzymywane z myślą o analizie przychodzących zmian i poddawane przeglądowi w świetle aktualnych informacji o zagrożeniach. | 2 |
| **AC.13.5** | **Zweryfikuj, że** potwierdzone lub ocenione z dużą pewnością złośliwe zmiany powodują automatyczne uruchomienie działań ograniczających skutki incydentu: zablokowanie PR, poddanie forka kwarantannie, zawieszenie autora zmian, powiadomienie opiekunów repozytorium i zablokowanie modyfikacji powiązanych plików przepływów pracy. Wyniki analizy i klasyfikacji zgłoszeń są wykorzystywane do doskonalenia reguł wykrywania. | 3 |
| **AC.13.6** | **Zweryfikuj, że** analiza PR obejmuje profilowanie strukturalne AST oraz heurystyki stylometryczne lub oparte na entropii, dostosowane do identyfikowania wzorców kodu generowanego przez LLM. Metody wykrywania w tej kategorii nadal się rozwijają, dlatego zamiast wysoce precyzyjnego automatycznego wykrywania dopuszcza się zabezpieczenia kompensacyjne: obowiązkowy przegląd przez człowieka oznaczonych PR, uruchamianie podejrzanych ładunków w środowisku sandbox oraz odroczenie scalania zmian do czasu uzyskania dodatkowych przesłanek. | 3 |

**Powiązania i źródła:**

* **AC.13.1:** OWASP CI/CD Top 10 CICD-SEC-01; NIST AI RMF MANAGE; MITRE ATLAS (Reconnaissance).
* **AC.13.2:** GitHub Docs (Approving workflow runs from public forks); OWASP CI/CD Top 10 CICD-SEC-01; NIST SSDF PW.4.
* **AC.13.3:** OWASP LLM Top 10 (2025) LLM03; OWASP CI/CD Top 10 CICD-SEC-03 (Dependency Chain Abuse); NIST SSDF PW.4.
* **AC.13.4:** MITRE ATT&CK T1195; MITRE ATLAS (Technique catalogue); OWASP SAMM Threat Assessment (TA).
* **AC.13.5:** NIST AI RMF MANAGE; ISO/IEC 27001:2022 A.5.25 (Assessment of Information Security Events); OWASP SAMM Incident Management (IM).
* **AC.13.6:** MITRE ATLAS (Adversarial ML output detection, research-edge); OWASP LLM Top 10 (2025) LLM03; NIST SSDF PW.8.

---

## AC.14 Ograniczanie skutków naruszeń bezpieczeństwa i automatyczne działania naprawcze

Incydentów nie zawsze da się uniknąć. W przypadku podejrzenia lub potwierdzenia naruszenia bezpieczeństwa związanego z AI (bota poddanego atakowi prompt injection, wycieku sekretu CI lub złośliwego artefaktu wygenerowanego przez AI i włączonego do procesu budowania) celem jest ograniczenie szkód i skrócenie czasu przywracania działania systemu.

<!-- markdownlint-disable MD013 -->
| # | Opis | Poziom |
| --- | --- | --- |
| **AC.14.1** | **Zweryfikuj, że** istnieje procedura reagowania na incydenty dotyczące naruszenia bezpieczeństwa potoków wykorzystujących AI. Musi ona obejmować co najmniej: unieważnienie danych uwierzytelniających agentów AI, rotację wszystkich sekretów wykorzystanych lub dostępnych podczas naruszonego uruchomienia przepływu pracy, poddanie skompromitowanych artefaktów kwarantannie, powiadomienie odbiorców korzystających z tych artefaktów, powiadomienie organów regulacyjnych, gdy jest to wymagane, oraz zachowanie poleceń, odpowiedzi i dzienników audytowych do analizy śledczej. | 1 |
| **AC.14.2** | **Zweryfikuj, że** każdy sekret, który był wykorzystywany lub dostępny podczas uruchomienia przepływu pracy powiązanego z podejrzanym PR, zdarzeniem prompt injection lub anomalią agenta AI, jest automatycznie poddawany rotacji, a podmioty odpowiedzialne za wydawanie danych uwierzytelniających i poświadczeń w systemach podrzędnych (IAM chmury, rejestry pakietów, podmioty zarządzające kluczami podpisującymi) są informowane o rotacji. | 1 |
| **AC.14.3** | **Zweryfikuj, że** tożsamości agentów AI (klucze, tokeny, przyznane relacje zaufania OIDC) mogą być szybko unieważniane i poddawane kwarantannie, a docelowy czas unieważnienia uprawnień lub poświadczeń został udokumentowany i jest testowany co najmniej raz w roku. | 2 |
| **AC.14.4** | **Zweryfikuj, że** podczas reagowania na incydenty wykorzystywane są informacje o pochodzeniu artefaktów z procesu budowania oraz zapisy AI BOM w celu zidentyfikowania wszystkich artefaktów powstałych na dalszych etapach przy użyciu podejrzanego agenta AI lub naruszonego uruchomienia potoku, tak aby można było precyzyjnie określić zakres wycofania, ponownego zbudowania lub kwarantanny. | 2 |
| **AC.14.5** | **Zweryfikuj, że** automatyczne działania naprawcze są testowane co najmniej raz w roku podczas ćwiczeń symulacyjnych przy stole (tabletop) lub ćwiczeń praktycznych z rzeczywistym wykonaniem działań reagowania (live-fire). Scenariusze obejmują bota do przeglądu kodu poddanego atakowi prompt injection, eksfiltrację sekretów za pośrednictwem PR pochodzącego z forka oraz złośliwy plik przepływu pracy wygenerowany przez AI. | 3 |

**Powiązania i źródła:**

* **AC.14.1:** ISO/IEC 27001:2022 A.5.24, A.5.26; NIST AI RMF MANAGE; OWASP SAMM Incident Management (IM).
* **AC.14.2:** OWASP ASVS v5 V6 (Cryptography), V14; OWASP CI/CD Top 10 CICD-SEC-06; NIST SSDF RV.2.
* **AC.14.3:** AISVS C9.4 (Agent and Orchestrator Identity); NIST SP 800-207 (Zero Trust Architecture); ISO/IEC 27001:2022 A.5.18 (Access Rights).
* **AC.14.4:** OWASP SCVS (Bill-of-materials analysis); CycloneDX ML-BOM tracing; NIST SSDF RV.1.
* **AC.14.5:** NIST SSDF RV.1; ISO/IEC 27001:2022 A.5.28 (Collection of Evidence); OWASP SAMM Incident Management (IM).
