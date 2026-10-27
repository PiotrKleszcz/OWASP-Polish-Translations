
# C5 Kontrola dostępu i tożsamość komponentów AI oraz użytkowników

## Cel zabezpieczeń

Niniejszy rozdział dotyczy wyzwań związanych z kontrolą dostępu, które systemy AI wprowadzają poza zakres tradycyjnego bezpieczeństwa aplikacji.

---

## C5.1 Uwierzytelnianie

Agenci AI oraz użytkownicy uzyskujący dostęp do zasobów muszą być prawidłowo uwierzytelniani i autoryzowani odpowiednio do przyznanego im poziomu dostępu.

| # | Opis | Poziom |
| :--------: | --------------------------------------------------------------------------------------------- | :---: |
| **5.1.1** | **Zweryfikuj, że** operacje AI wysokiego ryzyka (wdrażanie modeli, eksport wag, dostęp do danych treningowych, zmiany konfiguracji produkcyjnej) wymagają uwierzytelniania podwyższonego poziomu (step-up authentication). | 3 |
| **5.1.2** | **Zweryfikuj, że** agenci AI we wdrożeniach federacyjnych lub obejmujących wiele systemów uwierzytelniają się za pomocą krótkotrwałych tokenów o minimalnym zakresie uprawnień, podpisanych kryptograficznie. | 3 |

---

## C5.2 Autoryzacja i klasyfikacja zasobów AI

Kontekst autoryzacji podmiotu wywołującego musi być egzekwowany w potokach zapytań specyficznych dla AI (pobieranie danych RAG, wyszukiwanie osadzeń, łańcuchy wnioskowania), aby system nie zwracał danych, do których podmiot wywołujący nie ma uprawnień dostępu.

| # | Opis | Poziom |
| :--------: | --------------------------------------------------------------------------------------------- | :---: |
| **5.2.1** | **Zweryfikuj, że** każdy zasób AI (zbiory danych, punkty końcowe, kolekcje wektorowe, indeksy osadzeń, instancje obliczeniowe) egzekwuje kontrolę dostępu z wykorzystaniem jawnych list dozwolonych oraz polityk domyślnej odmowy dostępu. | 2 |
| **5.2.2** | **Zweryfikuj, że** potoki pobierania danych (np. zapytania RAG, wyszukiwanie osadzeń) egzekwują kontekst autoryzacji użytkownika końcowego na każdym etapie pobierania i łączenia danych, zamiast polegać wyłącznie na uprawnieniach konta usługi. | 2 |
| **5.2.3** | **Zweryfikuj, że** dane wrażliwe są pobierane za pośrednictwem potoków pobierania danych (np. zapytań RAG, wyszukiwania osadzeń), aby zapobiec ich trwałemu przechowywaniu w modelach. | 2 |
| **5.2.4** | **Zweryfikuj, że** mechanizmy filtrowania po zakończeniu wnioskowania zapobiegają uwzględnianiu w odpowiedziach danych, do których otrzymania podmiot żądający nie jest uprawniony. | 2 |
| **5.2.5** | **Zweryfikuj, że** punkt podejmowania decyzji dotyczących polityk autoryzacji agentów jest odizolowany od środowiska wykonawczego agenta. | 2 |
| **5.2.6** | **Zweryfikuj, że** uprzywilejowany dostęp do wag modeli, potoków treningowych i konfiguracji produkcyjnej AI jest przyznawany na żądanie, zgodnie z zasadą just-in-time, z określonym maksymalnym czasem trwania sesji i automatycznym wygaśnięciem uprawnień. Zaleca się stosowanie zasady Zero Standing Privilege (ZSP), eliminującej stale przyznane uprawnienia do tych zasobów. | 3 |
| **5.2.7** | **Zweryfikuj, że** etykiety klasyfikacji danych są propagowane do zasobów wykorzystywanych na dalszych etapach przetwarzania (osadzeń, pamięci podręcznych poleceń i danych wyjściowych modeli). | 3 |

---

## C5.3 Izolacja w środowiskach wielodzierżawczych

Należy zapobiegać wyciekom informacji pomiędzy dzierżawcami za pośrednictwem współdzielonej infrastruktury specyficznej dla AI, takiej jak pamięci podręczne wnioskowania i współdzielony stan modelu.

| # | Opis | Poziom |
| :--------: | --------------------------------------------------------------------------------------------- | :---: |
| **5.3.1** | **Zweryfikuj, że** współdzielona infrastruktura udostępniania modeli uniemożliwia operacjom dostrajania, wnioskowania lub tworzenia osadzeń wykonywanym przez jednego dzierżawcę wpływanie na operacje innego dzierżawcy lub ich obserwowanie. | 2 |
| **5.3.2** | **Zweryfikuj, że** jeden dzierżawca nie może wpływać na operacje innego dzierżawcy ani ich obserwować za pośrednictwem współdzielonych zasobów obliczeniowych. Spełnienie tego wymagania zazwyczaj wymaga partycjonowania sprzętowego, przetwarzania poufnego lub przydzielenia dedykowanych zasobów obliczeniowych poszczególnym dzierżawcom. | 3 |

---

## Źródła

* [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
* [NIST SP 800-63-3: Digital Identity Guidelines](https://csrc.nist.gov/pubs/sp/800/63/3/final)
* [OAuth 2.1 (IETF Draft)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-11)
* [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
* [I Know What You Asked: Prompt Leakage via KV-Cache Sharing in Multi-Tenant LLM Serving (NDSS 2025)](https://www.ndss-symposium.org/ndss-paper/i-know-what-you-asked-prompt-leakage-via-kv-cache-sharing-in-multi-tenant-llm-serving/)
