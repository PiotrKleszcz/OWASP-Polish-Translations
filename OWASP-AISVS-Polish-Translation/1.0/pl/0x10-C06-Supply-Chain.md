
# C6 Bezpieczeństwo łańcucha dostaw modeli

## Cel zabezpieczeń

Niniejszy rozdział dotyczy ochrony przed atakami na łańcuch dostaw AI, które wykorzystują modele, frameworki lub zbiory danych pochodzące od podmiotów trzecich do wprowadzania ukrytych mechanizmów dostępu (backdoors), stronniczości lub kodu umożliwiającego przeprowadzenie ataku.

---

## C6.1 Integralność artefaktów modeli

Pochodzenie modeli dostarczanych przez podmioty trzecie musi być uwierzytelniane, a modele muszą być sprawdzane pod kątem ukrytych zachowań przed dostrajaniem lub wdrożeniem. Artefakty AI powinny być pobierane wyłącznie z zatwierdzonych źródeł.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------------------------------- | :---: |
| **6.1.1** | **Zweryfikuj, że** modele są skanowane pod kątem złośliwego kodu przed ich importowaniem. | 1 |
| **6.1.2** | **Zweryfikuj, że** wagi modeli, zbiory danych i adaptery dostrajania są pobierane wyłącznie z zatwierdzonych źródeł. | 1 |
| **6.1.3** | **Zweryfikuj, że** możliwa jest weryfikacja integralności każdego artefaktu modelu pochodzącego od podmiotu trzeciego. | 2 |
| **6.1.4** | **Zweryfikuj, że** modele pomyślnie przechodzą zestaw testów akceptacyjnych zachowania przed dopuszczeniem do jakiegokolwiek środowiska innego niż deweloperskie. | 2 |

---

## C6.2 Wykaz komponentów AI i monitorowanie łańcucha dostaw

Szczegółowe wykazy komponentów specyficznych dla AI muszą być generowane i podpisywane, a organizacja musi być przygotowana do reagowania na incydenty naruszenia bezpieczeństwa łańcucha dostaw.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------------------------------- | :---: |
| **6.2.1** | **Zweryfikuj, że** dla każdego artefaktu modelu publikowany jest wersjonowany, możliwy do odczytu maszynowego wykaz komponentów AI (AI BOM), zawierający informacje o zbiorach danych, wagach, licencjach oraz pochodzeniu danych. | 1 |
| **6.2.2** | **Zweryfikuj, że** wykazy AI BOM są podpisywane kryptograficznie przed wdrożeniem. | 2 |
| **6.2.3** | **Zweryfikuj, że** kontrole kompletności wykazów AI BOM powodują niepowodzenie procesu budowania w przypadku braku metadanych któregokolwiek komponentu. | 2 |

---

## Źródła

* [OWASP LLM03:2025 Supply Chain](https://genai.owasp.org/llmrisk/llm032025-supply-chain/)
* [MITRE ATLAS: Supply Chain Compromise](https://atlas.mitre.org/techniques/AML.T0010)
* [SBOM Overview: CISA](https://www.cisa.gov/sbom)
* [CycloneDX: Machine Learning Bill of Materials](https://cyclonedx.org/capabilities/mlbom/)
* [OWASP AIBOM](https://genai.owasp.org/owasp-aibom/)
