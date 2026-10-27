
# C9 Bezpieczeństwo orkiestracji i systemów agentowych

## Cel zabezpieczeń

Niniejszy rozdział dotyczy zapewnienia, aby systemy autonomiczne i wieloagentowe wykonywały wyłącznie działania autoryzowane, zamierzone i podlegające określonym ograniczeniom.

---

## C9.1 Budżety wykonania, kontrola pętli i mechanizmy circuit breaker

Rozszerzanie zakresu działania systemu w czasie wykonywania (rekurencja, współbieżność, koszty) musi podlegać ograniczeniom, a niekontrolowane działanie musi powodować bezpieczne zatrzymanie systemu.

| # | Opis | Poziom |
| :--: | --- | :---: |
| **9.1.1** | **Zweryfikuj, że** egzekwowane są limity zasobów oraz czasu wykonywania dla poszczególnych narzędzi (np. wykorzystania CPU, pamięci, przestrzeni dyskowej, wychodzącego ruchu sieciowego i czasu wykonania). | 1 |
| **9.1.2** | **Zweryfikuj, że** budżety poszczególnych wykonań (np. maksymalnej głębokości rekurencji, liczby wykorzystywanych tokenów i wydatków finansowych) są konfigurowane oraz egzekwowane przez środowisko wykonawcze. | 1 |
| **9.1.3** | **Zweryfikuj, że** istnieje mechanizm awaryjnego zatrzymania (kill switch) działający na poziomie całego zespołu agentów, umożliwiający zatrzymanie wszystkich aktywnych instancji agentów. | 2 |

---

## C9.2 Zatwierdzanie działań o dużym wpływie i kontrola ich nieodwracalności

Działania agentów wymagające podwyższonych uprawnień, mające duży wpływ lub trudne do odwrócenia muszą wymagać zatwierdzenia w zaufanych punktach kontrolnych wymagających zatwierdzenia.

| # | Opis | Poziom |
| :--: | --- | :---: |
| **9.2.1** | **Zweryfikuj, że** środowisko wykonawcze agenta blokuje wykonywanie działań wymagających podwyższonych uprawnień, mających duży wpływ lub nieodwracalnych do czasu otrzymania i zweryfikowania wyraźnej zgody człowieka. | 1 |
| **9.2.2** | **Zweryfikuj, że** żądania zatwierdzenia prezentują kompletne parametry działań w postaci kanonicznej, takie jak różnice między wersjami (diff), polecenia, odbiorcy, kwoty, zasoby i zakresy, bez obcinania danych ani niebezpiecznych przekształceń. | 2 |
| **9.2.3** | **Zweryfikuj, że** każdemu działaniu o dużym wpływie przypisano wiarygodną klasyfikację odwracalności, np. tylko do odczytu, odwracalne, odwracalne za pomocą mechanizmów zewnętrznych lub nieodwracalne. | 2 |
| **9.2.4** | **Zweryfikuj, że** środowisko wykonawcze agenta egzekwuje klasyfikacje odwracalności poprzez blokowanie działań, wymaganie zatwierdzenia lub nakładanie ograniczeń zależnie od wpływu działań i możliwości ich odwrócenia. | 2 |
| **9.2.5** | **Zweryfikuj, że** wszelkie możliwości samodzielnego modyfikowania działania systemu (np. przepisywanie poleceń, zmiany listy narzędzi, aktualizowanie parametrów) podlegają egzekwowalnym ograniczeniom. | 2 |
| **9.2.6** | **Zweryfikuj, że** systemy agentowe obejmują wspomaganą przez AI ocenę planowanych działań wysokiego ryzyka przed ich wykonaniem, która uzupełnia deterministyczny mechanizm kontroli zgodności z politykami, a nie go zastępuje. | 2 |
| **9.2.7** | **Zweryfikuj, że** mechanizm oceny wspomaganej przez AI jest chroniony przed manipulacją za pomocą adwersarialnych danych wejściowych i nie można go zastąpić ani ominąć za pomocą ataku prompt injection (wstrzykiwania poleceń). | 2 |
| **9.2.8** | **Zweryfikuj, że** zatwierdzenia są kryptograficznie powiązane z parametrami działania, tożsamością wnioskodawcy, kontekstem wykonania oraz unikalną, jednorazową wartością kryptograficzną nonce. | 3 |
| **9.2.9** | **Zweryfikuj, że** kryptograficzny materiał kluczowy lub poświadczenia wykorzystywane do wydawania zatwierdzeń są odizolowane od środowiska wykonawczego agenta. | 3 |
| **9.2.10** | **Zweryfikuj, że** mechanizmy zatwierdzania wieloetapowych lub wieloagentowych łańcuchów działań egzekwują klasyfikację odwracalności odpowiadającą działaniu o największym wpływie występującemu w dowolnym miejscu łańcucha. | 3 |

---

## C9.3 Izolacja komponentów i autoryzacja narzędzi

Wykonywanie i ładowanie narzędzi oraz wtyczek, a także przetwarzanie ich danych wyjściowych, musi podlegać ograniczeniom zapobiegającym nieautoryzowanemu dostępowi do systemu i niebezpiecznym skutkom ubocznym.

| # | Opis | Poziom |
| :--: | --- | :---: |
| **9.3.1** | **Zweryfikuj, że** każde narzędzie i każda wtyczka są uruchamiane w środowisku sandbox zgodnie z zasadą najmniejszych uprawnień lub w inny sposób izolowane od operacji modelu. | 1 |
| **9.3.2** | **Zweryfikuj, że** dane wyjściowe narzędzi są walidowane względem schematów. | 1 |
| **9.3.3** | **Zweryfikuj, że** manifesty narzędzi określają wymagane uprawnienia, limity zasobów oraz wymagania dotyczące walidacji danych wyjściowych. | 2 |
| **9.3.4** | **Zweryfikuj, że** środowisko wykonawcze egzekwuje uprawnienia, limity zasobów i wymagania dotyczące walidacji danych wyjściowych zadeklarowane w manifestach narzędzi. | 2 |
| **9.3.5** | **Zweryfikuj, że** komponenty przetwarzające niezaufane dane są odizolowane od mechanizmów wywoływania narzędzi, aby naruszenie bezpieczeństwa przetwarzania danych nie mogło prowadzić do nieautoryzowanego wywoływania narzędzi. | 2 |
| **9.3.6** | **Zweryfikuj, że** architektura systemu zapewnia rozdzielenie przetwarzania niezaufanych danych wyjściowych narzędzi od operacji wykonywanych przez agentów. | 2 |
| **9.3.7** | **Zweryfikuj, że** zasoby zewnętrzne wskazane w danych wyjściowych modelu są sprawdzane względem zatwierdzonej listy dozwolonych zasobów lub rejestru, zanim agent je zainstaluje lub wywoła. | 2 |
| **9.3.8** | **Zweryfikuj, że** naruszenia polityk powodują automatyczną izolację narzędzi. | 3 |

---

## C9.4 Tożsamość agentów i orkiestratorów

Musi istnieć możliwość przypisania każdego działania do jego wykonawcy oraz wykrywania każdej modyfikacji.

| # | Opis | Poziom |
| :--: | --- | :---: |
| **9.4.1** | **Zweryfikuj, że** każda instancja agenta ma unikalną tożsamość kryptograficzną i uwierzytelnia się wobec systemów wykorzystywanych na dalszych etapach przetwarzania jako samodzielny podmiot bezpieczeństwa (principal). | 2 |
| **9.4.2** | **Zweryfikuj, że** działania inicjowane przez agentów są kryptograficznie powiązane z każdym etapem łańcucha wykonania w celu zapewnienia niezaprzeczalności. | 2 |
| **9.4.3** | **Zweryfikuj, że** poświadczenia tożsamości agentów są rotowane zgodnie z określonym harmonogramem. | 3 |
| **9.4.4** | **Zweryfikuj, że** stan agenta utrwalany między kolejnymi wywołaniami jest chroniony pod względem integralności. | 3 |

---

## C9.5 Autoryzacja agentów, delegowanie zadań i ciągłe egzekwowanie uprawnień

Każde działanie musi być autoryzowane w momencie wykonania i podlegać ograniczeniom zakresu uprawnień.

| # | Opis | Poziom |
| :--: | --- | :---: |
| **9.5.1** | **Zweryfikuj, że** działania agentów są autoryzowane zgodnie ze szczegółowymi politykami egzekwowanymi przez środowisko wykonawcze, które ograniczają narzędzia dostępne dla agenta oraz wartości parametrów, jakie może on przekazywać. | 2 |
| **9.5.2** | **Zweryfikuj, że** gdy agent działa w imieniu użytkownika, środowisko wykonawcze przekazuje token chroniony pod względem integralności i mający ograniczony zakres uprawnień, który zawiera kontekst autoryzacji użytkownika i jest egzekwowany przy każdym kolejnym wywołaniu systemu. | 2 |
| **9.5.3** | **Zweryfikuj, że** wszystkie decyzje dotyczące kontroli dostępu są egzekwowane przez logikę aplikacji lub silnik polityk, a nigdy przez sam model AI. | 2 |
| **9.5.4** | **Zweryfikuj, że** sekrety i poświadczenia wymagane przez agenta w czasie wykonywania nie są ujawniane w kontekście dostępnym dla modelu, w tym w oknie kontekstowym, poleceniach systemowych ani parametrach wywołań narzędzi. | 2 |
| **9.5.5** | **Zweryfikuj, że** delegowanie zadań między agentami jest ograniczane przez jednoznacznie określoną politykę autoryzacji. | 2 |
| **9.5.6** | **Zweryfikuj, że** podczas długotrwałych sesji agentów aktualne polityki autoryzacji systemów backendowych są ponownie oceniane przy każdym działaniu wymagającym podwyższonych uprawnień. | 3 |

---

## C9.6 Zatrzymywanie systemu i kontrolowane ograniczanie funkcjonalności

Mechanizmy zatrzymywania systemu i kontrolowanego ograniczania funkcjonalności muszą pozostawać pod kontrolą człowieka, zachowywać niezawodność oraz być regularnie sprawdzane w praktyce.

| # | Opis | Poziom |
| :--: | --- | :---: |
| **9.6.1** | **Zweryfikuj, że** istnieje ręczny mechanizm awaryjnego zatrzymania (kill switch), umożliwiający natychmiastowe zatrzymanie wnioskowania modelu AI i generowania danych wyjściowych. | 1 |
| **9.6.2** | **Zweryfikuj, że** jeśli zatwierdzenie przez człowieka nie nastąpi w określonym czasie, system blokuje działanie oczekujące na zatwierdzenie. | 2 |
| **9.6.3** | **Zweryfikuj, że** polecenia awaryjnego zatrzymania są realizowane przez niezależny kanał komunikacyjny (out-of-band), odizolowany od środowiska wykonawczego agenta. | 3 |

---

## Źródła

* [OWASP Agentic AI Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)
* [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026)
* [OWASP LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)
* [NIST AI 100-1: AI Risk Management Framework (AI RMF 1.0)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)
* [Regulation (EU) 2024/1689 (EU AI Act), Article 14: Human Oversight](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
