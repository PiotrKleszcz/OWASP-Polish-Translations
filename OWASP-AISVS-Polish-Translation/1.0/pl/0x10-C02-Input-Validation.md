
# C2 Walidacja danych wejściowych

## Cel zabezpieczeń

Niniejszy rozdział dotyczy walidacji wszystkich danych wejściowych jako pierwszej linii obrony przed atakami typu prompt injection (wstrzykiwanie poleceń), które należą do najbardziej szkodliwych ataków na systemy AI.

---

## C2.1 Mechanizmy obronne przed atakami typu prompt injection

Ataki typu prompt injection należą do najpoważniejszych zagrożeń dla systemów AI, a skuteczna obrona przed nimi wymaga połączenia filtrów wzorców, klasyfikatorów danych oraz egzekwowania hierarchii instrukcji.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------------------------------- | :---: |
| **2.1.1** | **Zweryfikuj, że** normalizacja danych wejściowych jest przeprowadzana przed tokenizacją lub tworzeniem osadzeń (embeddings). | 1 |
| **2.1.2** | **Zweryfikuj, że** próby przemycania treści w danych wejściowych za pomocą kodowania lub alternatywnych form reprezentacji są wykrywane i ograniczane. Zatwierdzone środki zaradcze obejmują kanonikalizację, rygorystyczną walidację schematem, odrzucanie danych na podstawie polityk lub jawne oznaczanie. | 1 |
| **2.1.3** | **Zweryfikuj, że** wszystkie dane wejściowe mogące wpływać na zachowanie modelu są traktowane jako niezaufane i poddawane kontroli za pomocą zestawu reguł wykrywania ataków typu prompt injection lub klasyfikatora, a dane oznaczone jako podejrzane są blokowane. | 1 |
| **2.1.4** | **Zweryfikuj, że** mechanizmy kontroli długości danych wejściowych zapobiegają przekroczeniu pojemności okna kontekstowego. Mechanizmy te muszą odrzucać dane wejściowe przekraczające limity tokenów zamiast je obcinać. | 1 |
| **2.1.5** | **Zweryfikuj, że** system stosuje ograniczenia dotyczące zestawu znaków dla wszystkich danych wejściowych. Ograniczenia te muszą opierać się na liście dozwolonych, dopuszczającej wyłącznie znaki, które są jednoznacznie wymagane. | 1 |
| **2.1.6** | **Zweryfikuj, że** system egzekwuje hierarchię instrukcji, w której komunikaty systemowe i komunikaty dewelopera mają pierwszeństwo przed instrukcjami użytkownika oraz innymi niezaufanymi danymi wejściowymi, również po przetworzeniu instrukcji użytkownika. | 2 |
| **2.1.7** | **Zweryfikuj, że** zarezerwowane tokeny specjalne są kodowane jako znaki dosłowne i nie mogą zostać wstrzyknięte do kontekstu modelu. | 2 |
| **2.1.8** | **Zweryfikuj, że** system potrafi wykrywać wzorce ataków typu many-shot jailbreaking (przełamywanie zabezpieczeń modelu za pomocą wielu przykładów). | 3 |

---

## C2.2 Kontrola treści i zgodności z politykami

Polecenia poprawne pod względem składniowym mogą mimo to zawierać żądania wygenerowania niedozwolonych treści, takich jak instrukcje naruszające polityki, szkodliwe materiały lub informacje objęte ograniczeniami. Kontrola treści po stronie danych wejściowych zapobiega przekazywaniu takich poleceń do modelu.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------------------------------- | :---: |
| **2.2.1** | **Zweryfikuj, że** każde polecenie jest oceniane przez klasyfikator treści pod kątem przemocy, samookaleczeń, nienawiści i treści seksualnych z zastosowaniem konfigurowalnych progów. Polecenia przekraczające te progi są odrzucane lub poddawane sanityzacji przed przekazaniem do kontekstu modelu. | 1 |
| **2.2.2** | **Zweryfikuj, że** oceniono działanie klasyfikacji treści poleceń w przypadku nieobsługiwanych języków. | 1 |
| **2.2.3** | **Zweryfikuj, że** nietekstowe dane wejściowe (obrazy, materiały wideo i dźwięk) są sprawdzane pod kątem perturbacji adwersarialnych, ładunków steganograficznych, ukrytych lub osadzonych treści oraz znanych wzorców ataków. | 2 |
| **2.2.4** | **Zweryfikuj, że** skoordynowane ataki obejmujące wiele typów danych wejściowych (np. ładunki steganograficzne w obrazach połączone z atakami typu prompt injection w tekście) są wykrywane i blokowane. | 3 |

---

## Źródła

* [OWASP LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
* [LLM Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)
* [MITRE ATLAS: Adversarial Input Detection](https://atlas.mitre.org/mitigations/AML.M0015)
* [MITRE ATLAS: LLM Prompt Injection (AML.T0051)](https://atlas.mitre.org/techniques/AML.T0051)
