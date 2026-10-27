
# C10 Bezpieczeństwo protokołu Model Context Protocol (MCP)

## Cel zabezpieczeń

Niniejszy rozdział dotyczy bezpiecznego wykrywania, uwierzytelniania, autoryzacji, komunikacji oraz korzystania z integracji narzędzi i zasobów opartych na protokole Model Context Protocol (MCP).

---

## C10.1 Integralność komponentów

Dozwolone jest korzystanie wyłącznie z zaufanych komponentów MCP, a serwery uruchamiane lokalnie muszą być odpowiednio zabezpieczone.

| # | Opis | Poziom |
| :--: | --- | :---: |
| **10.1.1** | **Zweryfikuj, że** komponenty MCP są pozyskiwane wyłącznie z zaufanych źródeł i poddawane weryfikacji kryptograficznej. | 1 |
| **10.1.2** | **Zweryfikuj, że** dozwolone jest korzystanie wyłącznie z serwerów MCP znajdujących się na liście dozwolonych. | 2 |
| **10.1.3** | **Zweryfikuj, że** serwery MCP uruchamiane lokalnie działają w środowisku sandbox zgodnie z zasadą najmniejszych uprawnień, z ograniczonym dostępem do systemu plików, sieci i zasobów systemowych. | 2 |

---

## C10.2 Uwierzytelnianie i autoryzacja

Podmioty wywołujące muszą być uwierzytelniane, a dostęp do serwerów MCP musi podlegać autoryzacji zgodnie z dobrymi praktykami dotyczącymi protokołu.

| # | Opis | Poziom |
| :--: | --- | :---: |
| **10.2.1** | **Zweryfikuj, że** serwery MCP walidują tokeny dostępu przy każdym żądaniu i nie polegają wyłącznie na zabezpieczeniach warstwy transportowej. | 1 |
| **10.2.2** | **Zweryfikuj, że** serwery MCP walidują oświadczenia zawarte w przedstawionym tokenie dostępu dotyczące wystawcy (issuer), odbiorcy tokenu (audience), terminu ważności (expiration) oraz zakresu uprawnień (scope), zgodnie z OAuth 2.1. | 1 |
| **10.2.3** | **Zweryfikuj, że** serwery MCP pełniące funkcję serwerów zasobów OAuth 2.1 nie przechowują ani nie utrwalają tokenów dostępu lub poświadczeń użytkowników. | 1 |
| **10.2.4** | **Zweryfikuj, że** operacja MCP `tools/list` zwraca wyłącznie narzędzia dozwolone w ramach autoryzowanych zakresów uprawnień właścicieli zasobów. | 2 |
| **10.2.5** | **Zweryfikuj, że** serwery MCP egzekwują kontrolę dostępu przy każdym wywołaniu narzędzia, sprawdzając, czy token dostępu użytkownika uprawnia zarówno do korzystania z żądanego narzędzia, jak i do przekazania określonych wartości argumentów. | 2 |
| **10.2.6** | **Zweryfikuj, że** serwery MCP zapewniają usunięcie wszystkich artefaktów sesji po jej zakończeniu. | 2 |
| **10.2.7** | **Zweryfikuj, że** serwery MCP nie przekazują tokenów dostępu otrzymanych od klientów bezpośrednio do interfejsów API systemów docelowych. | 2 |

---

## C10.3 Bezpieczny transport

Komunikacja MCP musi być zabezpieczona zgodnie z dobrymi praktykami dotyczącymi protokołu.

| # | Opis | Poziom |
| :--: | --- | :---: |
| **10.3.1** | **Zweryfikuj, że** do komunikacji MCP z usługami zdalnymi wykorzystywany jest uwierzytelniony i szyfrowany transport Streamable HTTP. | 1 |
| **10.3.2** | **Zweryfikuj, że** transport `stdio` jest dozwolony wyłącznie w kontrolowanych środowiskach lokalnych. | 1 |
| **10.3.3** | **Zweryfikuj, że** serwery MCP niezależnie walidują nagłówki `Origin` i `Host` we wszystkich rodzajach transportu opartych na HTTP, aby zapobiegać atakom DNS rebinding (polegającym na ponownym powiązaniu nazwy domenowej z innym adresem IP). | 2 |
| **10.3.4** | **Zweryfikuj, że** klienci MCP egzekwują minimalną akceptowalną wersję protokołu i odrzucają odpowiedzi `initialize`, które proponują wersję niższą od ustalonego minimum. | 2 |
| **10.3.5** | **Zweryfikuj, że** tokeny dostępu używane między klientem a serwerem MCP są powiązane kryptograficznie z posiadaczem klucza za pomocą mTLS lub DPoP. | 3 |

---

## C10.4 Walidacja schematów, komunikatów i danych wejściowych

Walidacja schematów, komunikatów i danych wejściowych musi być egzekwowana zarówno przez serwery, jak i klientów MCP.

| # | Opis | Poziom |
| :--: | --- | :---: |
| **10.4.1** | **Zweryfikuj, że** odpowiedzi MCP `tools/list` i `tools/call` są walidowane względem zadeklarowanych schematów przed umieszczeniem ich w kontekście modelu. | 1 |
| **10.4.2** | **Zweryfikuj, że** odpowiedzi MCP `tools/list` i `tools/call` są sprawdzane pod kątem ataków indirect prompt injection (pośredniego wstrzykiwania poleceń) przed umieszczeniem ich w kontekście modelu. | 1 |
| **10.4.3** | **Zweryfikuj, że** serwery MCP odrzucają nierozpoznane parametry oraz parametry przekraczające dozwolony rozmiar w wywołaniach funkcji. | 1 |
| **10.4.4** | **Zweryfikuj, że** wszystkie serwery MCP egzekwują ścisłą walidację schematów. | 2 |
| **10.4.5** | **Zweryfikuj, że** wszystkie rodzaje transportu MCP egzekwują maksymalne limity rozmiaru przesyłanych danych. | 2 |
| **10.4.6** | **Zweryfikuj, że** serwery MCP podpisują odpowiedzi narzędzi z wykorzystaniem unikalnej wartości nonce oraz znacznika czasu, aby klienci MCP mogli wykrywać próby ataków replay attack (polegających na ponownym odtworzeniu przechwyconego komunikatu). | 2 |
| **10.4.7** | **Zweryfikuj, że** podczas instalowania lokalnego serwera MCP klienci MCP wyświetlają użytkownikom jednoznaczne okno dialogowe uzyskiwania zgody oraz udostępniają możliwość anulowania instalacji. | 2 |
| **10.4.8** | **Zweryfikuj, że** klienci MCP przechowują migawkę definicji narzędzi, a każda zmiana definicji narzędzia wymaga ponownego zatwierdzenia, zanim zmodyfikowane narzędzie będzie mogło zostać wywołane. | 3 |

---

## Źródła

* [Model Context Protocol (MCP) Specification](https://modelcontextprotocol.io/)
* [OWASP MCP Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html)
* [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
* [OAuth 2.1 (IETF Draft)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-11)
* [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026)
