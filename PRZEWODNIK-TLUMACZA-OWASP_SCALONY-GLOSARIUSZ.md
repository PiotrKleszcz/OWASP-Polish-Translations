Przewodnik tłumacza projektów OWASP (PL)
Pochodzenie: wypracowane podczas tłumaczenia OWASP ASVS 5.0 na język polski (Piotr Kleszcz / Claude, lipiec 2026). Cel: wkleić ten plik jako pierwszą wiadomość w nowej rozmowie, żeby zachować identyczny poziom jakości, styl i workflow przy tłumaczeniu kolejnego projektu OWASP (lub podobnego dokumentu technicznego).

1. Jak używać tego dokumentu
Na początku nowej rozmowy wklej ten plik w całości i dodaj jedno zdanie, np.:

"Będziemy tłumaczyć [nazwa projektu OWASP] na polski. Poniżej przewodnik z zasadami, stylem i workflow z poprzedniego projektu (ASVS 5.0) — trzymaj się go."

Claude powinien od razu:

przyjąć rolę profesjonalnego tłumacza z doświadczeniem na GitHub,
prowadzić Cię przez workflow krok po kroku, z wyjaśnieniem "dlaczego" na każdym etapie,
stosować terminologię z sekcji 4 tam, gdzie pojęcia się pokrywają,
zgłaszać NOWE decyzje terminologiczne do Twojej akceptacji, tak jak dotychczas.
2. Workflow (krok po kroku)
Narzędzia
GitHub Desktop — fork, branch, commit, push (bez terminala do gita)
Mousepad (lub inny prosty edytor tekstu) — wklejanie tłumaczenia do pliku
Terminal — tylko do cp (kopiowanie pliku źródłowego) i ewentualnych sprawdzeń grep/curl
Etap przygotowania (raz na projekt)
Fork repozytorium źródłowego na GitHub (przycisk Fork)
Sklonować fork lokalnie: GitHub Desktop → File → Clone repository
Przy pierwszym pushu zaznaczyć "To contribute to the parent project" (jeśli celem jest PR do upstreamu) — dzięki temu nowe branche bazują na aktualnym stanie oryginału, a nie na starej kopii forka
Sprawdzić CONTRIBUTING.md repozytorium źródłowego — może zawierać wymagania specyficzne dla tłumaczeń (np. z którego brancha/taga korzystać, jak nazwać katalog językowy, czy jest szablon Issue)
Utworzyć jeden branch zbiorczy dla całego tłumaczenia, np. pl/<nazwa-projektu>-translation — wszystkie pliki trafiają do tego samego brancha, bo docelowo to będzie jeden PR
Cykl pracy nad każdym plikiem
Pobranie oryginału — Claude pobiera treść pliku źródłowego (np. przez curl/web_fetch), weryfikując dokładną nazwę pliku, jeśli nie jest pewna (numeracja plików bywa nieoczywista — np. w ASVS był skok z 0x05 do 0x10)
Tłumaczenie do recenzji — Claude prezentuje pełny tekst tłumaczenia w jednym czystym bloku do skopiowania (bez instrukcji do ręcznego wycinania) + listę NOWYCH decyzji terminologicznych do zatwierdzenia. Długie rozdziały (>1500 słów) dzielone na 2–3 części recenzyjne, ale finalnie sklejane w jeden blok do wklejenia
Akceptacja — użytkownik potwierdza słowem-kluczem (patrz sekcja "Skróty konwersacyjne" niżej) lub zgłasza poprawki
Kopiowanie pliku źródłowego:
bash
   cp <repo>/<ścieżka>/en/<nazwa-pliku> <repo>/<ścieżka>/<kod-języka>/<nazwa-pliku>
(nazwa pliku identyczna jak w oryginale — tylko katalog się zmienia; kopiowanie zamiast tworzenia pustego pliku gwarantuje 100% zgodność struktury) 5. Wklejenie tłumaczenia:

bash
   mousepad <repo>/<ścieżka>/<kod-języka>/<nazwa-pliku>
Ctrl+A → wklej zaakceptowany blok → Ctrl+S → zamknij 6. Commit w GitHub Desktop:

Summary: Add Polish translation of <nazwa-pliku-bez-rozszerzenia> (tryb rozkazujący, po angielsku, konkretnie)
Description: puste (chyba że trzeba wyjaśnić "dlaczego")
Push origin od razu po commicie
Przed każdym commitem — rzucić okiem na listę plików w zakładce Changes; commitować tylko to, co świadomie zmieniono (unikać przypadkowych plików-śmieci)
Higiena i QA
Nigdy nie pracować bezpośrednio na master — zawsze na dedykowanym branchu
Po zakończeniu całości: fetch + merge upstream (Branch → Merge into current branch → wybrać master), żeby branch tłumaczenia był zsynchronizowany z najnowszym stanem oryginału przed PR
Skan spójności terminologii przed PR — grep po kluczowych terminach i wariantach (np. czy nigdzie nie wkradł się inny przekład tego samego pojęcia), sprawdzenie niedomkniętych nawiasów [...] w linkach Markdown, podwójnych spacji jako sygnału przypadkowych literówek
Porównanie brancha z aktualnym stanem repo źródłowego (branch vs. branch/tag wskazany w CONTRIBUTING.md) — jeśli się różnią, sprawdzić czy to realna rozbieżność merytoryczna czy tylko drobne poprawki
Przed PR
Nigdy nie otwierać PR bez wcześniejszego Issue (ogólna zasada w projektach OWASP i dobra praktyka open source w ogóle)
Issue: krótkie, rzeczowe, po angielsku — co przetłumaczono, link do brancha, pytania do maintainerów (np. który branch/tag ma być bazą, czy jeden PR czy kilka mniejszych)
Czekać na odpowiedź maintainerów — w małych, wolontariackich projektach reakcja może zająć tygodnie/miesiące; to normalne
Dopiero po zielonym świetle: Compare & pull request
Skróty konwersacyjne (ustalone z Piotrem)
"g" = "gotowe" — krok wykonany, przejdź dalej
"s" = "super" — treść tłumaczenia i decyzje terminologiczne zaakceptowane, przejdź do kroków technicznych
Kluczowa zasada UX rozmowy
Jeden mały krok na wiadomość — nie łączyć wielu działań technicznych w jednym poleceniu, nawet jeśli się powtarzają
Każdy krok tłumaczony z wyjaśnieniem "dlaczego" (budowanie realnej kompetencji w git/GitHub, nie tylko wykonywanie poleceń)
Finalna treść do wklejenia zawsze jako jeden czysty blok kopiuj-wklej — bez fragmentów wymagających ręcznego okrawania
3. Zasady stylu tłumaczenia
Rejestr: formalny, profesjonalny, pełne zdania, bez potocznych skrótów myślowych
Wzorzec wymagań/instrukcji weryfikacyjnych: "Verify that..." → "Zweryfikuj, że..." — konsekwentnie w każdym wystąpieniu
Pierwsze wystąpienie terminu technicznego/skrótu: polskie tłumaczenie + oryginał w nawiasie (albo odwrotnie — który szyk czyta się naturalniej); dalej: sama ustalona forma
Nazwy klas ataków, podatności, protokołów, wzorców projektowych (np. SSRF, XXE, CSRF, PKCE, DPoP, circuit breaker, race condition) — zasadniczo bez tłumaczenia, ewentualnie z polskim opisem w nawiasie przy pierwszym użyciu
Tytuły RFC, nazw własnych dokumentów, Cheat Sheet Series — bez tłumaczenia (to nazwy własne); zwykłe opisowe teksty linków (nie tytuły) — tłumaczone
Linki: tłumaczony tylko tekst kotwicy, URL nigdy nie modyfikowany
Cudzysłów: polski „..." zamiast prostego "..."
Liczby: polska notacja (spacja jako separator tysięcy: 210 000, nie 210,000)
Język normatywny RFC 2119 (MUST/SHOULD/MAY) → MUSI/POWINIEN/MOŻE wielkimi literami, zachowując siłę normatywną oryginału
Noty prawne, copyright, licencje — zwyczajowo bez tłumaczenia
Nazwiska w tekście ciągłym — odmieniane po polsku; w tabelach — bez zmian
Formatowanie Markdown (nagłówki, tabele, listy, bloki kodu, komentarze HTML typu <!-- ... -->) — zachowywane 1:1 z oryginałem
Nazwa pliku tłumaczenia — identyczna jak w źródle, jedyna zmiana to katalog (np. en/ → pl/)
Struktura dużych dokumentów referencyjnych (np. glosariuszy) — zachować oryginalny porządek/alfabet angielskich haseł głównych, żeby ułatwić przyszłe porównania (diff) z oryginałem i wyszukiwanie po skrótach
4. Glosariusz terminologiczny (EN → PL)

Wspólny glosariusz terminów wypracowanych w projektach OWASP ASVS 5.0, OWASP API Security Top 10 2023, OWASP LLM Top 10 2026, OWASP AISVS 1.0 i OWASP Top 10 for Agentic Applications 2026. Hasła uporządkowano alfabetycznie według angielskiego terminu. Zapis „—” oznacza świadome pozostawienie oryginalnej nazwy bez tłumaczenia.

**Zasada dotycząca „prompt”:** w kontekście AI/LLM tłumaczymy jako „polecenie” (np. *system prompt* → „polecenie systemowe”, *prompt injection* → „wstrzykiwanie poleceń”). „Monit” jest dopuszczalny wyłącznie dla komunikatu interfejsu lub systemu kierowanego do użytkownika, a nie dla instrukcji przekazywanej modelowi.

**ASI 2026** w kolumnie „Uwagi” oznacza wariant stosowany w polskim tłumaczeniu OWASP Top 10 for Agentic Applications 2026. W tym projekcie zachowujemy angielskie nazwy technik *Prompt Injection* i *Indirect Prompt Injection*.

| Angielski | Polski | Uwagi |
|---|---|---|
| access token | token dostępu |  |
| account lockout | blokowanie kont |  |
| account takeover | przejęcie konta |  |
| adaptive response | odpowiedź adaptacyjna |  |
| adaptive trust calibration | adaptacyjna kalibracja zaufania |  |
| additional contributors | pozostali współtwórcy |  |
| adversarial code execution | wykonanie kodu wskutek działań atakującego |  |
| adversary-in-the-middle | — | celowo nie "man-in-the-middle" |
| Agent Goal Hijack | Przejęcie celu agenta | ASI01 |
| agent intent deviation | odchylenie od zamierzonych celów agenta |  |
| agent-to-agent messages | komunikaty między agentami |  |
| agentic | agentowy | nie „agencyjny" |
| Agentic AI Risk Scoring | punktowa ocena ryzyka agentowej AI | AARS |
| agentic autonomy | autonomia agentów |  |
| agentic behavior | zachowanie agentów |  |
| Agentic Supply Chain Vulnerabilities | Podatności w łańcuchu dostaw systemów agentowych | ASI04 |
| agentic systems | systemy agentowe |  |
| agentic threat models | modele zagrożeń dla systemów agentowych |  |
| AI Bill of Materials | wykaz komponentów sztucznej inteligencji | AI-BOM, AIBOM |
| AI code-review bot hardening | zabezpieczanie botów AI do przeglądu kodu |  |
| AI lifecycle | cykl życia systemów sztucznej inteligencji |  |
| AI-assisted secure coding | bezpieczne tworzenie kodu wspomagane przez AI |  |
| AI-mediated code | kod powstały przy udziale AI |  |
| AIVSS Core Risk | podstawowa kategoria ryzyka AIVSS |  |
| allowlist | lista dozwolonych | nie "biała lista"/"whitelist" |
| ANSI escape sequences | sekwencje ucieczki ANSI |  |
| anthropomorphic cues | sygnały sugerujące ludzkie cechy |  |
| anthropomorphism | antropomorfizacja |  |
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
| attacker dwell time | czas niewykrytej obecności atakującego w systemie |  |
| attackers / bad actors / threat actors / malicious actors | atakujący |  |
| attestation | atestacja | ASI 2026 – poświadczenie w kontekście tożsamości, zachowania lub wiarygodności agenta. |
| attested registry | rejestr z poświadczoną wiarygodnością |  |
| audience (aud) | odbiorca (audience) |  |
| audit trails | ślady audytowe |  |
| authenticated encryption | szyfrowanie uwierzytelnione |  |
| authentication token | token uwierzytelniający |  |
| authority bias | efekt autorytetu |  |
| authorization flow | przepływ autoryzacji |  |
| authorization server (AS) | serwer autoryzacji (AS) |  |
| authorized scope | dozwolony zakres działania |  |
| automated containment | automatyczne działania ograniczające skutki incydentu |  |
| automation bias | błąd automatyzacji (automation bias) | ASI 2026 – błąd poznawczy związany z nadmiernym zaufaniem do automatyzacji. |
| autonomous agents | agenci autonomiczni |  |
| autonomous data exfiltration | autonomiczna eksfiltracja danych |  |
| autonomy-driven risks | zagrożenia wynikające z autonomii agentów |  |
| back-channel logout | wylogowanie kanałem zwrotnym (back-channel logout) |  |
| back-end | backend | analogicznie do „frontend" |
| back-off algorithms | — | nie "algorytmy wycofania" |
| backchannel | kanał zwrotny (backchannel) |  |
| backdoor | — |  |
| backend-for-frontend | — | nazwa wzorca |
| backport | przenieść do starszych wersji (backport) |  |
| behavioral assurance | zapewnienie zgodności zachowania z założeniami |  |
| behavioral attestation | poświadczenie zgodności zachowania |  |
| behavioral baseline | wzorzec bazowy zachowania |  |
| behavioral detection | wykrywanie na podstawie analizy zachowania |  |
| behavioral divergence | odchylenie zachowania od założeń |  |
| behavioral integrity | integralność zachowania |  |
| behavioral manifest | manifest zachowania |  |
| Bill of Materials | wykaz komponentów | BOM |
| black box testing | testowanie „czarnoskrzynkowe" |  |
| blast radius | zasięg rażenia (blast radius) | ASI 2026 – zasięg potencjalnych szkód. |
| blind SSRF | — | odmiana nazwy ataku |
| blindly follow (redirects) | bezrefleksyjnie podążać (za przekierowaniami) |  |
| blindspot | martwe pole |  |
| BOLA / BOPLA / IDOR | — | nazwy klas podatności OWASP API |
| bootstrap poisoning | — | Przy pierwszym wystąpieniu z polskim objaśnieniem. |
| breach | naruszenie |  |
| breached passwords | hasła ujawnione w wyciekach |  |
| Broken … (nazwy ryzyk) | Niepoprawna/Niepoprawne … |  |
| broken goals | naruszenie integralności celów |  |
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
| Cascading Failures | Awarie kaskadowe | ASI08 |
| certificate pinning | przypinanie certyfikatów |  |
| chained (vulnerabilities) | łączone w łańcuchy |  |
| challenge nonce | wyzwanie (challenge nonce / nonce) |  |
| chapters (OWASP) | oddziały | chapter leaders → liderzy oddziałów |
| cheat sheet | „ściąga" (potocznie) | "Cheat Sheet Series" jako nazwa projektu bez zmian |
| cherry-pick (właściwości) | starannie wybierać |  |
| CI/CD pipeline | potok CI/CD |  |
| cipher suites | zestawy szyfrów (cipher suites) |  |
| circuit breaker | — | Nazwa wzorca. ASI 2026 – circuit breaker (mechanizm przerywania łańcucha wywołań). |
| claims (JWT/OIDC) | oświadczenia |  |
| clean-label poisoning | clean-label poisoning (zatruwanie danych bez zmiany etykiet) |  |
| closed-loop evaluation harness | zautomatyzowany system oceny z zamkniętą pętlą informacji zwrotnych |  |
| cloud metadata service | usługa metadanych chmury |  |
| cloud object storage | obiektowa pamięć masowa w chmurze |  |
| code flow | przepływ kodu (code flow) |  |
| code hallucination | halucynacja kodu |  |
| code-mixed | mieszające języki (code-mixed) |  |
| collision resistant | odporne na kolizje |  |
| collusion | zmowa |  |
| Command Line Interface | interfejs wiersza poleceń | CLI |
| complete mediation | zasada pełnego pośrednictwa (complete mediation) |  |
| compliance violations | naruszenia wymagań zgodności | CV w AIVSS |
| component trust | zaufanie do komponentów |  |
| component visibility | przejrzystość informacji o komponentach |  |
| compromise | kompromitować / skompromitować |  |
| concurrent requests | równoczesne żądania |  |
| concurrent sessions | sesje równoczesne (równoległe) |  |
| confabulation | konfabulacja |  |
| confidence-weighted cues | sygnały uwzględniające poziom pewności |  |
| confidential client | klient poufny |  |
| confidential computing | poufne przetwarzanie (confidential computing) |  |
| configuration drift | dryf konfiguracji |  |
| confused deputy | — | nazwa klasy problemu |
| connection pool | pula połączeń |  |
| consent / consent management | zgoda / zarządzanie zgodami |  |
| consent laundering | pozorowanie świadomej zgody |  |
| constant-time | w czasie stałym |  |
| consume (o tokenach) | konsumować |  |
| consumer | konsument | szeroki termin: user/server/client |
| containment gap | luka w mechanizmach powstrzymywania zagrożeń |  |
| Content Disarm and Reconstruction | neutralizacja i rekonstrukcja treści | CDR |
| content provenance | pochodzenie treści |  |
| content sniffing | sniffing treści |  |
| context window | okno kontekstowe |  |
| context-aware access | dostęp uwzględniający kontekst |  |
| context-window pooling | łączenie w oknie kontekstowym (context-window pooling) |  |
| contextual risk scoring | kontekstowa ocena punktowa ryzyka |  |
| Continuous Integration / Continuous Deployment | ciągła integracja / ciągłe wdrażanie | CI/CD |
| continuous risk assessment | ciągła ocena ryzyka |  |
| contributions / contributors | wkład (w projekt) / współtwórcy |  |
| controller | kontroler |  |
| cosine similarity | podobieństwo cosinusowe |  |
| covert channel | kanał ukryty |  |
| crafted request | spreparowane żądanie |  |
| Create, Read, Update, Delete | tworzenie, odczytywanie, aktualizowanie, usuwanie | CRUD |
| credential recovery | odzyskiwanie poświadczeń |  |
| credential revocation | unieważnianie danych uwierzytelniających |  |
| credential rotation | rotacja poświadczeń |  |
| credential stuffing | — |  |
| credentials | poświadczenia | ASI 2026 – dane uwierzytelniające. |
| cross-JWT confusion | pomylenie różnych JWT (cross-JWT confusion) |  |
| cross-mapping | mapowanie wzajemnych powiązań |  |
| cross-modal attack | atak wykorzystujący wiele modalności |  |
| cross-tenant vector bleed | przenikanie danych wektorowych między dzierżawcami |  |
| crossover insight | wnioski z analizy wzajemnych powiązań |  |
| crypto agility | zwinność kryptograficzna (crypto agility) |  |
| cryptographic identity | tożsamość kryptograficzna |  |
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
| decision pathways | ścieżki decyzyjne |  |
| deep links | linki głębokie |  |
| default-deny egress | domyślna blokada wychodzącego ruchu sieciowego |  |
| defense in depth | obrona w głąb |  |
| denial of service (DoS) | odmowa usługi | skrót DoS bez zmian |
| deny by default / explicit grants | domyślnie odmawiać / jawne przyznanie uprawnień |  |
| dependency confusion | — |  |
| dependency lockfile | plik blokady wersji zależności |  |
| deployment admission | weryfikacja przed dopuszczeniem do wdrożenia |  |
| deprecated / legacy | przestarzałe |  |
| deprecated authentication mechanisms | przestarzałe mechanizmy uwierzytelniania |  |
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
| Distributed Denial of Service | rozproszona odmowa usługi | DDoS |
| domain parameters | parametry dziedziny |  |
| downstream / upstream components | komponenty podrzędne / nadrzędne |  |
| draft | wstępny projekt |  |
| drift | odchylenie |  |
| drift detection | wykrywanie odchyleń |  |
| dual control | kontrola dwuosobowa |  |
| eavesdropping | podsłuch |  |
| economy of design | ekonomia projektowania |  |
| edition | edycja |  |
| egress allowlist | lista dozwolonych miejsc docelowych połączeń wychodzących |  |
| elevation of privilege | eskalacja uprawnień |  |
| embeddings | osadzenia (embeddings) | ASI 2026 – reprezentacje wektorowe. |
| emergent behavior | zachowanie emergentne |  |
| encrypt-then-MAC | — | nazwa trybu |
| encryption keys | klucze szyfrujące |  |
| endpoint | — | nie "punkt końcowy" |
| Endpoint Detection & Response | wykrywanie zagrożeń i reagowanie na nie na urządzeniach końcowych | EDR |
| entitlements | uprawnienia |  |
| entry lead | osoba odpowiedzialna za kategorię |  |
| enumeration | enumeracja |  |
| Environment Isolation | Izolacja środowisk | NHI8 |
| escaping | escapowanie |  |
| EU AI Act | unijny akt w sprawie sztucznej inteligencji (AI Act) |  |
| Example Attack Scenarios / Scenario #1 | Przykładowe scenariusze ataków / Scenariusz nr 1 | zgodnie z LLM Top 10 |
| exception traces | ślady wyjątków |  |
| Excessive Agency | Nadmierna sprawczość | nazwa ryzyka LLM |
| execution sandbox | izolowane środowisko wykonawcze |  |
| execution timeouts | limity czasu wykonania |  |
| explainability | wyjaśnialność |  |
| explainability fabrications | fabrykowanie wyjaśnień |  |
| exploit (rzecz.) | exploit |  |
| Exploitability | Możliwość wykorzystania | tabela ryzyka |
| extended thinking | rozszerzone rozumowanie (extended thinking) |  |
| fail closed | przejście w stan bezpiecznej odmowy w przypadku awarii |  |
| fail secure by default | domyślne zachowanie bezpiecznego stanu w przypadku awarii |  |
| fake explainability | pozorna wyjaśnialność |  |
| fallback | mechanizm obsługi zastępczej |  |
| fan-out | rozprzestrzenianie się skutków na wiele komponentów |  |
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
| forensic traceability | możliwość prześledzenia działań na potrzeby informatyki śledczej |  |
| Forgot password | „Nie pamiętam hasła" | nazwa funkcji UI |
| fork-PR campaign | kampania ataków wykorzystująca forki i PR |  |
| forward secrecy | utajnianie z wyprzedzeniem (forward secrecy) | ASI 2026 – zachowanie poufności poprzednich sesji. |
| frameworks | frameworki |  |
| fresh attestation | aktualne poświadczenie |  |
| Frontispiece | Strona tytułowa |  |
| fuzzing | — |  |
| gateway servers | serwery bramek |  |
| gating actions | uzależnianie wykonania działań od wyniku kontroli bezpieczeństwa |  |
| GDPR | RODO | oficjalna polska nazwa |
| generation audit trail | ścieżka audytowa generowania |  |
| globally adopted standard | standard powszechnie stosowany na świecie |  |
| goal drift | odchylenie od celu |  |
| goal manipulation | manipulacja celem |  |
| goal-lock drift | stopniowe odchylenie od ustalonego celu |  |
| Google Dorking | — |  |
| governance drift | stopniowe odchylenie od zasad nadzoru |  |
| graceful degradation | kontrolowane ograniczanie funkcjonalności | Zatwierdzone zamiast „kontrolowana degradacja”. |
| gradient oracle | wyrocznia gradientowa |  |
| grant (OAuth) | — | nie "przyznanie" |
| granular attack pathways | szczegółowe ścieżki ataku |  |
| grounding | ugruntowywanie (grounding) |  |
| guardrails | mechanizmy ochronne (guardrails) | ASI 2026 – mechanizmy zabezpieczające. |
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
| human gates | punkty wymagające zatwierdzenia przez człowieka |  |
| human oversight | nadzór człowieka |  |
| Human Use of NHI | Wykorzystywanie tożsamości nieosobowych przez ludzi | NHI10 |
| Human-Agent Trust Exploitation | Wykorzystywanie zaufania człowieka do agenta | ASI09 |
| human-in-the-loop | z udziałem człowieka (human-in-the-loop) | ASI 2026 – udział człowieka w procesie decyzyjnym. |
| human-verified tag | znacznik weryfikacji przez człowieka |  |
| hybrid penetration testing | testy penetracyjne hybrydowe |  |
| Identity & Access Management | zarządzanie tożsamością i dostępem | IAM |
| Identity and Privilege Abuse | Nadużywanie tożsamości i uprawnień | ASI03 |
| identity attestation | poświadczenie tożsamości |  |
| identity proofing | potwierdzenie tożsamości |  |
| Identity Provider (IdP) | dostawca tożsamości (IdP) |  |
| identity-centric risks | zagrożenia związane z tożsamością |  |
| immutable infrastructure | infrastruktura niezmienna (immutable) |  |
| Impacts / Technical Impact / Business Impacts | Wpływ / Wpływ techniczny / Wpływ biznesowy | tabela ryzyka |
| Improper Offboarding | Nieprawidłowe wycofywanie tożsamości z użycia | NHI1 |
| Improper Output Handling | Nieprawidłowa obsługa danych wyjściowych |  |
| inactivity timeout | limit czasu bezczynności |  |
| incident response plan | plan reagowania na incydenty |  |
| Indirect Prompt Injection | — |  |
| ingestion sources | źródła danych wejściowych |  |
| initialization vectors | wektory inicjujące |  |
| Insecure Authentication | Niedostatecznie zabezpieczone uwierzytelnianie | NHI4 |
| Insecure Cloud Deployment Configurations | Niedostatecznie zabezpieczone konfiguracje wdrożeń w chmurze | NHI6 |
| Insecure Inter-Agent Communication | Niezabezpieczona komunikacja między agentami | ASI07 |
| Insider Threat Program | program przeciwdziałania zagrożeniom wewnętrznym |  |
| Integer Factorization (kryptografia) | faktoryzacja liczb całkowitych |  |
| integer overflow | przepełnienie liczb całkowitych |  |
| integrity hash | wartość skrótu służąca do weryfikacji integralności |  |
| intended function | zamierzona funkcja |  |
| intent capsule | kapsuła intencji |  |
| intent gate | brama intencji |  |
| intentionally vulnerable | celowo podatne |  |
| intermediary layer | warstwa pośrednicząca |  |
| introspection | introspekcja |  |
| invariant properties | właściwości niezmienne |  |
| inventory (assets/hosts) | inwentarz (zasobów/hostów) |  |
| inversion (embedding) | inwersja (osadzeń) |  |
| Is the API Vulnerable? | Czy API jest podatne? |  |
| jailbreaking | łamanie zabezpieczeń (jailbreaking) | „jailbreak" bez tłumaczenia |
| Just-in-Time | dostęp na żądanie | JIT |
| key agreement | uzgadnianie klucza |  |
| key confusion | — (z opisem PL w nawiasie) |  |
| key material | materiał klucza |  |
| key revocation | unieważnianie kluczy |  |
| key rotation | rotacja kluczy |  |
| key stretching | rozciąganie klucza (key stretching) |  |
| key vault | skarbiec kluczy (key vault) |  |
| key wrapping | opakowywanie kluczy (key wrap) | wrap key → klucz opakowujący |
| kill chain | łańcuch ataku (kill chain) |  |
| kill switch | mechanizm awaryjnego wyłączania |  |
| KV cache | pamięć podręczna KV (KV cache) |  |
| lateral movement | ruch boczny (lateral movement) | ASI 2026 – ruch lateralny. |
| Least Agency | zasada minimalnej sprawczości |  |
| lethal trifecta | „zabójcza triada" (lethal trifecta) |  |
| LFI / RFI | — | nazwy klas ataków |
| lineage | rodowód (lineage) |  |
| linting | statyczna kontrola jakości kodu |  |
| live-fire exercise | ćwiczenie praktyczne z rzeczywistym wykonaniem działań reagowania (live-fire) |  |
| livelocks | uwięzienia |  |
| load balancer | moduł równoważenia obciążenia |  |
| log injection | wstrzyknięcie do logów (log injection) |  |
| Long-Lived Secrets | Sekrety o długim okresie ważności | NHI7 |
| long-term memory drift | stopniowe odchylenie zawartości pamięci długotrwałej |  |
| lookup secrets | sekrety odszukiwane (lookup secrets) |  |
| loop amplification | wzmacnianie skutków działania pętli |  |
| loss of accountability | utrata rozliczalności |  |
| loss of governance | utrata nadzoru |  |
| low-resource languages | języki o niskich zasobach |  |
| MAC (Message Authentication Code) | kod MAC |  |
| MAC tag | znacznik MAC |  |
| Machine Learning Bill of Materials | wykaz komponentów uczenia maszynowego | ML-BOM |
| Machine Learning Operations | zarządzanie operacyjne procesami uczenia maszynowego | MLOps |
| magic bytes | „magiczne bajty" |  |
| Major.Minor.Patch | — (z rozwinięciem PL w nawiasie) |  |
| malformed packets | zniekształcone pakiety |  |
| mapping matrix | macierz powiązań |  |
| masked (dane) | maskowane |  |
| mass assignment | — | nazwa podatności |
| media types | typy mediów |  |
| membership inference | wnioskowanie o przynależności do zbioru treningowego | Zatwierdzone zamiast „wnioskowanie o członkostwie”. |
| Memorized Secrets (NIST) | „zapamiętane sekrety" (Memorized Secrets) |  |
| Memory & Context Poisoning | Zatruwanie pamięci i kontekstu | ASI06 |
| memory decay | stopniowe zmniejszanie znaczenia informacji przechowywanych w pamięci |  |
| memory segmentation | segmentacja pamięci |  |
| merge queue | kolejka scalania zmian |  |
| message body | treść komunikatu |  |
| message fingerprint | odcisk cyfrowy komunikatu |  |
| microservices | mikrousługi |  |
| middleware | oprogramowanie pośredniczące |  |
| misaligned & deceptive behaviors | zachowania niezgodne z założeniami i wprowadzające w błąd |  |
| mitigate | ograniczać / przeciwdziałać |  |
| mitigating controls | mechanizmy kompensujące |  |
| mitigation mapping | mapowanie środków zaradczych |  |
| mitigations | środki zaradcze |  |
| mix-up attacks | ataki mix-up |  |
| model fingerprinting | identyfikacja modelu na podstawie charakterystycznych cech (fingerprinting) |  |
| model-level risks | zagrożenia na poziomie modelu |  |
| multi-factor authentication (MFA) | uwierzytelnianie wieloskładnikowe | skrót MFA bez zmian |
| multi-tenant | wielodostępny | tenant → najemca |
| multi-tool chain exploitation | wykorzystanie łańcucha narzędzi do ataku |  |
| mutation (GraphQL) | mutacja GraphQL |  |
| mutual authentication | wzajemne uwierzytelnianie |  |
| Mutual Transport Layer Security | TLS z wzajemnym uwierzytelnianiem | mTLS |
| n.d. (APA) | b.d. | w tekście i bibliografii |
| namespace | przestrzeń nazw |  |
| network bandwidth | przepustowość sieci |  |
| NHI Reuse | Ponowne wykorzystywanie tożsamości nieosobowych | NHI9 |
| Non-Functional Attributes | atrybuty pozafunkcjonalne | NFA |
| non-human credentials | dane uwierzytelniające tożsamości nieosobowych |  |
| Non-Human Identity | tożsamość nieosobowa | NHI |
| non-privileged user | nieuprzywilejowany użytkownik |  |
| nonce | wartość jednorazowa |  |
| Notice | Informacja |  |
| off the shelf tool | gotowe narzędzie z półki |  |
| one time token | token jednorazowy |  |
| one-click authentication | uwierzytelnianie jednym kliknięciem |  |
| one-time audience binding | jednorazowe powiązanie z określonym odbiorcą | Dotyczy danych uwierzytelniających. |
| opaque reasoning | nieprzejrzysty tok rozumowania |  |
| Open-Source Intelligence | wywiad ze źródeł jawnych | OSINT |
| open-weights | o otwartych wagach |  |
| operational sabotage | sabotaż operacyjny |  |
| operational security | bezpieczeństwo operacyjne | OS w AIVSS |
| operations teams | zespoły operacyjne |  |
| optimization abuse | nadużywanie mechanizmów optymalizacji |  |
| orchestration files | pliki orkiestracji |  |
| orchestration logic | logika orkiestracji |  |
| origin (ogólnie) | źródło | nazwy polityk (Same Origin Policy) bez zmian |
| oscillating retries | naprzemienne ponawianie prób |  |
| out-of-band | pozapasmowy (out-of-band) |  |
| out-of-band channel | niezależny kanał komunikacji (out-of-band) | kanał komunikacji niezależny od głównego; odróżniać od „out-of-band” |
| outbound traffic | ruch wychodzący |  |
| outlier vector | wektor odstający |  |
| output calibration | kalibracja predykcji modelu |  |
| over-reliance | nadmierne poleganie |  |
| Overprivileged NHI | Tożsamości nieosobowe z nadmiernymi uprawnieniami | NHI5 |
| overreliance | nadmierne poleganie (na modelu) |  |
| Padding Oracle | — | nazwa ataku |
| padding schemes | schematy dopełnienia |  |
| parasitic behavior | zachowanie pasożytnicze |  |
| passive artifact | artefakt traktowany wyłącznie jako dane, bez wykonywania jego zawartości |  |
| passkeys | — | nazwa technologii FIDO |
| passphrase | fraza hasłowa |  |
| password brute force | łamanie haseł metodą siłową |  |
| password strength meter | miernik siły hasła |  |
| path traversal | — |  |
| payload | ładunek (payload) |  |
| peer-agent messages | komunikaty od równorzędnych agentów |  |
| peers (WebRTC) | uczestnicy |  |
| penetration testing | testy penetracyjne |  |
| perimeter-based security | zabezpieczenia oparte na ochronie perymetrycznej |  |
| permissive (policy) | liberalna (polityka) |  |
| persistence | utrzymanie dostępu |  |
| persistent attack surface | trwale utrzymująca się powierzchnia ataku |  |
| persistent unauthorized behavior | utrwalone nieautoryzowane zachowanie |  |
| Personally Identifiable Information (PII) / PHI | dane osobowe umożliwiające identyfikację (PII) / chronione informacje o zdrowiu (PHI) | PHI z LLM 2026 |
| persuasive explainability | perswazyjna wyjaśnialność |  |
| placeholder expansion | rozwijanie symboli zastępczych |  |
| plain text | tekst jawny |  |
| plan-divergence detection | wykrywanie odstępstw od planu |  |
| policy decision point | punkt decyzyjny polityk | ASI 2026 – punkt podejmowania decyzji dotyczących polityk (PDP). |
| policy enforcement | egzekwowanie polityk |  |
| policy enforcement point | punkt egzekwowania polityk | PEP |
| policy engine | silnik polityk |  |
| policy gating | warunkowe zatwierdzanie zmian polityk |  |
| policy-as-code enforcement | egzekwowanie polityk zapisanych jako kod |  |
| port scanning | skanowanie portów |  |
| Principle of Least Privilege (POLP) | zasada najmniejszych uprawnień (POLP) |  |
| prioritization | ustalanie priorytetów |  |
| privacy-enhancing technologies | technologie wzmacniające prywatność |  |
| privilege compromise | naruszenie bezpieczeństwa uprawnień |  |
| privilege confusion | nieprawidłowe rozpoznawanie uprawnień |  |
| privilege escalation | eskalacja uprawnień | wariant „elevation of privilege" |
| privilege misuse | niewłaściwe wykorzystanie uprawnień |  |
| privileged follow-up workflow | następczy uprzywilejowany przepływ pracy |  |
| procurement | zakup |  |
| production / staging / test / development | produkcyjne / przedprodukcyjne (staging) / testowe / deweloperskie |  |
| progress caps | ograniczenia postępu realizacji zadań |  |
| Project Sponsors | sponsorzy projektu |  |
| Project Supporters | organizacje wspierające projekt |  |
| promotion boundary | granica promowania |  |
| prompt | polecenie | W AI/LLM: „polecenie”; „monit” tylko dla komunikatów interfejsu. ASI 2026 – prompt. |
| prompt engineering | inżynieria poleceń |  |
| prompt injection | wstrzykiwanie poleceń | ASI 2026 – Prompt Injection. |
| prompt leakage | wyciek treści polecenia |  |
| prompt override | nadpisanie promptu |  |
| prompt template | szablon polecenia |  |
| prompt-and-response pair | para polecenie–odpowiedź |  |
| prompt-carrier detection | wykrywanie nośników promptów |  |
| proof of concept (PoC) | dowód koncepcji (proof of concept) |  |
| Proof-of-Possession, DPoP, PKCE, PAR, JAR, mTLS | — | nazwy mechanizmów OAuth |
| property-based testing | testowanie oparte na właściwościach |  |
| protocol downgrade | obniżenie poziomu bezpieczeństwa protokołu |  |
| protocol pinning | wymuszanie określonej wersji protokołu |  |
| prototype pollution | — | nazwa podatności |
| provenance | pochodzenie |  |
| provenance attestation | atestacja pochodzenia |  |
| provenance score | ocena wiarygodności pochodzenia danych |  |
| public client | klient publiczny |  |
| Public Key Infrastructure | infrastruktura klucza publicznego | PKI |
| public review | konsultacje publiczne |  |
| purged (dane) | usuwane |  |
| push bombing | — |  |
| quantitative scoring categories | kategorie ilościowej oceny punktowej |  |
| quantization | kwantyzacja |  |
| quarantine | kwarantanna |  |
| query batching | grupowanie zapytań (query batching) |  |
| query string | ciąg zapytania |  |
| queue storm | lawinowy wzrost liczby elementów w kolejce |  |
| quota | przydział |  |
| race conditions | wyścigi (race conditions) |  |
| rate limiting | ograniczanie częstotliwości żądań |  |
| re-authentication | ponowne uwierzytelnienie |  |
| re-ingestion | ponowne wprowadzanie danych |  |
| re-ranking | ponowne szeregowanie (re-ranking) |  |
| recovery and reintegration | odtwarzanie i ponowna integracja |  |
| red flag | sygnał ostrzegawczy |  |
| red teaming | testy red team / red teaming |  |
| redirect URI | URI przekierowania |  |
| reference tokens | tokeny referencyjne |  |
| References / External | Źródła / Zewnętrzne | zgodnie z ASVS |
| reflected prompts | odzwierciedlone prompty |  |
| relative path | ścieżka względna |  |
| release candidate | wersja kandydująca (release candidate) |  |
| release gate | bramka wydania |  |
| Release Notes | Informacje o wersji |  |
| Relying Party (RP) | strona ufająca (Relying Party, RP) |  |
| Remote Code Execution | zdalne wykonanie kodu | RCE |
| replay attacks | ataki powtórzeniowe |  |
| representation smuggling | przemycanie szkodliwych treści za pomocą alternatywnych reprezentacji danych |  |
| repudiation & untraceability | wyparcie się działania i brak możliwości jego prześledzenia |  |
| request body | treść żądania |  |
| request smuggling | — |  |
| request target | cel żądania |  |
| resource owner (RO) | właściciel zasobu (RO) |  |
| resource server (RS) | serwer zasobów (RS) |  |
| resource starvation | zagłodzenie zasobów |  |
| resource-demanding | zasobożerny |  |
| response splitting | — |  |
| restricted execution environment | środowisko wykonawcze o ograniczonych możliwościach |  |
| retention | retencja |  |
| retirement (plan/strategy) | wycofanie z użytku |  |
| retrieval jamming | zagłuszanie wyszukiwania (retrieval jamming) |  |
| retrieval manipulation | manipulowanie procesem pobierania danych |  |
| Retrieval-Augmented Generation | generowanie wspomagane wyszukiwaniem | RAG |
| reversibility classification | klasyfikacja odwracalności działań |  |
| revoke (token) | odwołać | odróżnić od "unieważnić" (invalidate) |
| reward hacking | wykorzystywanie luk w mechanizmie nagradzania | ASI 2026 – manipulowanie mechanizmem nagradzania. |
| risk | ryzyko |  |
| risk assessment | ocena ryzyka |  |
| risk budget | budżet ryzyka |  |
| risky components | „komponenty ryzykowne" | zdefiniowany termin, w cudzysłowie |
| Rogue Agents | Agenci działający niezgodnie z przeznaczeniem | ASI10 |
| rollback | przywracanie poprzedniej wersji | Wariant ogólny zatwierdzono zamiast „wycofanie zmian”. ASI 2026 – wycofanie zmian. |
| root cause | przyczyna źródłowa |  |
| root LLM vulnerabilities | źródłowe podatności dużych modeli językowych |  |
| Rule of Two | reguła dwóch (Rule of Two) |  |
| rule-based systems | systemy oparte na regułach |  |
| S3 bucket | zasobnik S3 |  |
| safety alignment | dostosowanie bezpieczeństwa (safety alignment) |  |
| salami attacks / logic bombs / time bombs | ataki salami / bomby logiczne / bomby czasowe |  |
| salt | sól |  |
| sandbox escape | wyjście z izolowanego środowiska wykonawczego |  |
| sandboxing | — |  |
| sanitize / sanitization | sanityzować / sanityzacja |  |
| SBOM (Software Bill of Materials) | — | ASI 2026 – wykaz komponentów oprogramowania (SBOM). |
| scalping | odsprzedaż po wyższej cenie (scalping) |  |
| schema validation | walidacja schematem | ASI 2026 – walidacja schematów. |
| schema-based response validation | walidacja odpowiedzi schematem |  |
| scheming | skryte realizowanie innych celów |  |
| scoring framework | system oceny punktowej |  |
| Secret Leakage | Wyciek sekretów | NHI2 |
| secret questions | „pytania bezpieczeństwa" |  |
| secure baseline | bezpieczna linia bazowa |  |
| Secure SDLC | bezpieczny cykl życia wytwarzania oprogramowania |  |
| security awareness | świadomość zagrożeń związanych z bezpieczeństwem |  |
| security controls | mechanizmy bezpieczeństwa |  |
| security gate | mechanizm kontroli bezpieczeństwa |  |
| security headers | nagłówki bezpieczeństwa |  |
| security misconfiguration | błędna konfiguracja zabezpieczeń |  |
| security patches / unpatched | poprawki bezpieczeństwa / niezałatane |  |
| security posture | poziom bezpieczeństwa | (alternatywa: "postawa bezpieczeństwa") |
| Security Weakness | Słaby punkt bezpieczeństwa | tabela ryzyka |
| seed / seeding | ziarno / zasilanie generatora (seeding) |  |
| self-contained tokens | tokeny samowystarczalne |  |
| self-reinforcing contamination | samowzmacniające się skażenie danych |  |
| self-replication | samopowielanie |  |
| self-signed certificates | certyfikaty samopodpisane |  |
| semantic alignment | zgodność semantyczna |  |
| semantic cache | semantyczna pamięć podręczna |  |
| semantic divergence | rozbieżność semantyczna |  |
| semantic firewalls | zapory semantyczne |  |
| semantic validation | walidacja semantyczna |  |
| sender-constrained token | token kryptograficznie powiązany z nadawcą |  |
| sender-constrained tokens | tokeny ograniczone do nadawcy (sender-constrained) |  |
| sensitive actions | działania wrażliwe z punktu widzenia bezpieczeństwa |  |
| separation of duties | rozdzielenie obowiązków |  |
| serverless | kod bezserwerowy |  |
| service accounts | konta usługowe |  |
| service disruption | zakłócenie działania usługi |  |
| service mesh | — |  |
| service rate | wydajność obsługi |  |
| severity ranking | klasyfikacja według poziomu ważności |  |
| shadow mode | tryb analizy bez uprawnień do wprowadzania zmian (shadow mode) |  |
| side channel | kanał boczny |  |
| signaling / signaling server | sygnalizacja / serwer sygnalizacyjny |  |
| signed envelope | podpisana cyfrowo koperta |  |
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
| Software Development Kit | zestaw narzędzi programistycznych | SDK |
| Software Development LifeCycle (SDLC) | cykl życia wytwarzania oprogramowania (SDLC) |  |
| something you know | „coś, co wiesz" | triada uwierzytelniania |
| source attribution | identyfikacja źródła pochodzenia |  |
| spending limit / billing alerts | limit wydatków / alerty rozliczeniowe |  |
| sponge examples | przykłady gąbkowe (sponge examples) |  |
| spoofing / tampering (STRIDE) | — (z opisem PL w nawiasie) |  |
| SQL/LDAP/XPath/LaTeX injection itp. | wstrzyknięcie SQL/LDAP/XPath/LaTeX | rodzina "wstrzyknięć" |
| SSRF | — |  |
| stack traces | ślady stosu |  |
| stateful / stateless | stanowy / bezstanowy |  |
| static component inventory | statyczna ewidencja komponentów |  |
| static credentials | statyczne dane uwierzytelniające |  |
| step-up authentication | uwierzytelnianie stopniowe |  |
| storage exhaustion | wyczerpanie przestrzeni dyskowej |  |
| strengthening assurance | zwiększanie poziomu pewności co do bezpieczeństwa |  |
| stylometric heuristics | heurystyki stylometryczne |  |
| sub-users | podużytkownicy |  |
| supply-chain transparency | przejrzystość łańcucha dostaw |  |
| symlinks | dowiązania symboliczne |  |
| system prompt | polecenie systemowe | Zatwierdzone zamiast „monit systemowy”. |
| tabletop exercise | ćwiczenie symulacyjne przy stole (tabletop) |  |
| taint tracking | śledzenie przepływu niezaufanych danych |  |
| tamper-evident logs | dzienniki umożliwiające wykrycie nieuprawnionych modyfikacji |  |
| tamper-evident storage | przechowywanie z możliwością wykrycia nieautoryzowanych modyfikacji |  |
| tampering (ogólnie) | manipulacja |  |
| tenancy | przynależność do dzierżawcy |  |
| tenant | najemca |  |
| the Fallacy of Testability | Złudzenie testowalności |  |
| third-party | strona trzecia / strony trzecie |  |
| third-party integrated identities | tożsamości podmiotów trzecich zintegrowane z systemem |  |
| thread starvation | zagłodzenie wątków |  |
| thread-safe | bezpieczny wątkowo |  |
| Threat Agents / Attack Vectors | Źródła zagrożeń / Wektory ataku | tabela ryzyka |
| threat awareness | świadomość zagrożeń |  |
| threat modeling | modelowanie zagrożeń |  |
| throttle / throttling | dławić (throttling) | Tryb rozkazujący „dław”. ASI 2026 – ograniczanie tempa wykonywania operacji. Dla rzeczownika „throttling”. |
| throwaway identities | tożsamości jednorazowe |  |
| thumbnails | miniatury |  |
| tick marks | symbole zaznaczenia |  |
| Time to Live | czas życia | TTL |
| time-to-revoke | czas unieważnienia uprawnień lub poświadczeń |  |
| TLS handshake | uzgadnianie TLS |  |
| TOCTOU (time-of-check to time-of-use) | — |  |
| token issuer | wystawca tokena |  |
| tool fan-out | równoległe wywoływanie wielu narzędzi |  |
| Tool Misuse and Exploitation | Niewłaściwe użycie i nadużywanie narzędzi | ASI02 |
| tool qualification | ocena narzędzia przed dopuszczeniem do użytkowania |  |
| tool-definition snapshotting | utrwalanie migawek definicji narzędzi |  |
| Tor exit nodes | węzły wyjściowe sieci Tor |  |
| TOTP (Time-based One-Time Password) | hasła jednorazowe oparte na czasie (TOTP) |  |
| traceability | możliwość prześledzenia pochodzenia i historii zmian |  |
| trackers (użytkowników) | trackery użytkowników |  |
| training data governance | zarządzanie danymi treningowymi |  |
| transitive dependencies | zależności przechodnie |  |
| trust mark | znak zaufania |  |
| trust poisoning | zatruwanie mechanizmów zaufania |  |
| trust score | ocena wiarygodności |  |
| trust zones | strefy zaufania |  |
| trusted root | zaufany korzeń łańcucha zaufania |  |
| trusted service layer | zaufana warstwa usługowa |  |
| type juggling / type confusion | — | nazwy podatności |
| typed contracts | typowane kontrakty |  |
| UI redress attacks | ataki podmiany interfejsu użytkownika |  |
| Unexpected Code Execution | Nieoczekiwane wykonanie kodu | ASI05. W tytule zachowano skrót RCE z oryginału. |
| unexpected RCE & code attacks | nieoczekiwane zdalne wykonanie kodu i ataki wykorzystujące kod |  |
| unified view of AI security | spójny obraz bezpieczeństwa sztucznej inteligencji |  |
| unlearning | oduczanie (unlearning) |  |
| unmanaged code | kod niezarządzany |  |
| untrusted data/input | niezaufane dane (wejściowe) |  |
| untyped natural-language inputs | nietypowane dane wejściowe w języku naturalnym |  |
| URL parser | parser URL |  |
| URL schemes | schematy URL |  |
| use-after-free | — |  |
| user agent | agent użytkownika |  |
| user prompt | polecenie użytkownika |  |
| user stories | historyjki użytkownika |  |
| user trackers | trackery użytkowników |  |
| validation gates | punkty kontrolne walidacji |  |
| Vector and Embedding Weaknesses | Słabości wektorów i reprezentacji wektorowych |  |
| vector store / vector database | baza wektorowa |  |
| vendor neutral | neutralny wobec dostawców |  |
| vendors | dostawcy |  |
| Verify that... | Zweryfikuj, że... | kluczowy wzorzec — każde wymaganie |
| vibe coding | — |  |
| Vulnerable Third-Party NHI | Podatne tożsamości nieosobowe podmiotów trzecich | NHI3 |
| watchdog agents | agenci monitorujący |  |
| weakness | słaby punkt |  |
| Weakness Prevalence / Weakness Detectability | Powszechność / Wykrywalność słabego punktu | tabela ryzyka |
| weaponized explainability | wykorzystanie wyjaśnialności do celów ataku |  |
| web applications | aplikacje webowe |  |
| Web Cache Deception | — |  |
| web fonts | fonty webowe |  |
| webhooks | webhooki |  |
| website / web site | strona internetowa |  |
| WebSocket handshake | uzgadnianie WebSocket |  |
| wildcard certificates | certyfikaty typu wildcard |  |
| work (w nocie licencyjnej) | dokument | nie „utwór" |
| workflow baseline | wzorzec bazowy przepływu pracy |  |
| workload attestation | atestacja środowiska uruchomieniowego obciążenia |  |
| workload identity | tożsamość obciążenia |  |
| wrap key | klucz opakowujący |  |
| XSS / XXE / XSSI / CSRF | — | nazwy klas ataków |
| Zero Trust | — |  |
| zero-click | — |  |
| zip slip | — |  |

5. Skróty i akronimy pozostawiane bez tłumaczenia
API, SDK, JWT, SAML, OAuth, OIDC, TLS, DTLS, SSL, HTTP(S), URL, URI, UUID, CSPRNG, HSM, TEE, TPM, PKI, CA, WAF, DAST, SAST, SCA, SIEM, SBOM, CI/CD, CVE, CWE, RFC, NIST, FIPS, ISO/IEC, AES, RSA, ECC, ECDH, ECDSA, HMAC, KDF, MAC, GCM, CBC, ECB, PBKDF2, argon2id, scrypt, bcrypt, SRTP, RTP, SDP, STUN, TURN, WebRTC, GraphQL, JSON, XML, CSV, SVG, DOM, CORS, CSP, HSTS, MFA, TOTP, PKCE, DPoP, PAR, JAR, mTLS

Dodatkowe skróty i nazwy z Dodatku E do OWASP Top 10 for Agentic Applications 2026 pozostawiane w oryginalnym zapisie

A2A, AARS, AIBOM, AI, AS, ASI, AWS, BOM, CDR, CLI, CRUD, CV, DB, DDOS / DDoS, DNS, EDR, gRPC, HITL, IAM, ID, IR, JIT, KMS, LLM, MCP, MITM, MLOps, NFA, NHI, NVD, OSINT, OS, PEP / PDP, RAG, RCE, SSH, SSRF, TTL, UI, VS Code, WASM

6. Kontekst projektu (dla wglądu, nieobowiązkowe do wklejenia)
Ten glosariusz powstał przy tłumaczeniu OWASP ASVS 5.0 (Application Security Verification Standard) na język polski — kompletnym, 27 plików: 5 rozdziałów wstępnych, 17 rozdziałów wymagań (V1–V17), 5 załączników (A–E). Tłumaczenie trafiło do forka PiotrKleszcz/OWASP-ASVS-Polish-Translation, branch pl/asvs-5.0-translation, zgłoszone jako Issue #3386 w OWASP/ASVS przed otwarciem PR.

Styl wzorowany na wcześniejszym tłumaczeniu OWASP Top 10 for LLM Applications tego samego autora (OWASP-LLM-Top10-Polish-Translation).

