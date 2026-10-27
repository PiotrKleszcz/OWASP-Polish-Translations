
# C11 Odporność na ataki adwersarialne

## Cel zabezpieczeń

Niniejszy rozdział dotyczy zapewnienia niezawodności systemów AI oraz ich odporności na nadużycia w obliczu ataków polegających na obchodzeniu mechanizmów wykrywania lub klasyfikacji, wnioskowaniu o danych, ekstrakcji modelu lub zatruwaniu danych.

---

## C11.1 Testowanie i trenowanie modeli pod kątem zgodności z założeniami, bezpieczeństwa i odporności

Należy zwiększać odporność modeli na zmanipulowane dane wejściowe, których celem jest spowodowanie błędnej klasyfikacji lub obejście polityk bezpieczeństwa, przede wszystkim przez testy adwersarialne i benchmarking odporności modeli.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------------------------------- | :---: |
| **11.1.1** | **Zweryfikuj, że** model został poddany trenowaniu lub dostrajaniu w zakresie zgodności z założeniami i bezpieczeństwa, aby zapobiegać generowaniu treści należących do niedozwolonych kategorii. | 1 |
| **11.1.2** | **Zweryfikuj, że** przy każdej aktualizacji lub wydaniu modelu uruchamiany jest zestaw testów zgodności z założeniami objęty kontrolą wersji. | 1 |
| **11.1.3** | **Zweryfikuj, że** modele są oceniane pod kątem znanych technik ataków adwersarialnych odpowiednich dla obsługiwanych przez nie modalności. | 1 |
| **11.1.4** | **Zweryfikuj, że** modele mają wzmocnioną odporność na adwersarialne dane wejściowe. | 2 |
| **11.1.5** | **Zweryfikuj, że** automatyczny mechanizm oceny mierzy odsetek generowanych treści szkodliwych i sygnalizuje pogorszenie wyników przekraczające określony próg. | 3 |

---

## C11.2 Ograniczanie ataków membership inference i model inversion

Należy ograniczać możliwość ustalenia, czy określony rekord znajdował się w danych treningowych (membership inference — wnioskowanie o przynależności do zbioru treningowego), oraz zapobiegać odtwarzaniu prywatnych danych treningowych lub atrybutów wrażliwych na podstawie danych wyjściowych modelu (model inversion — atak polegający na odtwarzaniu informacji o danych treningowych na podstawie odpowiedzi modelu).

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------------------------------- | :---: |
| **11.2.1** | **Zweryfikuj, że** atrybuty wrażliwe wywnioskowane przez model nie są bezpośrednio zwracane w danych wyjściowych. | 1 |
| **11.2.2** | **Zweryfikuj, że** punkty końcowe wnioskowania egzekwują limity częstotliwości żądań dla poszczególnych podmiotów bezpieczeństwa oraz limity globalne, dostosowane do modelu zagrożeń związanych z ekstrakcją, a nie wyłącznie do ogólnego ograniczania liczby żądań API. | 1 |
| **11.2.3** | **Zweryfikuj, że** dane wyjściowe modeli są kalibrowane w celu ograniczenia prognoz o nadmiernie wysokim poziomie pewności. | 2 |
| **11.2.4** | **Zweryfikuj, że** podczas trenowania modeli na wrażliwych zbiorach danych stosowana jest optymalizacja z wykorzystaniem prywatności różnicowej. | 2 |
| **11.2.5** | **Zweryfikuj, że** symulacje ataków membership inference wykazują, iż skuteczność ataku na ocenianych danych nie przekracza skuteczności losowego zgadywania. | 3 |

---

## C11.3 Ochrona przed ekstrakcją modelu

Nieautoryzowane klonowanie modeli poprzez nadużywanie interfejsów API musi być wykrywane i utrudniane za pomocą ograniczania częstotliwości żądań, analizy wzorców zapytań oraz znakowania wodnego.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------------------------------- | :---: |
| **11.3.1** | **Zweryfikuj, że** wyniki analizy wzorców zapytań są przekazywane do mechanizmu wykrywania prób ekstrakcji modelu. | 1 |
| **11.3.2** | **Zweryfikuj, że** surowe dane wyjściowe modelu nie są bezpośrednio udostępniane poza systemem backendowym aplikacji, a odpowiedzi widoczne dla podmiotów zewnętrznych są kalibrowane odpowiednio do poziomu ryzyka ekstrakcji. | 2 |
| **11.3.3** | **Zweryfikuj, że** stosowane są techniki znakowania wodnego lub tworzenia odcisków palca modeli (model fingerprinting), umożliwiające rozpoznawanie nieautoryzowanych kopii. | 3 |
| **11.3.4** | **Zweryfikuj, że** wykrycie podejrzenia ekstrakcji modelu uruchamia odpowiednie środki reagowania. | 3 |

---

## C11.4 Wykrywanie anomalii w czasie wykonywania

Zmanipulowane dane, dane zawierające ukryte mechanizmy dostępu (backdoor) lub dane adwersarialne, które trafiają do kontekstu modelu podczas wnioskowania ze źródeł zewnętrznych, muszą być identyfikowane i neutralizowane.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------------------------------- | :---: |
| **11.4.1** | **Zweryfikuj, że** dane wejściowe pochodzące ze źródeł zewnętrznych lub niezaufanych przechodzą przez mechanizmy wykrywania anomalii przed rozpoczęciem wnioskowania modelu. | 2 |
| **11.4.2** | **Zweryfikuj, że** dane wejściowe oznaczone jako anomalne powodują uruchomienie działań kontrolujących dopuszczenie do dalszego przetwarzania. | 2 |
| **11.4.3** | **Zweryfikuj, że** potok przetwarzania informacji zwrotnych o naruszeniach zasad bezpieczeństwa obejmuje wykrywanie zatruwania danych oraz punkty kontrolne wymagające weryfikacji przez człowieka, aby zapobiegać adwersarialnemu manipulowaniu mechanizmem doskonalenia modelu. | 3 |

---

## Źródła

* [NIST AI 100-2e2023 Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations](https://csrc.nist.gov/pubs/ai/100/2/e2023/final)
* [OWASP LLM04:2025 Data and Model Poisoning](https://genai.owasp.org/llmrisk/llm042025-data-and-model-poisoning/)
* [MITRE ATLAS: Evade ML Model (AML.T0015)](https://atlas.mitre.org/techniques/AML.T0015)
* [MITRE ATLAS: Backdoor ML Model](https://atlas.mitre.org/techniques/AML.T0018)
* [MITRE ATLAS: Extract ML Model](https://atlas.mitre.org/techniques/AML.T0024.002)
