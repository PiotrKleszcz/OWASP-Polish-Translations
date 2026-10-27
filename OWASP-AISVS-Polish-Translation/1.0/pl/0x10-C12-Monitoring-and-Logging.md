
# C12 Monitorowanie, rejestrowanie zdarzeń i wykrywanie anomalii

## Cel zabezpieczeń

Niniejszy rozdział dotyczy zapewnienia możliwości obserwowania w czasie rzeczywistym oraz prowadzenia analizy śledczej tego, jakie informacje model i pozostałe komponenty AI otrzymują, jakie działania wykonują i jakie dane zwracają, aby umożliwić wykrywanie oraz wstępną ocenę zagrożeń charakterystycznych dla systemów AI.

---

## C12.1 Rejestrowanie żądań i odpowiedzi

Żądania i odpowiedzi systemów AI muszą być rejestrowane w celu utworzenia ścieżki audytowej i wsparcia reagowania na incydenty.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------------------------------- | :---: |
| **12.1.1** | **Zweryfikuj, że** interakcje z systemem AI są rejestrowane wraz z kontekstem sesji oraz telemetrią charakterystyczną dla AI. | 1 |
| **12.1.2** | **Zweryfikuj, że** decyzje dotyczące filtrowania treści pod kątem bezpieczeństwa i stosowania polityk są rejestrowane z poziomem szczegółowości wystarczającym do przeprowadzania audytów, diagnozowania błędów i analiz śledczych systemów moderacji treści. | 2 |
| **12.1.3** | **Zweryfikuj, że** wpisy dziennika dotyczące zdarzeń wnioskowania AI są zgodne z ustrukturyzowanym, interoperacyjnym schematem obejmującym co najmniej identyfikator modelu, liczbę wykorzystanych tokenów (wejściowych i wyjściowych), nazwę dostawcy oraz rodzaj operacji. | 2 |
| **12.1.4** | **Zweryfikuj, że** zdarzenia pobierania danych przez potok RAG są rejestrowane wraz z zapytaniem, pobranymi dokumentami oraz źródłem wiedzy. | 2 |

---

## C12.2 Wykrywanie zagrożeń i generowanie alertów

Wzorce ataków charakterystycznych dla AI (jailbreak, prompt injection, ekstrakcja modelu, ataki wieloetapowe wykorzystujące przebieg konwersacji oraz ukryte kanały komunikacji wykorzystujące punkty końcowe LLM) muszą być wykrywane, a zdarzenia bezpieczeństwa wzbogacane o kontekst właściwy dla AI, aby systemy wykrywania zagrożeń i reagowania na nie mogły podejmować odpowiednie działania.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------------------------------- | :---: |
| **12.2.1** | **Zweryfikuj, że** system wykrywa znane wzorce ataków jailbreak (przełamywania zabezpieczeń modelu), próby prompt injection (wstrzykiwania poleceń) oraz adwersarialne dane wejściowe i generuje odpowiednie alerty. | 1 |
| **12.2.2** | **Zweryfikuj, że** mechanizmy wykrywania anomalii behawioralnych identyfikują nietypowe wzorce konwersacji, nadmierną liczbę ponawianych prób lub zachowania polegające na sondowaniu systemu. | 2 |
| **12.2.3** | **Zweryfikuj, że** niestandardowe reguły wykrywają wzorce zagrożeń charakterystyczne dla AI, obejmujące skoordynowane próby jailbreak, prompt injection oraz próby ekstrakcji polecenia systemowego. | 2 |
| **12.2.4** | **Zweryfikuj, że** zdarzenia alertowe dotyczące prób ekstrakcji zawierają metadane zapytań związanych z podejrzaną aktywnością, umożliwiające prowadzenie dochodzenia. | 2 |
| **12.2.5** | **Zweryfikuj, że** wykorzystanie tokenów jest monitorowane z możliwością szczegółowego przypisania do użytkownika, sesji, punktu końcowego określonej funkcji oraz zespołu lub przestrzeni roboczej. | 2 |
| **12.2.6** | **Zweryfikuj, że** ruch sieciowy interfejsów API modeli LLM jest monitorowany pod kątem wskaźników występowania ukrytych kanałów komunikacji oraz charakterystycznych sygnatur komunikacyjnych w celu identyfikowania złośliwego oprogramowania i aktywności typu command-and-control (C2, komunikacja ze złośliwym oprogramowaniem i sterowanie nim). | 3 |

---

## C12.3 Wykrywanie dryfu modelu, danych i wydajności

Dryf i pogarszanie się jakości danych wyjściowych modelu, rozkładów danych wejściowych oraz schematów danych muszą być monitorowane w celu identyfikowania regresji jakościowych i zmian zachowania istotnych z punktu widzenia bezpieczeństwa.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------------------------------- | :---: |
| **12.3.1** | **Zweryfikuj, że** mechanizmy wykrywania dryfu danych monitorują zmiany rozkładów danych wejściowych mogące wpływać na wydajność modelu, wykorzystując metody zweryfikowane statystycznie i dostosowane do rodzaju danych wejściowych (np. test KS lub PSI dla numerycznych cech danych tabelarycznych oraz metryki odległości osadzeń dla tekstu lub obrazów). | 1 |
| **12.3.2** | **Zweryfikuj, że** mechanizmy wykrywania halucynacji identyfikują i oznaczają dane wyjściowe modelu zawierające informacje niezgodne z faktami, niespójne lub sfabrykowane. | 2 |
| **12.3.3** | **Zweryfikuj, że** częstość występowania halucynacji jest monitorowana za pomocą metryk rejestrowanych w sposób ciągły jako szeregi czasowe, umożliwiających analizę trendów i wykrywanie utrzymującego się pogorszenia jakości modelu. | 2 |
| **12.3.4** | **Zweryfikuj, że** niewyjaśnione zmiany zachowania są odróżniane od stopniowego, oczekiwanego dryfu operacyjnego. | 3 |

---

## C12.4 Proaktywne monitorowanie zachowań istotnych dla bezpieczeństwa

Zagrożenia bezpieczeństwa wynikające z proaktywnych działań inicjowanych przez agentów muszą być wykrywane i eliminowane, między innymi poprzez walidację przed wykonaniem, analizę wzorców zachowania oraz prowadzenie ścieżek audytowych zatwierdzania działań o krytycznym znaczeniu dla bezpieczeństwa.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------------------------------- | :---: |
| **12.4.1** | **Zweryfikuj, że** mechanizmy wyzwalające autonomiczne działania obejmują proaktywną analizę wzorców zachowania, ocenę bezpieczeństwa oraz ocenę krajobrazu zagrożeń. | 2 |
| **12.4.2** | **Zweryfikuj, że** dzienniki audytowe rejestrują proaktywne działania o krytycznym znaczeniu dla bezpieczeństwa, w tym tożsamość osoby zatwierdzającej, znacznik czasu, parametry działania oraz wynik decyzji. | 2 |
| **12.4.3** | **Zweryfikuj, że** aktywacje mechanizmów awaryjnego zatrzymania (kill switch) oraz polecenia wymuszenia zmiany działania systemu (override) są rejestrowane. | 2 |

---

## C12.5 Audyt danych treningowych i cyklu życia modelu

Pochodzenie i historia zmian danych treningowych, artefaktów modeli oraz źródeł wiedzy muszą umożliwiać przeprowadzenie audytu na wszystkich etapach cyklu życia rozwoju systemu AI.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------------------------------- | :---: |
| **12.5.1** | **Zweryfikuj, że** śledzenie pochodzenia i przekształceń zbiorów danych obejmuje każdy zbiór danych oraz jego komponenty, w tym wszystkie przekształcenia, rozszerzenia i operacje scalania. | 1 |
| **12.5.2** | **Zweryfikuj, że** wszystkie działania związane z etykietowaniem danych są rejestrowane w dziennikach. | 1 |
| **12.5.3** | **Zweryfikuj, że** wszystkie zmiany modeli powodują utworzenie niezmiennych zapisów audytowych. | 2 |
| **12.5.4** | **Zweryfikuj, że** każdy dokument wprowadzany do systemu jest podczas zapisu oznaczany informacjami o źródle, tożsamości podmiotu dokonującego zapisu oraz znacznikiem czasu. | 2 |

---

## Źródła

* [OWASP Top 10 for LLM Applications 2025](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
* [MITRE ATLAS - Adversarial Threat Landscape for AI Systems](https://atlas.mitre.org/)
* [NIST AI Risk Management Framework (AI RMF 1.0)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)
* [OWASP Agentic AI Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)
* [Microsoft Agent Governance Toolkit](https://github.com/microsoft/agent-governance-toolkit)
* [NIST SP 800-207 Zero Trust Architecture](https://nvlpubs.nist.gov/nistpubs/specialpublications/NIST.SP.800-207.pdf)
