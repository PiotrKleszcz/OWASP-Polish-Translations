
# C8 Bezpieczeństwo pamięci, osadzeń i wektorowych baz danych

## Cel zabezpieczeń

Niniejszy rozdział dotyczy zabezpieczania osadzeń i magazynów wektorowych, które pełnią funkcję częściowo trwałej i trwałej „pamięci” systemów AI wykorzystujących generowanie wspomagane wyszukiwaniem (Retrieval-Augmented Generation, RAG).

---

## C8.1 Kontrola dostępu do pamięci i indeksów RAG

Do każdej kolekcji wektorowej musi być stosowana szczegółowa kontrola dostępu oraz egzekwowanie ograniczeń zakresu podczas wykonywania zapytań.

| # | Opis | Poziom |
| :--: | --- | :---: |
| **8.1.1** | **Zweryfikuj, że** identyfikatory wektorów i przestrzenie nazw zapewniają unikalność w obrębie każdego dzierżawcy oraz zapobiegają kolizjom między dzierżawcami. | 1 |
| **8.1.2** | **Zweryfikuj, że** znaczniki metadanych dokumentów są niezmienne po ich pierwszym zapisaniu. | 2 |
| **8.1.3** | **Zweryfikuj, że** operacje pobierania danych egzekwują ograniczenia zakresu. | 2 |

---

## C8.2 Sanityzacja i walidacja osadzeń

Treści muszą być poddawane wstępnej kontroli przed wektoryzacją, a operacje zapisu do pamięci muszą być traktowane jako niezaufane dane wejściowe, aby zapobiegać wprowadzaniu niebezpiecznych ładunków.

| # | Opis | Poziom |
| :--: | --- | :---: |
| **8.2.1** | **Zweryfikuj, że** pola zawierające informacje wrażliwe są wykrywane przed utworzeniem osadzeń, a następnie maskowane, tokenizowane lub usuwane. | 1 |
| **8.2.2** | **Zweryfikuj, że** wektory odbiegające od typowych wzorców grupowania są oznaczane jako podejrzane i poddawane kwarantannie przed wprowadzeniem do indeksów produkcyjnych. | 2 |
| **8.2.3** | **Zweryfikuj, że** dane wyjściowe agentów i narzędzi nie są automatycznie zapisywane w zaufanej pamięci agenta bez jawnej walidacji źródła. | 2 |
| **8.2.4** | **Zweryfikuj, że** treści celowo przygotowane w celu manipulowania wynikami pobierania danych są wykrywane i odrzucane lub poddawane kwarantannie przed wektoryzacją. | 3 |
| **8.2.5** | **Zweryfikuj, że** nowe treści zapisywane w pamięci są sprawdzane pod kątem sprzeczności z już przechowywanymi informacjami, a wykryte konflikty powodują generowanie alertów. | 3 |

---

## C8.3 Wygasanie i unieważnianie danych w pamięci

Zasady przechowywania i unieważniania danych w pamięci oraz indeksach RAG muszą być jednoznacznie określone i możliwe do wyegzekwowania.

| # | Opis | Poziom |
| :--: | --- | :---: |
| **8.3.1** | **Zweryfikuj, że** wektory, których okres ważności upłynął, są wykluczane z wyników pobierania danych. | 2 |
| **8.3.2** | **Zweryfikuj, że** możliwe jest zresetowanie pamięci. | 2 |
| **8.3.3** | **Zweryfikuj, że** treści poddane kwarantannie są zachowywane, ale wykluczane ze wszystkich wyników pobierania danych. | 3 |

---

## Źródła

* [OWASP LLM08:2025 Vector and Embedding Weaknesses](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/)
* [OWASP LLM04:2025 Data and Model Poisoning](https://genai.owasp.org/llmrisk/llm042025-data-and-model-poisoning/)
* [OWASP LLM02:2025 Sensitive Information Disclosure](https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/)
* [MITRE ATLAS: RAG Poisoning](https://atlas.mitre.org/techniques/AML.T0070)
* [MITRE ATLAS: Infer Training Data Membership](https://atlas.mitre.org/techniques/AML.T0024.000)
