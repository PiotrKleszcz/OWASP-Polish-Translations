
# C7 Zachowanie modelu, kontrola danych wyjściowych i zapewnianie bezpieczeństwa

## Cel zabezpieczeń

Niniejszy rozdział dotyczy ograniczania, walidacji i monitorowania danych wyjściowych modeli, aby zapobiegać przekazywaniu niebezpiecznych, nieprawidłowo sformatowanych lub obarczonych wysokim ryzykiem odpowiedzi użytkownikom bądź systemom wykorzystywanym na dalszych etapach przetwarzania.

---

## C7.1 Egzekwowanie formatu danych wyjściowych

Dane wyjściowe modeli muszą mieć określoną strukturę i podlegać walidacji w celu ograniczenia ryzyka ataków polegających na wstrzykiwaniu treści do systemów wykorzystujących te dane.

| # | Opis | Poziom |
| :--------: | --------------------------------------------------------------------------------------------------------------------- | :---: |
| **7.1.1** | **Zweryfikuj, że** aplikacja przeprowadza walidację wszystkich danych wyjściowych modelu względem zdefiniowanego schematu i odrzuca wszystkie dane, które nie są z nim zgodne. | 1 |
| **7.1.2** | **Zweryfikuj, że** dane wyjściowe generowane przez model podlegają ograniczeniom długości oraz mechanizmom kontrolującym zakończenie generowania. | 1 |

---

## C7.2 Wykrywanie i ograniczanie halucynacji

Potencjalnie nieprawidłowe lub sfabrykowane treści muszą być wykrywane, aby niewiarygodne dane wyjściowe nie trafiały do użytkowników ani systemów wykorzystywanych na dalszych etapach przetwarzania.

| # | Opis | Poziom |
| :--------: | --------------------------------------------------------------------------------------------------------------------- | :---: |
| **7.2.1** | **Zweryfikuj, że** system ocenia wiarygodność generowanych odpowiedzi za pomocą metody szacowania poziomu pewności. | 2 |
| **7.2.2** | **Zweryfikuj, że** aplikacja automatycznie blokuje odpowiedzi lub zastępuje je komunikatem zastępczym, jeżeli wynik oceny poziomu pewności spadnie poniżej określonego progu. | 2 |
| **7.2.3** | **Zweryfikuj, że** w przypadku odpowiedzi sklasyfikowanych na podstawie polityk jako obarczone wysokim ryzykiem system przeprowadza dodatkowy etap weryfikacji. | 3 |

---

## C7.3 Bezpieczeństwo danych wyjściowych

Techniczne mechanizmy zabezpieczające muszą wykrywać i usuwać niebezpieczne treści przed ich wyświetleniem użytkownikowi.

| # | Opis | Poziom |
| :--------: | --------------------------------------------------------------------------------------------------------------------- | :---: |
| **7.3.1** | **Zweryfikuj, że** automatyczne klasyfikatory analizują każdą odpowiedź i blokują treści odpowiadające zdefiniowanym kategoriom treści szkodliwych. | 1 |
| **7.3.2** | **Zweryfikuj, że** filtry danych wyjściowych wykrywają i blokują odpowiedzi ujawniające treść polecenia systemowego (system prompt) lub dane systemów backendowych. | 2 |
| **7.3.3** | **Zweryfikuj, że** dane wyjściowe generowane przez model nie mogą wyzwalać żądań wychodzących. | 2 |
| **7.3.4** | **Zweryfikuj, że** dane wyjściowe modelu są sprawdzane pod kątem ukrytych, zakodowanych lub wprowadzających w błąd treści utworzonych za pomocą homoglifów, formatowania, metadanych lub pól strukturalnych. | 3 |

---

## C7.4 Przypisywanie treści do źródeł i integralność cytowań

Dane wyjściowe oparte na źródłach pobranych za pomocą RAG muszą umożliwiać identyfikację dokumentów źródłowych, a cytowane twierdzenia muszą mieć możliwe do zweryfikowania potwierdzenie w pobranych treściach.

| # | Opis | Poziom |
| :-------: | -------------------------------------------------------------------------------------------------------------------------------------------- | :---: |
| **7.4.1** | **Zweryfikuj, że** odpowiedzi generowane z wykorzystaniem generowania wspomaganego wyszukiwaniem (retrieval-augmented generation, RAG) zawierają odniesienia do dokumentów źródłowych. | 1 |
| **7.4.2** | **Zweryfikuj, że** odniesienia do źródeł w odpowiedziach RAG pochodzą z metadanych pobierania danych, a nie są generowane przez model, co zapobiega fabrykowaniu informacji o pochodzeniu treści. | 1 |
| **7.4.3** | **Zweryfikuj, że** twierdzenia zawarte w odpowiedzi RAG można powiązać z odpowiednim pobranym fragmentem danych. | 2 |
| **7.4.4** | **Zweryfikuj, że** wygenerowane materiały multimedialne są oznaczane znakami wodnymi umożliwiającymi wykazanie, że zostały wygenerowane przez AI. | 3 |

---

## Źródła

* [OWASP LLM05:2025 Improper Output Handling](https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/)
* [OWASP LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)
* [OWASP LLM09:2025 Misinformation](https://genai.owasp.org/llmrisk/llm092025-misinformation/)
* [NIST AI 600-1: Generative AI Profile (AI RMF Companion)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)
* [MITRE ATLAS](https://atlas.mitre.org/)
