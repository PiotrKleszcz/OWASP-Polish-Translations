# Glosariusz OWASP EN → PL — scalony

4. Glosariusz terminologiczny (EN → PL)

Wspólny glosariusz terminów wypracowanych w projektach OWASP ASVS 5.0, OWASP API Security Top 10 2023, OWASP LLM Top 10 2026 i OWASP AISVS 1.0. Hasła uporządkowano alfabetycznie według angielskiego terminu. Zapis „—” oznacza świadome pozostawienie oryginalnej nazwy bez tłumaczenia.

**Zasada dotycząca „prompt”:** w kontekście AI/LLM tłumaczymy jako „polecenie” (np. *system prompt* → „polecenie systemowe”, *prompt injection* → „wstrzykiwanie poleceń”). „Monit” jest dopuszczalny wyłącznie dla komunikatu interfejsu lub systemu kierowanego do użytkownika, a nie dla instrukcji przekazywanej modelowi.

| Angielski | Polski | Uwagi |
|---|---|---|
| access token | token dostępu |  |
| account lockout | blokowanie kont |  |
| account takeover | przejęcie konta |  |
| adaptive response | odpowiedź adaptacyjna |  |
| adversary-in-the-middle | — | celowo nie "man-in-the-middle" |
| agentic | agentowy | nie „agencyjny" |
| AI code-review bot hardening | zabezpieczanie botów AI do przeglądu kodu |  |
| AI-assisted secure coding | bezpieczne tworzenie kodu wspomagane przez AI |  |
| AI-mediated code | kod powstały przy udziale AI |  |
| allowlist | lista dozwolonych | nie "biała lista"/"whitelist" |
| ANSI escape sequences | sekwencje ucieczki ANSI |  |
| API call | wywołanie API |  |
| API keys | klucze API |  |
| API Specific / Business Specific (tabela ryzyka) | Zależne od API / Zależny od biznesu | końcówka wg rodzaju nagłówka kolumny |
| API stack | stos API |  |
| Application Programming Interface | interfejs programowania aplikacji (API) | pełna forma przy pierwszym wystąpieniu |
| approval fatigue | zmęczenie zatwierdzaniem |  |
| architectural spikes | — (z "tzw.") | żargon agile |
| artifact promotion | dopuszczenie artefaktu do kolejnego etapu procesu wdrażania |  |
| ASCII smuggling | — | nazwa techniki |
| assertion (SAML/JWT) | asercja |  |
| assurance | poświadczenie | usługi/działania poświadczające |
| atomic operation | operacja atomowa |  |
| attack surface | powierzchnia ataku |  |
| attackers / bad actors / threat actors / malicious actors | atakujący |  |
| attestation | atestacja |  |
| audience (aud) | odbiorca (audience) |  |
| audit trails | ślady audytowe |  |
| authenticated encryption | szyfrowanie uwierzytelnione |  |
| authentication token | token uwierzytelniający |  |
| authorization flow | przepływ autoryzacji |  |
| authorization server (AS) | serwer autoryzacji (AS) |  |
| automated containment | automatyczne działania ograniczające skutki incydentu |  |
| automation bias | błąd automatyzacji (automation bias) |  |
| back-channel logout | wylogowanie kanałem zwrotnym (back-channel logout) |  |
| back-end | backend | analogicznie do „frontend" |
| back-off algorithms | — | nie "algorytmy wycofania" |
| backchannel | kanał zwrotny (backchannel) |  |
| backdoor | — |  |
| backend-for-frontend | — | nazwa wzorca |
| backport | przenieść do starszych wersji (backport) |  |
| black box testing | testowanie „czarnoskrzynkowe" |  |
| blast radius | zasięg rażenia (blast radius) |  |
| blind SSRF | — | odmiana nazwy ataku |
| blindly follow (redirects) | bezrefleksyjnie podążać (za przekierowaniami) |  |
| blindspot | martwe pole |  |
| BOLA / BOPLA / IDOR | — | nazwy klas podatności OWASP API |
| breach | naruszenie |  |
| breached passwords | hasła ujawnione w wyciekach |  |
| Broken … (nazwy ryzyk) | Niepoprawna/Niepoprawne … |  |
| brute forcing (hasła) | ataki siłowe / łamanie metodą siłową |  |
| buffer overflow | przepełnienie bufora |  |
| bug bounty | — |  |
| build | — | żargon |
| build pipeline | potok budowania |  |
| business justification | uzasadnienie biznesowe |  |
| by exception (raportowanie) | „przez wyjątek" | żargon audytowy |
| cache | pamięć podręczna (cache) |  |
| cache control directives | dyrektywy kontroli pamięci podręcznej |  |
| call for data | (publiczne) wezwanie do przekazywania danych |  |
| chained (vulnerabilities) | łączone w łańcuchy |  |
| challenge nonce | wyzwanie (challenge nonce / nonce) |  |
| chapters (OWASP) | oddziały | chapter leaders → liderzy oddziałów |
| cheat sheet | „ściąga" (potocznie) | "Cheat Sheet Series" jako nazwa projektu bez zmian |
| cherry-pick (właściwości) | starannie wybierać |  |
| CI/CD pipeline | potok CI/CD |  |
| cipher suites | zestawy szyfrów (cipher suites) |  |
| circuit breaker | — | nazwa wzorca |
| claims (JWT/OIDC) | oświadczenia |  |
| clean-label poisoning | clean-label poisoning (zatruwanie danych bez zmiany etykiet) |  |
| closed-loop evaluation harness | zautomatyzowany system oceny z zamkniętą pętlą informacji zwrotnych |  |
| cloud metadata service | usługa metadanych chmury |  |
| cloud object storage | obiektowa pamięć masowa w chmurze |  |
| code flow | przepływ kodu (code flow) |  |
| code-mixed | mieszające języki (code-mixed) |  |
| collision resistant | odporne na kolizje |  |
| complete mediation | zasada pełnego pośrednictwa (complete mediation) |  |
| compromise | kompromitować / skompromitować |  |
| concurrent requests | równoczesne żądania |  |
| concurrent sessions | sesje równoczesne (równoległe) |  |
| confabulation | konfabulacja |  |
| confidential client | klient poufny |  |
| confidential computing | poufne przetwarzanie (confidential computing) |  |
| configuration drift | dryf konfiguracji |  |
| confused deputy | — | nazwa klasy problemu |
| connection pool | pula połączeń |  |
| consent / consent management | zgoda / zarządzanie zgodami |  |
| constant-time | w czasie stałym |  |
| consume (o tokenach) | konsumować |  |
| consumer | konsument | szeroki termin: user/server/client |
| content sniffing | sniffing treści |  |
| context window | okno kontekstowe |  |
| context-window pooling | łączenie w oknie kontekstowym (context-window pooling) |  |
| contributions / contributors | wkład (w projekt) / współtwórcy |  |
| controller | kontroler |  |
| crafted request | spreparowane żądanie |  |
| credential recovery | odzyskiwanie poświadczeń |  |
| credential rotation | rotacja poświadczeń |  |
| credential stuffing | — |  |
| credentials | poświadczenia |  |
| cross-JWT confusion | pomylenie różnych JWT (cross-JWT confusion) |  |
| cross-modal attack | atak wykorzystujący wiele modalności |  |
| crypto agility | zwinność kryptograficzna (crypto agility) |  |
| cryptographic inventory | inwentarz kryptograficzny |  |
| cryptographic primitives | prymitywy kryptograficzne |  |
| customer-facing / partner-facing | skierowane do klientów / do partnerów |  |
| dangerous functionality | „niebezpieczna funkcjonalność" | zdefiniowany termin, w cudzysłowie |
| dangling pointers | wiszące wskaźniki |  |
| data bias | zniekształcenia w danych |  |
| data corruption | uszkodzenie danych |  |
| data exfiltration | eksfiltracja danych |  |
| data in use / in transit | dane w użyciu / w tranzycie |  |
| deadlocks | zakleszczenia |  |
| deep links | linki głębokie |  |
| default-deny egress | domyślna blokada wychodzącego ruchu sieciowego |  |
| defense in depth | obrona w głąb |  |
| denial of service (DoS) | odmowa usługi | skrót DoS bez zmian |
| deny by default / explicit grants | domyślnie odmawiać / jawne przyznanie uprawnień |  |
| dependency confusion | — |  |
| deployment admission | weryfikacja przed dopuszczeniem do wdrożenia |  |
| deprecated / legacy | przestarzałe |  |
| designers | projektanci |  |
| desync | desynchronizacja |  |
| developers | programiści |  |
| device fingerprinting | fingerprinting urządzeń |  |
| device security posture | stan bezpieczeństwa urządzenia | odróżnić od "poziomu bezpieczeństwa" (org.) |
| DevSecOps (o osobach) | specjaliści DevSecOps |  |
| dictionary attacks | ataki słownikowe |  |
| differential fuzz testing | różnicowe testy fuzzingowe |  |
| digest (immutable) | skrót (digest) |  |
| directory listing | listowanie katalogów |  |
| disk encryption | szyfrowanie dysków |  |
| domain parameters | parametry dziedziny |  |
| downstream / upstream components | komponenty podrzędne / nadrzędne |  |
| draft | wstępny projekt |  |
| dual control | kontrola dwuosobowa |  |
| eavesdropping | podsłuch |  |
| economy of design | ekonomia projektowania |  |
| edition | edycja |  |
| elevation of privilege | eskalacja uprawnień |  |
| embeddings | osadzenia (embeddings) |  |
| encrypt-then-MAC | — | nazwa trybu |
| encryption keys | klucze szyfrujące |  |
| endpoint | — | nie "punkt końcowy" |
| entitlements | uprawnienia |  |
| enumeration | enumeracja |  |
| escaping | escapowanie |  |
| EU AI Act | unijny akt w sprawie sztucznej inteligencji (AI Act) |  |
| Example Attack Scenarios / Scenario #1 | Przykładowe scenariusze ataków / Scenariusz nr 1 | zgodnie z LLM Top 10 |
| exception traces | ślady wyjątków |  |
| Excessive Agency | Nadmierna sprawczość | nazwa ryzyka LLM |
| execution timeouts | limity czasu wykonania |  |
| exploit (rzecz.) | exploit |  |
| Exploitability | Możliwość wykorzystania | tabela ryzyka |
| extended thinking | rozszerzone rozumowanie (extended thinking) |  |
| fallback | mechanizm obsługi zastępczej |  |
| feedback poisoning | zatruwanie informacji zwrotnych |  |
| Fermat factorization | faktoryzacja Fermata |  |
| field-level/function-level access | dostęp na poziomie pól/funkcji |  |
| file descriptors | deskryptory plików |  |
| findings | ustalenia |  |
| fine-tuning checkpoint | punkt kontrolny procesu dostrajania modelu |  |
| Finite Field (kryptografia) | ciało skończone |  |
| firewall | zapora sieciowa |  |
| first-party applications | aplikacje własne (first-party) |  |
| flaws | błędy |  |
| flood attacks | ataki zalewowe (flood) |  |
| Forgot password | „Nie pamiętam hasła" | nazwa funkcji UI |
| fork-PR campaign | kampania ataków wykorzystująca forki i PR |  |
| forward secrecy | utajnianie z wyprzedzeniem (forward secrecy) |  |
| frameworks | frameworki |  |
| Frontispiece | Strona tytułowa |  |
| fuzzing | — |  |
| gateway servers | serwery bramek |  |
| gating actions | uzależnianie wykonania działań od wyniku kontroli bezpieczeństwa |  |
| GDPR | RODO | oficjalna polska nazwa |
| generation audit trail | ścieżka audytowa generowania |  |
| Google Dorking | — |  |
| graceful degradation | kontrolowane ograniczanie funkcjonalności | Zatwierdzone zamiast „kontrolowana degradacja”. |
| gradient oracle | wyrocznia gradientowa |  |
| grant (OAuth) | — | nie "przyznanie" |
| grounding | ugruntowywanie (grounding) |  |
| guardrails | mechanizmy ochronne (guardrails) |  |
| hardened | utwardzone |  |
| hardening | utwardzanie |  |
| hash (czasownik) | haszować |  |
| hash function | funkcja skrótu |  |
| hash-pinned | powiązany z konkretną wartością skrótu kryptograficznego |  |
| header field | pole nagłówka |  |
| header injection | wstrzyknięcie nagłówków |  |
| headless browsers | przeglądarki headless |  |
| hermetic sandbox | samowystarczalne, izolowane środowisko sandbox |  |
| Hidden Context Exposure | Ujawnienie ukrytego kontekstu | nazwa ryzyka LLM08:2026 |
| high-assurance | o wysokim poziomie pewności |  |
| high-signal data | dane o wysokiej wartości sygnałowej |  |
| How To Prevent | Jak zapobiegać |  |
| HSM (Hardware Security Module) | sprzętowy moduł bezpieczeństwa | skrót bez zmian |
| human detection | wykrywanie człowieka |  |
| human-in-the-loop | z udziałem człowieka (human-in-the-loop) |  |
| hybrid penetration testing | testy penetracyjne hybrydowe |  |
| identity proofing | potwierdzenie tożsamości |  |
| Identity Provider (IdP) | dostawca tożsamości (IdP) |  |
| immutable infrastructure | infrastruktura niezmienna (immutable) |  |
| Impacts / Technical Impact / Business Impacts | Wpływ / Wpływ techniczny / Wpływ biznesowy | tabela ryzyka |
| inactivity timeout | limit czasu bezczynności |  |
| incident response plan | plan reagowania na incydenty |  |
| initialization vectors | wektory inicjujące |  |
| Integer Factorization (kryptografia) | faktoryzacja liczb całkowitych |  |
| integer overflow | przepełnienie liczb całkowitych |  |
| intentionally vulnerable | celowo podatne |  |
| intermediary layer | warstwa pośrednicząca |  |
| introspection | introspekcja |  |
| inventory (assets/hosts) | inwentarz (zasobów/hostów) |  |
| inversion (embedding) | inwersja (osadzeń) |  |
| Is the API Vulnerable? | Czy API jest podatne? |  |
| jailbreaking | łamanie zabezpieczeń (jailbreaking) | „jailbreak" bez tłumaczenia |
| key agreement | uzgadnianie klucza |  |
| key confusion | — (z opisem PL w nawiasie) |  |
| key material | materiał klucza |  |
| key stretching | rozciąganie klucza (key stretching) |  |
| key vault | skarbiec kluczy (key vault) |  |
| key wrapping | opakowywanie kluczy (key wrap) | wrap key → klucz opakowujący |
| kill chain | łańcuch ataku (kill chain) |  |
| KV cache | pamięć podręczna KV (KV cache) |  |
| lateral movement | ruch boczny (lateral movement) |  |
| lethal trifecta | „zabójcza triada" (lethal trifecta) |  |
| LFI / RFI | — | nazwy klas ataków |
| lineage | rodowód (lineage) |  |
| live-fire exercise | ćwiczenie praktyczne z rzeczywistym wykonaniem działań reagowania (live-fire) |  |
| livelocks | uwięzienia |  |
| load balancer | moduł równoważenia obciążenia |  |
| log injection | wstrzyknięcie do logów (log injection) |  |
| lookup secrets | sekrety odszukiwane (lookup secrets) |  |
| low-resource languages | języki o niskich zasobach |  |
| MAC (Message Authentication Code) | kod MAC |  |
| MAC tag | znacznik MAC |  |
| magic bytes | „magiczne bajty" |  |
| Major.Minor.Patch | — (z rozwinięciem PL w nawiasie) |  |
| malformed packets | zniekształcone pakiety |  |
| masked (dane) | maskowane |  |
| mass assignment | — | nazwa podatności |
| media types | typy mediów |  |
| membership inference | wnioskowanie o przynależności do zbioru treningowego | Zatwierdzone zamiast „wnioskowanie o członkostwie”. |
| Memorized Secrets (NIST) | „zapamiętane sekrety" (Memorized Secrets) |  |
| merge queue | kolejka scalania zmian |  |
| message body | treść komunikatu |  |
| microservices | mikrousługi |  |
| middleware | oprogramowanie pośredniczące |  |
| mitigate | ograniczać / przeciwdziałać |  |
| mitigating controls | mechanizmy kompensujące |  |
| mix-up attacks | ataki mix-up |  |
| model fingerprinting | identyfikacja modelu na podstawie charakterystycznych cech (fingerprinting) |  |
| multi-factor authentication (MFA) | uwierzytelnianie wieloskładnikowe | skrót MFA bez zmian |
| multi-tenant | wielodostępny | tenant → najemca |
| mutation (GraphQL) | mutacja GraphQL |  |
| n.d. (APA) | b.d. | w tekście i bibliografii |
| namespace | przestrzeń nazw |  |
| network bandwidth | przepustowość sieci |  |
| non-privileged user | nieuprzywilejowany użytkownik |  |
| Notice | Informacja |  |
| off the shelf tool | gotowe narzędzie z półki |  |
| one time token | token jednorazowy |  |
| one-click authentication | uwierzytelnianie jednym kliknięciem |  |
| open-weights | o otwartych wagach |  |
| operations teams | zespoły operacyjne |  |
| orchestration files | pliki orkiestracji |  |
| origin (ogólnie) | źródło | nazwy polityk (Same Origin Policy) bez zmian |
| out-of-band | pozapasmowy (out-of-band) |  |
| out-of-band channel | niezależny kanał komunikacji (out-of-band) | kanał komunikacji niezależny od głównego; odróżniać od „out-of-band” |
| outbound traffic | ruch wychodzący |  |
| outlier vector | wektor odstający |  |
| output calibration | kalibracja predykcji modelu |  |
| overreliance | nadmierne poleganie (na modelu) |  |
| Padding Oracle | — | nazwa ataku |
| padding schemes | schematy dopełnienia |  |
| passive artifact | artefakt traktowany wyłącznie jako dane, bez wykonywania jego zawartości |  |
| passkeys | — | nazwa technologii FIDO |
| passphrase | fraza hasłowa |  |
| password brute force | łamanie haseł metodą siłową |  |
| password strength meter | miernik siły hasła |  |
| path traversal | — |  |
| payload | ładunek (payload) |  |
| peers (WebRTC) | uczestnicy |  |
| penetration testing | testy penetracyjne |  |
| permissive (policy) | liberalna (polityka) |  |
| Personally Identifiable Information (PII) / PHI | dane osobowe umożliwiające identyfikację (PII) / chronione informacje o zdrowiu (PHI) | PHI z LLM 2026 |
| placeholder expansion | rozwijanie symboli zastępczych |  |
| plain text | tekst jawny |  |
| policy decision point | punkt decyzyjny polityk |  |
| policy-as-code enforcement | egzekwowanie polityk zapisanych jako kod |  |
| port scanning | skanowanie portów |  |
| Principle of Least Privilege (POLP) | zasada najmniejszych uprawnień (POLP) |  |
| privacy-enhancing technologies | technologie wzmacniające prywatność |  |
| privilege escalation | eskalacja uprawnień | wariant „elevation of privilege" |
| privileged follow-up workflow | następczy uprzywilejowany przepływ pracy |  |
| procurement | zakup |  |
| production / staging / test / development | produkcyjne / przedprodukcyjne (staging) / testowe / deweloperskie |  |
| promotion boundary | granica promowania |  |
| prompt | polecenie | W AI/LLM: „polecenie”; „monit” tylko dla komunikatów interfejsu. |
| prompt engineering | inżynieria poleceń |  |
| prompt injection | wstrzykiwanie poleceń |  |
| prompt leakage | wyciek treści polecenia |  |
| prompt template | szablon polecenia |  |
| prompt-and-response pair | para polecenie–odpowiedź |  |
| proof of concept (PoC) | dowód koncepcji (proof of concept) |  |
| Proof-of-Possession, DPoP, PKCE, PAR, JAR, mTLS | — | nazwy mechanizmów OAuth |
| property-based testing | testowanie oparte na właściwościach |  |
| prototype pollution | — | nazwa podatności |
| provenance | pochodzenie |  |
| provenance attestation | atestacja pochodzenia |  |
| public client | klient publiczny |  |
| purged (dane) | usuwane |  |
| push bombing | — |  |
| quantization | kwantyzacja |  |
| query batching | grupowanie zapytań (query batching) |  |
| query string | ciąg zapytania |  |
| quota | przydział |  |
| race conditions | wyścigi (race conditions) |  |
| rate limiting | ograniczanie częstotliwości żądań |  |
| re-authentication | ponowne uwierzytelnienie |  |
| re-ranking | ponowne szeregowanie (re-ranking) |  |
| red flag | sygnał ostrzegawczy |  |
| red teaming | testy red team / red teaming |  |
| redirect URI | URI przekierowania |  |
| reference tokens | tokeny referencyjne |  |
| References / External | Źródła / Zewnętrzne | zgodnie z ASVS |
| relative path | ścieżka względna |  |
| release candidate | wersja kandydująca (release candidate) |  |
| release gate | bramka wydania |  |
| Release Notes | Informacje o wersji |  |
| Relying Party (RP) | strona ufająca (Relying Party, RP) |  |
| replay attacks | ataki powtórzeniowe |  |
| representation smuggling | przemycanie szkodliwych treści za pomocą alternatywnych reprezentacji danych |  |
| request body | treść żądania |  |
| request smuggling | — |  |
| request target | cel żądania |  |
| resource owner (RO) | właściciel zasobu (RO) |  |
| resource server (RS) | serwer zasobów (RS) |  |
| resource starvation | zagłodzenie zasobów |  |
| resource-demanding | zasobożerny |  |
| response splitting | — |  |
| retention | retencja |  |
| retirement (plan/strategy) | wycofanie z użytku |  |
| retrieval jamming | zagłuszanie wyszukiwania (retrieval jamming) |  |
| retrieval manipulation | manipulowanie procesem pobierania danych |  |
| reversibility classification | klasyfikacja odwracalności działań |  |
| revoke (token) | odwołać | odróżnić od "unieważnić" (invalidate) |
| reward hacking | wykorzystywanie luk w mechanizmie nagradzania |  |
| risk | ryzyko |  |
| risky components | „komponenty ryzykowne" | zdefiniowany termin, w cudzysłowie |
| rollback | przywracanie poprzedniej wersji | Zatwierdzone zamiast „wycofanie zmian”. |
| root cause | przyczyna źródłowa |  |
| Rule of Two | reguła dwóch (Rule of Two) |  |
| S3 bucket | zasobnik S3 |  |
| safety alignment | dostosowanie bezpieczeństwa (safety alignment) |  |
| salami attacks / logic bombs / time bombs | ataki salami / bomby logiczne / bomby czasowe |  |
| salt | sól |  |
| sandboxing | — |  |
| sanitize / sanitization | sanityzować / sanityzacja |  |
| SBOM (Software Bill of Materials) | — |  |
| scalping | odsprzedaż po wyższej cenie (scalping) |  |
| schema validation | walidacja schematem |  |
| schema-based response validation | walidacja odpowiedzi schematem |  |
| secret questions | „pytania bezpieczeństwa" |  |
| secure baseline | bezpieczna linia bazowa |  |
| Secure SDLC | bezpieczny cykl życia wytwarzania oprogramowania |  |
| security controls | mechanizmy bezpieczeństwa |  |
| security gate | mechanizm kontroli bezpieczeństwa |  |
| security headers | nagłówki bezpieczeństwa |  |
| security misconfiguration | błędna konfiguracja zabezpieczeń |  |
| security patches / unpatched | poprawki bezpieczeństwa / niezałatane |  |
| security posture | poziom bezpieczeństwa | (alternatywa: "postawa bezpieczeństwa") |
| Security Weakness | Słaby punkt bezpieczeństwa | tabela ryzyka |
| seed / seeding | ziarno / zasilanie generatora (seeding) |  |
| self-contained tokens | tokeny samowystarczalne |  |
| self-signed certificates | certyfikaty samopodpisane |  |
| semantic cache | semantyczna pamięć podręczna |  |
| sender-constrained token | token kryptograficznie powiązany z nadawcą |  |
| sender-constrained tokens | tokeny ograniczone do nadawcy (sender-constrained) |  |
| separation of duties | rozdzielenie obowiązków |  |
| serverless | kod bezserwerowy |  |
| service accounts | konta usługowe |  |
| service disruption | zakłócenie działania usługi |  |
| service mesh | — |  |
| service rate | wydajność obsługi |  |
| shadow mode | tryb analizy bez uprawnień do wprowadzania zmian (shadow mode) |  |
| side channel | kanał boczny |  |
| signaling / signaling server | sygnalizacja / serwer sygnalizacyjny |  |
| Single Page Applications (SPA) | aplikacje jednostronicowe (SPA) |  |
| single sign-on (SSO) | jednokrotne logowanie |  |
| single-factor authentication | uwierzytelnianie jednoskładnikowe |  |
| sink (output) | miejsce docelowe |  |
| sleeper agent | „uśpiony agent" (sleeper agent) |  |
| sliding expiration | przesuwne wygasanie |  |
| slopsquatting | — |  |
| smart cards | karty inteligentne |  |
| social engineering | socjotechnika |  |
| soft token / hardware token | token programowy / token sprzętowy |  |
| Software Development LifeCycle (SDLC) | cykl życia wytwarzania oprogramowania (SDLC) |  |
| something you know | „coś, co wiesz" | triada uwierzytelniania |
| spending limit / billing alerts | limit wydatków / alerty rozliczeniowe |  |
| sponge examples | przykłady gąbkowe (sponge examples) |  |
| spoofing / tampering (STRIDE) | — (z opisem PL w nawiasie) |  |
| SQL/LDAP/XPath/LaTeX injection itp. | wstrzyknięcie SQL/LDAP/XPath/LaTeX | rodzina "wstrzyknięć" |
| SSRF | — |  |
| stack traces | ślady stosu |  |
| stateful / stateless | stanowy / bezstanowy |  |
| step-up authentication | uwierzytelnianie stopniowe |  |
| storage exhaustion | wyczerpanie przestrzeni dyskowej |  |
| stylometric heuristics | heurystyki stylometryczne |  |
| sub-users | podużytkownicy |  |
| symlinks | dowiązania symboliczne |  |
| system prompt | polecenie systemowe | Zatwierdzone zamiast „monit systemowy”. |
| tabletop exercise | ćwiczenie symulacyjne przy stole (tabletop) |  |
| tamper-evident storage | przechowywanie z możliwością wykrycia nieautoryzowanych modyfikacji |  |
| tampering (ogólnie) | manipulacja |  |
| tenant | najemca |  |
| the Fallacy of Testability | Złudzenie testowalności |  |
| third-party | strona trzecia / strony trzecie |  |
| thread starvation | zagłodzenie wątków |  |
| thread-safe | bezpieczny wątkowo |  |
| Threat Agents / Attack Vectors | Źródła zagrożeń / Wektory ataku | tabela ryzyka |
| threat modeling | modelowanie zagrożeń |  |
| throttle / throttling | dławić (throttling) | tryb rozkazujący: „dław" |
| throwaway identities | tożsamości jednorazowe |  |
| thumbnails | miniatury |  |
| tick marks | symbole zaznaczenia |  |
| time-to-revoke | czas unieważnienia uprawnień lub poświadczeń |  |
| TLS handshake | uzgadnianie TLS |  |
| TOCTOU (time-of-check to time-of-use) | — |  |
| token issuer | wystawca tokena |  |
| tool fan-out | równoległe wywoływanie wielu narzędzi |  |
| tool qualification | ocena narzędzia przed dopuszczeniem do użytkowania |  |
| tool-definition snapshotting | utrwalanie migawek definicji narzędzi |  |
| Tor exit nodes | węzły wyjściowe sieci Tor |  |
| TOTP (Time-based One-Time Password) | hasła jednorazowe oparte na czasie (TOTP) |  |
| traceability | możliwość prześledzenia pochodzenia i historii zmian |  |
| trackers (użytkowników) | trackery użytkowników |  |
| training data governance | zarządzanie danymi treningowymi |  |
| transitive dependencies | zależności przechodnie |  |
| trust mark | znak zaufania |  |
| trusted root | zaufany korzeń łańcucha zaufania |  |
| trusted service layer | zaufana warstwa usługowa |  |
| type juggling / type confusion | — | nazwy podatności |
| UI redress attacks | ataki podmiany interfejsu użytkownika |  |
| unlearning | oduczanie (unlearning) |  |
| unmanaged code | kod niezarządzany |  |
| untrusted data/input | niezaufane dane (wejściowe) |  |
| URL parser | parser URL |  |
| URL schemes | schematy URL |  |
| use-after-free | — |  |
| user agent | agent użytkownika |  |
| user prompt | polecenie użytkownika |  |
| user stories | historyjki użytkownika |  |
| user trackers | trackery użytkowników |  |
| vector store / vector database | baza wektorowa |  |
| vendors | dostawcy |  |
| Verify that... | Zweryfikuj, że... | kluczowy wzorzec — każde wymaganie |
| weakness | słaby punkt |  |
| Weakness Prevalence / Weakness Detectability | Powszechność / Wykrywalność słabego punktu | tabela ryzyka |
| web applications | aplikacje webowe |  |
| Web Cache Deception | — |  |
| web fonts | fonty webowe |  |
| webhooks | webhooki |  |
| website / web site | strona internetowa |  |
| WebSocket handshake | uzgadnianie WebSocket |  |
| wildcard certificates | certyfikaty typu wildcard |  |
| work (w nocie licencyjnej) | dokument | nie „utwór" |
| workload attestation | atestacja środowiska uruchomieniowego obciążenia |  |
| workload identity | tożsamość obciążenia |  |
| wrap key | klucz opakowujący |  |
| XSS / XXE / XSSI / CSRF | — | nazwy klas ataków |
| zero-click | — |  |
| zip slip | — |  |

