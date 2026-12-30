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

Wspólny glosariusz terminów wypracowanych w projektach OWASP ASVS 5.0, OWASP API Security Top 10 2023, OWASP LLM Top 10 2026, OWASP AISVS 1.0, OWASP Top 10 for Agentic Applications 2026 i OWASP Mobile Top 10:2024. Hasła uporządkowano alfabetycznie według angielskiego terminu. Zapis „—” oznacza świadome pozostawienie oryginalnej nazwy bez tłumaczenia.

**Zasada dotycząca „prompt”:** w kontekście AI/LLM tłumaczymy jako „polecenie” (np. *system prompt* → „polecenie systemowe”, *prompt injection* → „wstrzykiwanie poleceń”). „Monit” jest dopuszczalny wyłącznie dla komunikatu interfejsu lub systemu kierowanego do użytkownika, a nie dla instrukcji przekazywanej modelowi.

**ASI 2026** w kolumnie „Uwagi” oznacza wariant stosowany w polskim tłumaczeniu OWASP Top 10 for Agentic Applications 2026. W tym projekcie zachowujemy angielskie nazwy technik *Prompt Injection* i *Indirect Prompt Injection*.

**Mobile Top 10:2024** w kolumnie „Uwagi” oznacza termin lub wariant kontekstowy przyjęty w polskim tłumaczeniu OWASP Mobile Top 10:2024. Oznaczenie Mobile Top 10:2016 dotyczy historycznych nazw kategorii z grafiki porównawczej.

| Angielski | Polski | Uwagi |
|---|---|---|
| access token | token dostępu |  |
| account hijacking | przejęcie konta | Mobile Top 10:2024. |
| account lockout | blokowanie kont |  |
| account takeover | przejęcie konta |  |
| action request | żądanie wykonania działania | Mobile Top 10:2024. |
| Activity (Android) | aktywność | Mobile Top 10:2024. |
| actor ID | identyfikator podmiotu wykonującego działanie | Mobile Top 10:2024. |
| adaptive response | odpowiedź adaptacyjna |  |
| adaptive trust calibration | adaptacyjna kalibracja zaufania |  |
| adding noise | dodawanie szumu | Mobile Top 10:2024. |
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
| AI training parameters | parametry trenowania modeli AI | Mobile Top 10:2024. |
| AI-assisted secure coding | bezpieczne tworzenie kodu wspomagane przez AI |  |
| AI-mediated code | kod powstały przy udziale AI |  |
| AIVSS Core Risk | podstawowa kategoria ryzyka AIVSS |  |
| allowlist | lista dozwolonych | nie "biała lista"/"whitelist" |
| alternate channels | alternatywne kanały komunikacji | Mobile Top 10:2024. |
| anonymization | anonimizacja | Mobile Top 10:2024. |
| anonymous backend API execution | anonimowe wywoływanie API backendu | Mobile Top 10:2024. |
| ANSI escape sequences | sekwencje ucieczki ANSI |  |
| anthropomorphic cues | sygnały sugerujące ludzkie cechy |  |
| anthropomorphism | antropomorfizacja |  |
| API call | wywołanie API |  |
| API keys | klucze API |  |
| API Specific / Business Specific (tabela ryzyka) | Zależne od API / Zależny od biznesu | końcówka wg rodzaju nagłówka kolumny |
| API stack | stos API |  |
| app binaries | pliki binarne aplikacji | Mobile Top 10:2024. |
| app bundle | pakiet aplikacji | Mobile Top 10:2024. |
| app provider | dostawca aplikacji | Mobile Top 10:2024. |
| app signing | podpisywanie aplikacji | Mobile Top 10:2024. |
| app signing keys | klucze do podpisywania aplikacji | Mobile Top 10:2024. |
| app store | sklep z aplikacjami | Mobile Top 10:2024. |
| application crashes | awarie aplikacji | Mobile Top 10:2024. |
| application disruption | zakłócenie działania aplikacji | Mobile Top 10:2024. |
| application logic | logika aplikacji | Mobile Top 10:2024. |
| Application Programming Interface | interfejs programowania aplikacji (API) | pełna forma przy pierwszym wystąpieniu |
| application provisioning | przygotowywanie i udostępnianie aplikacji | Mobile Top 10:2024. |
| application sandbox | izolowane środowisko aplikacji (sandbox) | Mobile Top 10:2024. |
| approval fatigue | zmęczenie zatwierdzaniem |  |
| arbitrary code execution | wykonanie dowolnego kodu | Mobile Top 10:2024. |
| architectural spikes | — (z "tzw.") | żargon agile |
| arms race | wyścig zbrojeń | Mobile Top 10:2024. |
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
| authentication materials | dane wykorzystywane do uwierzytelniania | Mobile Top 10:2024. |
| authentication scheme | schemat uwierzytelniania | Mobile Top 10:2024. |
| authentication token | token uwierzytelniający |  |
| authority bias | efekt autorytetu |  |
| authorization flow | przepływ autoryzacji |  |
| authorization scheme | schemat autoryzacji | Mobile Top 10:2024. |
| authorization server (AS) | serwer autoryzacji (AS) |  |
| authorized scope | dozwolony zakres działania |  |
| automated containment | automatyczne działania ograniczające skutki incydentu |  |
| automated scanning tools | zautomatyzowane narzędzia skanujące | Mobile Top 10:2024. |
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
| backup mode | tryb tworzenia kopii zapasowych | Mobile Top 10:2024. |
| bearer token | token typu bearer | Mobile Top 10:2024. |
| behavioral assurance | zapewnienie zgodności zachowania z założeniami |  |
| behavioral attestation | poświadczenie zgodności zachowania |  |
| behavioral baseline | wzorzec bazowy zachowania |  |
| behavioral detection | wykrywanie na podstawie analizy zachowania |  |
| behavioral divergence | odchylenie zachowania od założeń |  |
| behavioral integrity | integralność zachowania |  |
| behavioral manifest | manifest zachowania |  |
| Bill of Materials | wykaz komponentów | BOM |
| billing | rozliczanie opłat | Mobile Top 10:2024. |
| binary attacks | ataki na kod binarny | Mobile Top 10:2024. |
| binary format | format binarny | Mobile Top 10:2024. |
| binary modification | modyfikacja kodu binarnego | Mobile Top 10:2024. |
| binary protection | zabezpieczenia kodu binarnego | Mobile Top 10:2024. |
| biometrically locked secrets | sekrety zabezpieczone biometrycznie | Mobile Top 10:2024. |
| black box testing | testowanie „czarnoskrzynkowe" |  |
| blackmail | szantaż | Mobile Top 10:2024. |
| blast radius | zasięg rażenia (blast radius) | ASI 2026 – zasięg potencjalnych szkód. |
| blind SSRF | — | odmiana nazwy ataku |
| blindly follow (redirects) | bezrefleksyjnie podążać (za przekierowaniami) |  |
| blindspot | martwe pole |  |
| BOLA / BOPLA / IDOR | — | nazwy klas podatności OWASP API |
| bootstrap poisoning | — | Przy pierwszym wystąpieniu z polskim objaśnieniem. |
| breach | naruszenie |  |
| breached passwords | hasła ujawnione w wyciekach |  |
| broken goals | naruszenie integralności celów |  |
| Broken … (nazwy ryzyk) | Niepoprawna/Niepoprawne … |  |
| browsable activity | aktywność dostępna za pośrednictwem przeglądarki | Mobile Top 10:2024. |
| brute forcing (hasła) | ataki siłowe / łamanie metodą siłową |  |
| bucketing | grupowanie danych w przedziały | Mobile Top 10:2024. |
| buffer overflow | przepełnienie bufora |  |
| bug bounty | — |  |
| build | — | żargon |
| build pipeline | potok budowania |  |
| build process | proces budowania | Mobile Top 10:2024. |
| business justification | uzasadnienie biznesowe |  |
| business operations | działalność operacyjna przedsiębiorstwa | Mobile Top 10:2024. |
| by exception (raportowanie) | „przez wyjątek" | żargon audytowy |
| cache | pamięć podręczna (cache) |  |
| cache control directives | dyrektywy kontroli pamięci podręcznej |  |
| call for data | (publiczne) wezwanie do przekazywania danych |  |
| caller's identity | tożsamość podmiotu wysyłającego żądanie | Mobile Top 10:2024. |
| careless handling of PII | nieostrożne postępowanie z danymi osobowymi umożliwiającymi identyfikację | Mobile Top 10:2024. |
| carrier network | sieć operatora komórkowego | Mobile Top 10:2024. |
| Cascading Failures | Awarie kaskadowe | ASI08 |
| cell towers | stacje bazowe telefonii komórkowej | Mobile Top 10:2024. |
| certificate chain verification | weryfikacja łańcucha certyfikatów | Mobile Top 10:2024. |
| certificate inspection | sprawdzanie certyfikatów | Mobile Top 10:2024. |
| certificate pinning | przypinanie certyfikatów |  |
| chained (vulnerabilities) | łączone w łańcuchy |  |
| challenge nonce | wyzwanie (challenge nonce / nonce) |  |
| chapters (OWASP) | oddziały | chapter leaders → liderzy oddziałów |
| cheat sheet | „ściąga" (potocznie) | "Cheat Sheet Series" jako nazwa projektu bez zmian |
| cherry-pick (właściwości) | starannie wybierać |  |
| CI/CD pipeline | potok CI/CD |  |
| cipher strength negotiation | negocjowanie siły szyfrowania | Mobile Top 10:2024. |
| cipher suites | zestawy szyfrów (cipher suites) |  |
| circuit breaker | — | Nazwa wzorca. ASI 2026 – circuit breaker (mechanizm przerywania łańcucha wywołań). |
| claims (JWT/OIDC) | oświadczenia |  |
| clean-label poisoning | clean-label poisoning (zatruwanie danych bez zmiany etykiet) |  |
| cleartext traffic | nieszyfrowany ruch sieciowy | Mobile Top 10:2024. |
| Client Code Quality | Jakość kodu po stronie klienta | Mobile Top 10:2016 – M7. |
| client-side bypass | obejście zabezpieczeń po stronie klienta | Mobile Top 10:2024. |
| clipboard content | zawartość schowka | Mobile Top 10:2024. |
| closed-loop evaluation harness | zautomatyzowany system oceny z zamkniętą pętlą informacji zwrotnych |  |
| cloud metadata service | usługa metadanych chmury |  |
| cloud object storage | obiektowa pamięć masowa w chmurze |  |
| coarse-grained location | przybliżone dane lokalizacyjne | Mobile Top 10:2024. |
| code complexity | złożoność kodu | Mobile Top 10:2024. |
| code flow | przepływ kodu (code flow) |  |
| code hallucination | halucynacja kodu |  |
| code review | przegląd kodu | Mobile Top 10:2024. |
| code tampering | manipulacja kodem | Mobile Top 10:2016 – M8. |
| code-mixed | mieszające języki (code-mixed) |  |
| codebase | baza kodu | Mobile Top 10:2024. |
| collision resistant | odporne na kolizje |  |
| collusion | zmowa |  |
| command injection | wstrzyknięcie poleceń | Mobile Top 10:2024. |
| Command Line Interface | interfejs wiersza poleceń | CLI |
| commercial API keys | klucze API usług komercyjnych | Mobile Top 10:2024. |
| communication channel | kanał komunikacyjny | Mobile Top 10:2024. |
| complete mediation | zasada pełnego pośrednictwa (complete mediation) |  |
| compliance violations | naruszenia wymagań zgodności | CV w AIVSS |
| component trust | zaufanie do komponentów |  |
| component visibility | przejrzystość informacji o komponentach |  |
| compromise | kompromitować / skompromitować |  |
| compromised functionality | naruszenie bezpieczeństwa funkcjonalności aplikacji | Mobile Top 10:2024. |
| concurrent requests | równoczesne żądania |  |
| concurrent sessions | sesje równoczesne (równoległe) |  |
| confabulation | konfabulacja |  |
| confidence-weighted cues | sygnały uwzględniające poziom pewności |  |
| confidential client | klient poufny |  |
| confidential computing | poufne przetwarzanie (confidential computing) |  |
| configuration analysis | analiza konfiguracji | Mobile Top 10:2024. |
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
| Content Provider | dostawca treści (Content Provider) | Mobile Top 10:2024. |
| content sniffing | sniffing treści |  |
| context window | okno kontekstowe |  |
| context-aware access | dostęp uwzględniający kontekst |  |
| context-window pooling | łączenie w oknie kontekstowym (context-window pooling) |  |
| contextual risk scoring | kontekstowa ocena punktowa ryzyka |  |
| contextual validation | walidacja kontekstowa | Mobile Top 10:2024. |
| Continuous Integration / Continuous Deployment | ciągła integracja / ciągłe wdrażanie | CI/CD |
| continuous risk assessment | ciągła ocena ryzyka |  |
| contributions / contributors | wkład (w projekt) / współtwórcy |  |
| control flow | przepływ sterowania | Mobile Top 10:2024. |
| controller | kontroler |  |
| copy protection | zabezpieczenia przed kopiowaniem | Mobile Top 10:2024. |
| core functionality | podstawowa funkcjonalność | Mobile Top 10:2024. |
| cosine similarity | podobieństwo cosinusowe |  |
| countermeasures | środki przeciwdziałania | Mobile Top 10:2024. |
| covert channel | kanał ukryty |  |
| cracking process | proces łamania zabezpieczeń | Mobile Top 10:2024. |
| crafted request | spreparowane żądanie |  |
| crash reports | raporty o awariach | Mobile Top 10:2024. |
| Create, Read, Update, Delete | tworzenie, odczytywanie, aktualizowanie, usuwanie | CRUD |
| credential information leakage | wyciek danych uwierzytelniających | Mobile Top 10:2024. |
| credential management | zarządzanie danymi uwierzytelniającymi | Mobile Top 10:2024. |
| credential recovery | odzyskiwanie poświadczeń |  |
| credential revocation | unieważnianie danych uwierzytelniających |  |
| credential rotation | rotacja poświadczeń |  |
| credential stuffing | — |  |
| credentials | poświadczenia | ASI 2026 – dane uwierzytelniające. Mobile Top 10:2024 – dane uwierzytelniające. |
| critical business logic | krytyczna logika biznesowa | Mobile Top 10:2024. |
| critical data | dane krytyczne | Mobile Top 10:2024. |
| critical system variables | krytyczne zmienne systemowe | Mobile Top 10:2024. |
| cross-JWT confusion | pomylenie różnych JWT (cross-JWT confusion) |  |
| cross-mapping | mapowanie wzajemnych powiązań |  |
| cross-modal attack | atak wykorzystujący wiele modalności |  |
| cross-platform technologies | technologie wieloplatformowe | Mobile Top 10:2024. |
| cross-tenant vector bleed | przenikanie danych wektorowych między dzierżawcami |  |
| crossover insight | wnioski z analizy wzajemnych powiązań |  |
| crypto agility | zwinność kryptograficzna (crypto agility) |  |
| cryptographic identity | tożsamość kryptograficzna |  |
| cryptographic inventory | inwentarz kryptograficzny |  |
| cryptographic keys | klucze kryptograficzne | Mobile Top 10:2024. |
| cryptographic primitives | prymitywy kryptograficzne |  |
| cryptographically secure hash functions | kryptograficznie bezpieczne funkcje skrótu | Mobile Top 10:2024. |
| custom-built tools | narzędzia stworzone specjalnie w tym celu | Mobile Top 10:2024. |
| customer churn | odpływ klientów | Mobile Top 10:2024. |
| customer-facing / partner-facing | skierowane do klientów / do partnerów |  |
| cyber espionage | cyberszpiegostwo | Mobile Top 10:2024. |
| dangerous functionality | „niebezpieczna funkcjonalność" | zdefiniowany termin, w cudzysłowie |
| dangling pointers | wiszące wskaźniki |  |
| data at rest | dane w spoczynku | Mobile Top 10:2024. |
| data bias | zniekształcenia w danych | Mobile Top 10:2024 – stronniczość danych. |
| data blurring | rozmywanie danych | Mobile Top 10:2024. |
| data breach | naruszenie bezpieczeństwa danych | Mobile Top 10:2024. |
| data confidentiality | poufność danych | Mobile Top 10:2024. |
| data corruption | uszkodzenie danych |  |
| data exfiltration | eksfiltracja danych |  |
| data in use / in transit | dane w użyciu / w tranzycie | Mobile Top 10:2024 – data in transit – dane podczas transmisji. |
| data integrity | integralność danych | Mobile Top 10:2024. |
| data integrity checks | kontrole integralności danych | Mobile Top 10:2024. |
| data interception | przechwytywanie danych | Mobile Top 10:2024. |
| data precision reduction | zmniejszanie precyzji danych | Mobile Top 10:2024. |
| data protection regulations | przepisy dotyczące ochrony danych | Mobile Top 10:2024. |
| data stores | magazyny danych | Mobile Top 10:2024. |
| data tampering | manipulacja danymi | Mobile Top 10:2024. |
| data transmission | transmisja danych | Mobile Top 10:2024. |
| database exceptions | wyjątki bazy danych | Mobile Top 10:2024. |
| deadlocks | zakleszczenia |  |
| debug build | kompilacja przeznaczona do debugowania | Mobile Top 10:2024. |
| debugging features | funkcje debugowania | Mobile Top 10:2024. |
| decision pathways | ścieżki decyzyjne |  |
| decompilation | dekompilacja | Mobile Top 10:2024. |
| deep links | linki głębokie |  |
| default credentials | domyślne dane uwierzytelniające | Mobile Top 10:2024. |
| default usernames and passwords | domyślne nazwy użytkowników i hasła | Mobile Top 10:2024. |
| default-deny egress | domyślna blokada wychodzącego ruchu sieciowego |  |
| defense in depth | obrona w głąb |  |
| denial of service (DoS) | odmowa usługi | skrót DoS bez zmian |
| deny by default / explicit grants | domyślnie odmawiać / jawne przyznanie uprawnień |  |
| dependency confusion | — |  |
| dependency lockfile | plik blokady wersji zależności |  |
| deployment admission | weryfikacja przed dopuszczeniem do wdrożenia |  |
| deprecated / legacy | przestarzałe |  |
| deprecated authentication mechanisms | przestarzałe mechanizmy uwierzytelniania |  |
| deprecated encryption protocol | przestarzały protokół szyfrowania | Mobile Top 10:2024. |
| designers | projektanci |  |
| desync | desynchronizacja |  |
| detection and reporting mechanisms | mechanizmy wykrywania i raportowania | Mobile Top 10:2024. |
| developers | programiści |  |
| development cycles | cykle wytwarzania oprogramowania | Mobile Top 10:2024. |
| device backups | kopie zapasowe urządzenia | Mobile Top 10:2024. |
| device fingerprinting | fingerprinting urządzeń |  |
| device identifiers | identyfikatory urządzeń | Mobile Top 10:2024. |
| device security posture | stan bezpieczeństwa urządzenia | odróżnić od "poziomu bezpieczeństwa" (org.) |
| device-specific authentication token | token uwierzytelniający przypisany do urządzenia | Mobile Top 10:2024. |
| DevSecOps (o osobach) | specjaliści DevSecOps |  |
| dictionary attacks | ataki słownikowe |  |
| differential fuzz testing | różnicowe testy fuzzingowe |  |
| digest (immutable) | skrót (digest) |  |
| directory listing | listowanie katalogów |  |
| disk encryption | szyfrowanie dysków |  |
| Distributed Denial of Service | rozproszona odmowa usługi | DDoS |
| distribution process | proces dystrybucji | Mobile Top 10:2024. |
| domain parameters | parametry dziedziny |  |
| downstream / upstream components | komponenty podrzędne / nadrzędne |  |
| downtime | przestój | Mobile Top 10:2024. |
| draft | wstępny projekt |  |
| drift | odchylenie |  |
| drift detection | wykrywanie odchyleń |  |
| dual control | kontrola dwuosobowa |  |
| dynamic output | dynamicznie generowane dane wyjściowe | Mobile Top 10:2024. |
| eavesdropping | podsłuch |  |
| economy of design | ekonomia projektowania |  |
| edition | edycja |  |
| egress allowlist | lista dozwolonych miejsc docelowych połączeń wychodzących |  |
| elevation of privilege | eskalacja uprawnień |  |
| embeddings | osadzenia (embeddings) | ASI 2026 – reprezentacje wektorowe. |
| emergent behavior | zachowanie emergentne |  |
| encoding of secrets | kodowanie sekretów | Mobile Top 10:2024. |
| encrypt-then-MAC | — | nazwa trybu |
| encryption keys | klucze szyfrujące |  |
| endpoint | — | nie "punkt końcowy" |
| Endpoint Detection & Response | wykrywanie zagrożeń i reagowanie na nie na urządzeniach końcowych | EDR |
| endpoint server | serwer docelowy | Mobile Top 10:2024. |
| entitlements | uprawnienia |  |
| entry lead | osoba odpowiedzialna za kategorię |  |
| entry point | punkt wejścia | Mobile Top 10:2024. |
| enumeration | enumeracja |  |
| Environment Isolation | Izolacja środowisk | NHI8 |
| escaping | escapowanie |  |
| espionage | szpiegostwo | Mobile Top 10:2024. |
| EU AI Act | unijny akt w sprawie sztucznej inteligencji (AI Act) |  |
| Example Attack Scenarios / Scenario #1 | Przykładowe scenariusze ataków / Scenariusz nr 1 | zgodnie z LLM Top 10 |
| exception handling | obsługa wyjątków | Mobile Top 10:2024. |
| exception traces | ślady wyjątków |  |
| Excessive Agency | Nadmierna sprawczość | nazwa ryzyka LLM |
| excessive permissions | nadmierne uprawnienia | Mobile Top 10:2024. |
| execution sandbox | izolowane środowisko wykonawcze |  |
| execution timeouts | limity czasu wykonania |  |
| expiration period | okres ważności | W kontekście M6: okres, po którego upływie dane są usuwane. |
| expired certificate | certyfikat, którego ważność wygasła | Mobile Top 10:2024. |
| explainability | wyjaśnialność |  |
| explainability fabrications | fabrykowanie wyjaśnień |  |
| exploit (rzecz.) | exploit |  |
| Exploitability | Możliwość wykorzystania | tabela ryzyka |
| exported activities | eksportowane aktywności (Android) | Mobile Top 10:2024. |
| exported component | eksportowany komponent | Mobile Top 10:2024. |
| exported services | eksportowane usługi | Mobile Top 10:2024. |
| extended thinking | rozszerzone rozumowanie (extended thinking) |  |
| Extraneous Functionality | Zbędna funkcjonalność | Mobile Top 10:2016 – M10. |
| fail closed | przejście w stan bezpiecznej odmowy w przypadku awarii | Mobile Top 10:2024 – przechodzenie do stanu zamkniętego w przypadku awarii; M5: odmowa nawiązania połączenia w przypadku niepowodzenia weryfikacji certyfikatu. |
| fail secure by default | domyślne zachowanie bezpiecznego stanu w przypadku awarii |  |
| fake explainability | pozorna wyjaśnialność |  |
| fallback | mechanizm obsługi zastępczej | Mobile Top 10:2024 – opcja awaryjna (fallback option). |
| fan-out | rozprzestrzenianie się skutków na wiele komponentów |  |
| feedback poisoning | zatruwanie informacji zwrotnych |  |
| Fermat factorization | faktoryzacja Fermata |  |
| field-level/function-level access | dostęp na poziomie pól/funkcji |  |
| File Content Provider | dostawca zawartości plików | Mobile Top 10:2024. |
| file descriptors | deskryptory plików |  |
| file permissions | uprawnienia do plików | Mobile Top 10:2024. |
| File Provider | dostawca plików | Mobile Top 10:2024. |
| file provider path settings | ustawienia ścieżek dostępu dostawcy plików | Mobile Top 10:2024. |
| file system | system plików | Mobile Top 10:2024. |
| finalization | ostateczne opracowanie | Mobile Top 10:2024. |
| financial damage | szkody finansowe | Mobile Top 10:2024. |
| financial losses | straty finansowe | Mobile Top 10:2024. |
| findings | ustalenia |  |
| fine-grained location | precyzyjne dane lokalizacyjne | Mobile Top 10:2024. |
| fine-tuning checkpoint | punkt kontrolny procesu dostrajania modelu |  |
| Finite Field (kryptografia) | ciało skończone |  |
| firewall | zapora sieciowa |  |
| first-party applications | aplikacje własne (first-party) |  |
| flaws | błędy |  |
| flood attacks | ataki zalewowe (flood) |  |
| foothold | punkt zaczepienia | Mobile Top 10:2024. |
| force browsing | Force Browsing (wymuszony dostęp do zasobów) | Mobile Top 10:2024. |
| forensic traceability | możliwość prześledzenia działań na potrzeby informatyki śledczej |  |
| Forgot password | „Nie pamiętam hasła" | nazwa funkcji UI |
| fork-PR campaign | kampania ataków wykorzystująca forki i PR |  |
| format string functions | funkcje wykorzystujące ciągi formatujące | Mobile Top 10:2024. |
| format string vulnerabilities | podatności związane z ciągami formatującymi | Mobile Top 10:2024. |
| forward secrecy | utajnianie z wyprzedzeniem (forward secrecy) | ASI 2026 – zachowanie poufności poprzednich sesji. |
| frameworks | frameworki |  |
| fraud | oszustwo | Mobile Top 10:2024. |
| free text inputs | dane wejściowe w postaci swobodnego tekstu | Mobile Top 10:2024. |
| fresh attestation | aktualne poświadczenie |  |
| Frontispiece | Strona tytułowa |  |
| full obfuscation | pełne zaciemnianie kodu | Mobile Top 10:2024. |
| fully compiled apps | w pełni skompilowane aplikacje | Mobile Top 10:2024. |
| fuzzing | — |  |
| gateway servers | serwery bramek |  |
| gating actions | uzależnianie wykonania działań od wyniku kontroli bezpieczeństwa |  |
| GDPR | RODO | oficjalna polska nazwa |
| generation audit trail | ścieżka audytowa generowania |  |
| global security properties | ogólne właściwości bezpieczeństwa systemu | Mobile Top 10:2024. |
| globally adopted standard | standard powszechnie stosowany na świecie |  |
| goal drift | odchylenie od celu |  |
| goal manipulation | manipulacja celem |  |
| goal-lock drift | stopniowe odchylenie od ustalonego celu |  |
| Google Dorking | — |  |
| governance drift | stopniowe odchylenie od zasad nadzoru |  |
| government investigations | postępowania prowadzone przez organy państwowe | Mobile Top 10:2024. |
| graceful degradation | kontrolowane ograniczanie funkcjonalności | Zatwierdzone zamiast „kontrolowana degradacja”. |
| gradient oracle | wyrocznia gradientowa |  |
| grant (OAuth) | — | nie "przyznanie" |
| granted permissions | przyznane uprawnienia | Mobile Top 10:2024. |
| granular attack pathways | szczegółowe ścieżki ataku |  |
| grounding | ugruntowywanie (grounding) |  |
| guardrails | mechanizmy ochronne (guardrails) | ASI 2026 – mechanizmy zabezpieczające. |
| hardcoded AI models | modele AI zapisane na stałe w kodzie | Mobile Top 10:2024. |
| hardcoded credentials | dane uwierzytelniające zapisane na stałe w kodzie | Mobile Top 10:2024. |
| hardcoded cryptographic secrets | sekrety kryptograficzne zapisane na stałe w kodzie | Mobile Top 10:2024. |
| hardcoded default credentials | domyślne dane uwierzytelniające zapisane na stałe w kodzie | Mobile Top 10:2024. |
| hardened | utwardzone |  |
| hardening | utwardzanie |  |
| hash (czasownik) | haszować |  |
| hash function | funkcja skrótu |  |
| hash-pinned | powiązany z konkretną wartością skrótu kryptograficznego |  |
| hashing | obliczanie wartości skrótu | Mobile Top 10:2024. |
| header field | pole nagłówka |  |
| header injection | wstrzyknięcie nagłówków |  |
| headless browsers | przeglądarki headless |  |
| hermetic sandbox | samowystarczalne, izolowane środowisko sandbox |  |
| Hidden Context Exposure | Ujawnienie ukrytego kontekstu | nazwa ryzyka LLM08:2026 |
| hidden endpoints | ukryte endpointy | Mobile Top 10:2024. |
| hidden service requests | ukryte żądania usług | Mobile Top 10:2024. |
| high-assurance | o wysokim poziomie pewności |  |
| high-signal data | dane o wysokiej wartości sygnałowej |  |
| higher-level bytecode | kod bajtowy wyższego poziomu | Mobile Top 10:2024. |
| How To Prevent | Jak zapobiegać |  |
| HSM (Hardware Security Module) | sprzętowy moduł bezpieczeństwa | skrót bez zmian |
| human detection | wykrywanie człowieka |  |
| human error | błąd ludzki | Mobile Top 10:2024. |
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
| identity theft | kradzież tożsamości | Mobile Top 10:2024. |
| identity verification | weryfikacja tożsamości | Mobile Top 10:2024. |
| identity-centric risks | zagrożenia związane z tożsamością |  |
| immutable infrastructure | infrastruktura niezmienna (immutable) |  |
| Impacts / Technical Impact / Business Impacts | Wpływ / Wpływ techniczny / Wpływ biznesowy | tabela ryzyka |
| impersonate a legitimate user | podszywać się pod uprawnionego użytkownika | Mobile Top 10:2024. |
| improper access controls | nieprawidłowe mechanizmy kontroli dostępu | Mobile Top 10:2024. |
| Improper Credential Usage | Nieprawidłowe użycie danych uwierzytelniających | Mobile Top 10:2024 – M1. |
| Improper Offboarding | Nieprawidłowe wycofywanie tożsamości z użycia | NHI1 |
| Improper Output Handling | Nieprawidłowa obsługa danych wyjściowych |  |
| Improper Platform Usage | Nieprawidłowe wykorzystanie platformy | Mobile Top 10:2016 – M1. |
| inactivity timeout | limit czasu bezczynności |  |
| Inadequate Privacy Controls | Niedostateczne mechanizmy ochrony prywatności | Mobile Top 10:2024 – M6. |
| Inadequate Supply Chain Security | Niedostateczne bezpieczeństwo łańcucha dostaw | Mobile Top 10:2024 – M2. |
| inadequate testing and validation | niedostateczne testowanie i walidacja | Mobile Top 10:2024. |
| incident response plan | plan reagowania na incydenty |  |
| Indirect Prompt Injection | — |  |
| information theft | kradzież informacji | Mobile Top 10:2024. |
| ingestion sources | źródła danych wejściowych |  |
| initialization vectors | wektory inicjujące |  |
| input form factor | forma interfejsu wprowadzania danych | Mobile Top 10:2024. |
| input length restrictions | ograniczenia długości danych wejściowych | Mobile Top 10:2024. |
| input validation | walidacja danych wejściowych | Mobile Top 10:2024. |
| Insecure Authentication | Niedostatecznie zabezpieczone uwierzytelnianie | NHI4 Mobile Top 10:2016 – M4. |
| Insecure Authentication/Authorization | Niedostatecznie zabezpieczone uwierzytelnianie i autoryzacja | Mobile Top 10:2024 – M3. |
| Insecure Authorization | Niedostatecznie zabezpieczona autoryzacja | Mobile Top 10:2016 – M6. |
| Insecure Cloud Deployment Configurations | Niedostatecznie zabezpieczone konfiguracje wdrożeń w chmurze | NHI6 |
| Insecure Communication | Niezabezpieczona komunikacja | Mobile Top 10:2016 – M3; Mobile Top 10:2024 – M5. |
| insecure credential storage | niezabezpieczone przechowywanie danych uwierzytelniających | Mobile Top 10:2024. |
| insecure credential transmission | niezabezpieczona transmisja danych uwierzytelniających | Mobile Top 10:2024. |
| insecure cryptography | niebezpieczne rozwiązania kryptograficzne | Mobile Top 10:2024. |
| Insecure Data Storage | Niezabezpieczone przechowywanie danych | Mobile Top 10:2016 – M2; Mobile Top 10:2024 – M9. |
| insecure default settings | niebezpieczne ustawienia domyślne | Mobile Top 10:2024. |
| Insecure Inter-Agent Communication | Niezabezpieczona komunikacja między agentami | ASI07 |
| insecure random number generation | niebezpieczne generowanie liczb losowych | Mobile Top 10:2024. |
| insider attacks | ataki wewnętrzne | Mobile Top 10:2024. |
| Insider Threat Program | program przeciwdziałania zagrożeniom wewnętrznym |  |
| Insufficient Binary Protection | Niewystarczające zabezpieczenia kodu binarnego | Mobile Top 10:2024 – M7. |
| Insufficient Cryptography | Niewystarczające zabezpieczenia kryptograficzne | Mobile Top 10:2016 – M5; Mobile Top 10:2024 – M10. |
| Insufficient Input/Output Validation | Niewystarczająca walidacja danych wejściowych i wyjściowych | Mobile Top 10:2024 – M4. |
| Integer Factorization (kryptografia) | faktoryzacja liczb całkowitych |  |
| integer overflow | przepełnienie liczb całkowitych | Mobile Top 10:2024 – przepełnienie liczby całkowitej. |
| integrity checks | kontrole integralności | Mobile Top 10:2024. |
| integrity hash | wartość skrótu służąca do weryfikacji integralności |  |
| intellectual property | własność intelektualna | Mobile Top 10:2024. |
| intended function | zamierzona funkcja |  |
| intent capsule | kapsuła intencji |  |
| intent gate | brama intencji |  |
| intentionally vulnerable | celowo podatne |  |
| interface reliance | poleganie na interfejsie użytkownika | Mobile Top 10:2024. |
| intermediary layer | warstwa pośrednicząca |  |
| interpreters | interpretery | Mobile Top 10:2024. |
| introspection | introspekcja |  |
| invariant properties | właściwości niezmienne |  |
| inventory (assets/hosts) | inwentarz (zasobów/hostów) |  |
| inversion (embedding) | inwersja (osadzeń) |  |
| Is the API Vulnerable? | Czy API jest podatne? |  |
| iteration counts | liczba iteracji | Mobile Top 10:2024. |
| jailbreaking | łamanie zabezpieczeń (jailbreaking) | „jailbreak" bez tłumaczenia |
| jailbroken devices | urządzenia po jailbreaku | Mobile Top 10:2024. |
| joint set of controls | wspólny zestaw mechanizmów bezpieczeństwa | Mobile Top 10:2024. |
| Just-in-Time | dostęp na żądanie | JIT |
| key agreement | uzgadnianie klucza |  |
| key confusion | — (z opisem PL w nawiasie) |  |
| key material | materiał klucza |  |
| key revocation | unieważnianie kluczy |  |
| key rotation | rotacja kluczy |  |
| key sealed in TPM | klucz zabezpieczony mechanizmem sealing w module TPM | Mobile Top 10:2024. |
| key stretching | rozciąganie klucza (key stretching) |  |
| key vault | skarbiec kluczy (key vault) |  |
| key wrapping | opakowywanie kluczy (key wrap) | wrap key → klucz opakowujący |
| kill chain | łańcuch ataku (kill chain) |  |
| kill switch | mechanizm awaryjnego wyłączania |  |
| KV cache | pamięć podręczna KV (KV cache) |  |
| lateral movement | ruch boczny (lateral movement) | ASI 2026 – ruch lateralny. |
| LDAP group membership | członkostwo w grupach LDAP | Mobile Top 10:2024. |
| Least Agency | zasada minimalnej sprawczości |  |
| legal and compliance issues | problemy prawne i problemy związane ze zgodnością | Mobile Top 10:2024. |
| legal and regulatory consequences | konsekwencje prawne i regulacyjne | Mobile Top 10:2024. |
| legal liabilities | odpowiedzialność prawna | Mobile Top 10:2024. |
| legal penalties | sankcje prawne | Mobile Top 10:2024. |
| legal settlements | ugody sądowe i pozasądowe | Mobile Top 10:2024. |
| lethal trifecta | „zabójcza triada" (lethal trifecta) |  |
| level of assurance | poziom zapewnienia bezpieczeństwa | Mobile Top 10:2024. |
| LFI / RFI | — | nazwy klas ataków |
| license checks | kontrole licencji | Mobile Top 10:2024. |
| lineage | rodowód (lineage) |  |
| linting | statyczna kontrola jakości kodu |  |
| live-fire exercise | ćwiczenie praktyczne z rzeczywistym wykonaniem działań reagowania (live-fire) |  |
| livelocks | uwięzienia |  |
| load balancer | moduł równoważenia obciążenia |  |
| local browser history | lokalna historia przeglądania | Mobile Top 10:2024. |
| local development certificate authority | lokalny urząd certyfikacji na potrzeby prac programistycznych | Mobile Top 10:2024. |
| local integrity checks | lokalne mechanizmy kontroli integralności | Mobile Top 10:2024. |
| local security checks | lokalne mechanizmy kontroli bezpieczeństwa | Mobile Top 10:2024. |
| location updates | aktualizacje danych lokalizacyjnych | Mobile Top 10:2024. |
| log injection | wstrzyknięcie do logów (log injection) |  |
| Long-Lived Secrets | Sekrety o długim okresie ważności | NHI7 |
| long-term memory drift | stopniowe odchylenie zawartości pamięci długotrwałej |  |
| lookup secrets | sekrety odszukiwane (lookup secrets) |  |
| loop amplification | wzmacnianie skutków działania pętli |  |
| loss of accountability | utrata rozliczalności |  |
| loss of governance | utrata nadzoru |  |
| low entropy | niska entropia | Mobile Top 10:2024. |
| low-privilege session token | token sesji o ograniczonych uprawnieniach | Mobile Top 10:2024. |
| low-privilege user | użytkownik o ograniczonych uprawnieniach | Mobile Top 10:2024. |
| low-resource languages | języki o niskich zasobach |  |
| MAC (Message Authentication Code) | kod MAC |  |
| MAC tag | znacznik MAC |  |
| Machine Learning Bill of Materials | wykaz komponentów uczenia maszynowego | ML-BOM |
| Machine Learning Operations | zarządzanie operacyjne procesami uczenia maszynowego | MLOps |
| magic bytes | „magiczne bajty" |  |
| Major.Minor.Patch | — (z rozwinięciem PL w nawiasie) |  |
| malformed data | nieprawidłowo sformułowane dane | Mobile Top 10:2024. |
| malformed output | nieprawidłowo sformułowane dane wyjściowe | Mobile Top 10:2024. |
| malformed packets | zniekształcone pakiety |  |
| malicious competitor | konkurent działający w złej wierze | Mobile Top 10:2024. |
| malicious insider threats | zagrożenia ze strony osób wewnątrz organizacji działających w złej wierze | Mobile Top 10:2024. |
| malware infection | infekcja złośliwym oprogramowaniem | Mobile Top 10:2024. |
| malware injection | wstrzyknięcie złośliwego oprogramowania | Mobile Top 10:2024. |
| Man-in-the-Middle attack (MITM) | atak Man-in-the-Middle (MITM) | Mobile Top 10:2024. |
| manual code review | ręczny przegląd kodu | Mobile Top 10:2024. |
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
| misconfigured session management | błędnie skonfigurowane zarządzanie sesjami | Mobile Top 10:2024. |
| mitigate | ograniczać / przeciwdziałać |  |
| mitigating controls | mechanizmy kompensujące |  |
| mitigation mapping | mapowanie środków zaradczych |  |
| mitigations | środki zaradcze |  |
| mix-up attacks | ataki mix-up |  |
| mixed SSL sessions | mieszane sesje SSL | Mobile Top 10:2024. |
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
| native code | kod natywny | Mobile Top 10:2024. |
| native compilation | kompilacja do kodu natywnego | Mobile Top 10:2024. |
| negative publicity | negatywny rozgłos medialny | Mobile Top 10:2024. |
| nested virtual machines | zagnieżdżone maszyny wirtualne | Mobile Top 10:2024. |
| network bandwidth | przepustowość sieci |  |
| network layer | warstwa sieciowa | Mobile Top 10:2024. |
| network traffic | ruch sieciowy | Mobile Top 10:2024. |
| NHI Reuse | Ponowne wykorzystywanie tożsamości nieosobowych | NHI9 |
| Non-Functional Attributes | atrybuty pozafunkcjonalne | NFA |
| non-human credentials | dane uwierzytelniające tożsamości nieosobowych |  |
| Non-Human Identity | tożsamość nieosobowa | NHI |
| non-privileged user | nieuprzywilejowany użytkownik |  |
| nonce | wartość jednorazowa |  |
| Notice | Informacja |  |
| obfuscation | zaciemnianie kodu (obfuskacja) | Mobile Top 10:2024. |
| off the shelf tool | gotowe narzędzie z półki |  |
| offline attack | atak w trybie offline | Mobile Top 10:2024. |
| offline authentication | uwierzytelnianie w trybie offline | Mobile Top 10:2024. |
| offline authorization | autoryzacja w trybie offline | Mobile Top 10:2024. |
| offline usability | możliwość korzystania w trybie offline | Mobile Top 10:2024. |
| one time token | token jednorazowy |  |
| one-click authentication | uwierzytelnianie jednym kliknięciem |  |
| one-time audience binding | jednorazowe powiązanie z określonym odbiorcą | Dotyczy danych uwierzytelniających. |
| opaque reasoning | nieprzejrzysty tok rozumowania |  |
| Open-Source Intelligence | wywiad ze źródeł jawnych | OSINT |
| open-weights | o otwartych wagach |  |
| operational inefficiencies | nieefektywność operacyjna | Mobile Top 10:2024. |
| operational sabotage | sabotaż operacyjny |  |
| operational security | bezpieczeństwo operacyjne | OS w AIVSS |
| operations teams | zespoły operacyjne |  |
| opt-in | wymagające świadomego włączenia przez użytkownika | Mobile Top 10:2024. |
| optimization abuse | nadużywanie mechanizmów optymalizacji |  |
| optional PII usage | opcjonalne wykorzystywanie danych osobowych umożliwiających identyfikację | Mobile Top 10:2024. |
| orchestration files | pliki orkiestracji |  |
| orchestration logic | logika orkiestracji |  |
| origin (ogólnie) | źródło | nazwy polityk (Same Origin Policy) bez zmian |
| origin integrity | integralność pochodzenia danych | Mobile Top 10:2024. |
| oscillating retries | naprzemienne ponawianie prób |  |
| out-of-band | pozapasmowy (out-of-band) |  |
| out-of-band channel | niezależny kanał komunikacji (out-of-band) | kanał komunikacji niezależny od głównego; odróżniać od „out-of-band” |
| outbound traffic | ruch wychodzący |  |
| outlier vector | wektor odstający |  |
| output calibration | kalibracja predykcji modelu |  |
| output encoding | kodowanie danych wyjściowych | Mobile Top 10:2024. |
| output sanitization | sanityzacja danych wyjściowych | Mobile Top 10:2024. |
| output validation | walidacja danych wyjściowych | Mobile Top 10:2024. |
| over-privileged functionality | funkcjonalność wykonywana z nadmiernymi uprawnieniami | Mobile Top 10:2024. |
| over-reliance | nadmierne poleganie |  |
| overly permissive permissions | nadmiernie liberalne uprawnienia | Mobile Top 10:2024. |
| Overprivileged NHI | Tożsamości nieosobowe z nadmiernymi uprawnieniami | NHI5 |
| overreliance | nadmierne poleganie (na modelu) |  |
| package ID | identyfikator pakietu | Mobile Top 10:2024. |
| Padding Oracle | — | nazwa ataku |
| padding schemes | schematy dopełnienia |  |
| paid features | płatne funkcje | Mobile Top 10:2024. |
| parameterized queries | zapytania parametryzowane | Mobile Top 10:2024. |
| parasitic behavior | zachowanie pasożytnicze |  |
| passive artifact | artefakt traktowany wyłącznie jako dane, bez wykonywania jego zawartości |  |
| passkeys | — | nazwa technologii FIDO |
| passphrase | fraza hasłowa |  |
| password brute force | łamanie haseł metodą siłową |  |
| password strength meter | miernik siły hasła |  |
| patch dependencies | stosowanie poprawek bezpieczeństwa zależności | Mobile Top 10:2024. |
| path traversal | — |  |
| payload | ładunek (payload) |  |
| payment data | dane płatnicze | Mobile Top 10:2024. |
| payment identifiers | identyfikatory płatności | Mobile Top 10:2024. |
| paywalls | bariery płatnego dostępu (paywalls) | Mobile Top 10:2024. |
| peer-agent messages | komunikaty od równorzędnych agentów |  |
| peers (WebRTC) | uczestnicy |  |
| penetration testing | testy penetracyjne |  |
| perimeter-based security | zabezpieczenia oparte na ochronie perymetrycznej |  |
| permissive (policy) | liberalna (polityka) |  |
| persistence | utrzymanie dostępu |  |
| persistent attack surface | trwale utrzymująca się powierzchnia ataku |  |
| persistent authentication | utrzymywanie stanu uwierzytelnienia | Mobile Top 10:2024. |
| persistent unauthorized behavior | utrwalone nieautoryzowane zachowanie |  |
| person-years | osobolata | Mobile Top 10:2024. |
| Personally Identifiable Information (PII) / PHI | dane osobowe umożliwiające identyfikację (PII) / chronione informacje o zdrowiu (PHI) | PHI z LLM 2026 |
| persuasive explainability | perswazyjna wyjaśnialność |  |
| PII assets | zasoby obejmujące dane osobowe umożliwiające identyfikację | Mobile Top 10:2024. |
| placeholder expansion | rozwijanie symboli zastępczych |  |
| plain text | tekst jawny |  |
| plaintext channels | nieszyfrowane kanały komunikacji | Mobile Top 10:2024. |
| plan-divergence detection | wykrywanie odstępstw od planu |  |
| policy decision point | punkt decyzyjny polityk | ASI 2026 – punkt podejmowania decyzji dotyczących polityk (PDP). |
| policy enforcement | egzekwowanie polityk |  |
| policy enforcement point | punkt egzekwowania polityk | PEP |
| policy engine | silnik polityk |  |
| policy gating | warunkowe zatwierdzanie zmian polityk |  |
| policy-as-code enforcement | egzekwowanie polityk zapisanych jako kod |  |
| port scanning | skanowanie portów |  |
| potential biases in data | potencjalna stronniczość danych | Mobile Top 10:2024. |
| pre-trained AI models | wstępnie wytrenowane modele AI | Mobile Top 10:2024. |
| prepared statements | instrukcje przygotowane (prepared statements) | Mobile Top 10:2024. |
| presentation vulnerabilities | podatności związane ze sposobem prezentacji danych | Mobile Top 10:2024. |
| Principle of Least Privilege (POLP) | zasada najmniejszych uprawnień (POLP) |  |
| prioritization | ustalanie priorytetów |  |
| privacy controls | mechanizmy ochrony prywatności | Mobile Top 10:2024. |
| privacy information leakage | wyciek danych związanych z prywatnością | Mobile Top 10:2024. |
| privacy infringement | naruszenie prywatności | Mobile Top 10:2024. |
| privacy violation | naruszenie prywatności | Mobile Top 10:2024. |
| privacy-enhancing technologies | technologie wzmacniające prywatność |  |
| privilege compromise | naruszenie bezpieczeństwa uprawnień |  |
| privilege confusion | nieprawidłowe rozpoznawanie uprawnień |  |
| privilege escalation | eskalacja uprawnień | wariant „elevation of privilege" |
| privilege misuse | niewłaściwe wykorzystanie uprawnień |  |
| privileged follow-up workflow | następczy uprzywilejowany przepływ pracy |  |
| privileged functionality | funkcjonalność wymagająca podwyższonych uprawnień | Mobile Top 10:2024. |
| procurement | zakup |  |
| production / staging / test / development | produkcyjne / przedprodukcyjne (staging) / testowe / deweloperskie |  |
| production version | wersja produkcyjna | Mobile Top 10:2024. |
| productive app | aplikacja działająca w środowisku produkcyjnym | Mobile Top 10:2024. |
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
| protected feature | funkcja objęta zabezpieczeniami | Mobile Top 10:2024. |
| protocol downgrade | obniżenie poziomu bezpieczeństwa protokołu |  |
| protocol pinning | wymuszanie określonej wersji protokołu |  |
| prototype pollution | — | nazwa podatności |
| provenance | pochodzenie |  |
| provenance attestation | atestacja pochodzenia |  |
| provenance score | ocena wiarygodności pochodzenia danych |  |
| pseudonymization | pseudonimizacja | Mobile Top 10:2024. |
| public client | klient publiczny |  |
| Public Key Infrastructure | infrastruktura klucza publicznego | PKI |
| public review | konsultacje publiczne |  |
| purged (dane) | usuwane |  |
| push bombing | — |  |
| quality assurance | zapewnianie jakości | Mobile Top 10:2024. |
| quantitative scoring categories | kategorie ilościowej oceny punktowej |  |
| quantization | kwantyzacja |  |
| quarantine | kwarantanna |  |
| query batching | grupowanie zapytań (query batching) |  |
| query string | ciąg zapytania |  |
| queue storm | lawinowy wzrost liczby elementów w kolejce |  |
| quota | przydział |  |
| race conditions | wyścigi (race conditions) |  |
| rainbow hash tables | tablice tęczowe | Mobile Top 10:2024. |
| rate limiting | ograniczanie częstotliwości żądań |  |
| rate-limited API access | dostęp do API z ograniczoną częstotliwością żądań | Mobile Top 10:2024. |
| re-authentication | ponowne uwierzytelnienie |  |
| re-ingestion | ponowne wprowadzanie danych |  |
| re-ranking | ponowne szeregowanie (re-ranking) |  |
| recompilation | ponowna kompilacja | Mobile Top 10:2024. |
| record of consent | rejestr udzielonych zgód | Mobile Top 10:2024. |
| recovery and reintegration | odtwarzanie i ponowna integracja |  |
| red flag | sygnał ostrzegawczy |  |
| red teaming | testy red team / red teaming |  |
| redirect URI | URI przekierowania |  |
| redistribution | ponowna dystrybucja | Mobile Top 10:2024. |
| reference tokens | tokeny referencyjne |  |
| References / External | Źródła / Zewnętrzne | zgodnie z ASVS |
| reflected prompts | odzwierciedlone prompty |  |
| regulatory fines | kary finansowe nakładane przez organy regulacyjne | Mobile Top 10:2024. |
| regulatory penalties | sankcje regulacyjne | Mobile Top 10:2024. |
| relative path | ścieżka względna |  |
| release builds | kompilacje przeznaczone do wydania | Mobile Top 10:2024. |
| release candidate | wersja kandydująca (release candidate) |  |
| release gate | bramka wydania |  |
| Release Notes | Informacje o wersji |  |
| Relying Party (RP) | strona ufająca (Relying Party, RP) |  |
| remediation costs | koszty działań naprawczych | Mobile Top 10:2024. |
| remember me | „Zapamiętaj mnie” | Mobile Top 10:2024. |
| Remote Code Execution | zdalne wykonanie kodu | RCE |
| repackaging | ponowne pakowanie aplikacji | Mobile Top 10:2024. |
| replay attacks | ataki powtórzeniowe |  |
| representation smuggling | przemycanie szkodliwych treści za pomocą alternatywnych reprezentacji danych |  |
| repudiation & untraceability | wyparcie się działania i brak możliwości jego prześledzenia |  |
| reputation damage | szkody wizerunkowe | Mobile Top 10:2024. |
| request arguments | argumenty żądania | Mobile Top 10:2024. |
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
| retention period | okres przechowywania danych | Mobile Top 10:2024. |
| retirement (plan/strategy) | wycofanie z użytku |  |
| retrieval jamming | zagłuszanie wyszukiwania (retrieval jamming) |  |
| retrieval manipulation | manipulowanie procesem pobierania danych |  |
| Retrieval-Augmented Generation | generowanie wspomagane wyszukiwaniem | RAG |
| reverse engineering | inżynieria wsteczna | Mobile Top 10:2016 – M9. |
| reverse-engineering hashed data | odtwarzanie danych na podstawie wartości skrótu | Mobile Top 10:2024. |
| reversibility classification | klasyfikacja odwracalności działań |  |
| revocable access tokens | tokeny dostępu z możliwością odwołania | Mobile Top 10:2024. |
| revoke (token) | odwołać | odróżnić od "unieważnić" (invalidate) |
| revoked certificate | odwołany certyfikat | Mobile Top 10:2024. |
| reward hacking | wykorzystywanie luk w mechanizmie nagradzania | ASI 2026 – manipulowanie mechanizmem nagradzania. |
| risk | ryzyko |  |
| risk assessment | ocena ryzyka |  |
| risk budget | budżet ryzyka |  |
| risky components | „komponenty ryzykowne" | zdefiniowany termin, w cudzysłowie |
| robustness against reverse engineering | odporność na inżynierię wsteczną | Mobile Top 10:2024. |
| Rogue Agents | Agenci działający niezgodnie z przeznaczeniem | ASI10 |
| rogue carrier | złośliwy operator sieci komórkowej | Mobile Top 10:2024. |
| rogue developer | programista działający w złej wierze | Mobile Top 10:2024. |
| rogue network devices | złośliwe urządzenia sieciowe | Mobile Top 10:2024. |
| rollback | przywracanie poprzedniej wersji | Wariant ogólny zatwierdzono zamiast „wycofanie zmian”. ASI 2026 – wycofanie zmian. |
| root cause | przyczyna źródłowa |  |
| root LLM vulnerabilities | źródłowe podatności dużych modeli językowych |  |
| root path | ścieżka główna | Mobile Top 10:2024. |
| rooted devices | urządzenia z uprawnieniami root | Mobile Top 10:2024. |
| Rule of Two | reguła dwóch (Rule of Two) |  |
| rule-based systems | systemy oparte na regułach |  |
| runtime manipulation | manipulacja w czasie wykonywania | Mobile Top 10:2024. |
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
| script kiddies | — | Mobile Top 10:2024. |
| secondary defense | dodatkowa warstwa ochrony | Mobile Top 10:2024. |
| Secret Leakage | Wyciek sekretów | NHI2 |
| secret questions | „pytania bezpieczeństwa" |  |
| secret string | tajny ciąg znaków | Mobile Top 10:2024. |
| secure baseline | bezpieczna linia bazowa |  |
| secure coding practices | praktyki bezpiecznego tworzenia kodu | Mobile Top 10:2024. |
| secure default configurations | bezpieczne konfiguracje domyślne | Mobile Top 10:2024. |
| secure network configuration | bezpieczna konfiguracja sieci | Mobile Top 10:2024. |
| Secure SDLC | bezpieczny cykl życia wytwarzania oprogramowania |  |
| security assessments | oceny bezpieczeństwa | Mobile Top 10:2024. |
| security awareness | świadomość zagrożeń związanych z bezpieczeństwem |  |
| security configuration | konfiguracja zabezpieczeń | Mobile Top 10:2024. |
| security controls | mechanizmy bezpieczeństwa |  |
| security gate | mechanizm kontroli bezpieczeństwa |  |
| security headers | nagłówki bezpieczeństwa |  |
| security misconfiguration | błędna konfiguracja zabezpieczeń | Mobile Top 10:2024 – M8. |
| security patches / unpatched | poprawki bezpieczeństwa / niezałatane |  |
| security posture | poziom bezpieczeństwa | (alternatywa: "postawa bezpieczeństwa") Mobile Top 10:2024 – stan bezpieczeństwa. |
| security settings | ustawienia zabezpieczeń | Mobile Top 10:2024. |
| Security Weakness | Słaby punkt bezpieczeństwa | tabela ryzyka |
| seed / seeding | ziarno / zasilanie generatora (seeding) | Mobile Top 10:2024 – seed – wartość inicjująca (seed). |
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
| server-side reinforcement | wzmocnienie zabezpieczeń po stronie serwera | Mobile Top 10:2024. |
| serverless | kod bezserwerowy |  |
| Service (Android) | usługa | Mobile Top 10:2024. |
| service accounts | konta usługowe |  |
| service disruption | zakłócenie działania usługi | Mobile Top 10:2024 – zakłócenie świadczenia usług. |
| service mesh | — |  |
| service rate | wydajność obsługi |  |
| session hijacking | przejęcie sesji | Mobile Top 10:2024. |
| severity of impact | dotkliwość skutków | Mobile Top 10:2024. |
| severity ranking | klasyfikacja według poziomu ważności |  |
| shadow mode | tryb analizy bez uprawnień do wprowadzania zmian (shadow mode) |  |
| Shared Preferences | preferencje współdzielone (Shared Preferences) | Mobile Top 10:2024. |
| shared secrets | sekrety współdzielone | Mobile Top 10:2024. |
| side channel | kanał boczny |  |
| signaling / signaling server | sygnalizacja / serwer sygnalizacyjny |  |
| signed envelope | podpisana cyfrowo koperta |  |
| Single Page Applications (SPA) | aplikacje jednostronicowe (SPA) |  |
| single sign-on (SSO) | jednokrotne logowanie |  |
| single-factor authentication | uwierzytelnianie jednoskładnikowe |  |
| sink (output) | miejsce docelowe |  |
| skilled adversaries | wykwalifikowani atakujący | Mobile Top 10:2024. |
| sleeper agent | „uśpiony agent" (sleeper agent) |  |
| sliding expiration | przesuwne wygasanie |  |
| slopsquatting | — |  |
| smart cards | karty inteligentne |  |
| social engineering | socjotechnika | Mobile Top 10:2024 – inżynieria społeczna. |
| soft token / hardware token | token programowy / token sprzętowy |  |
| Software Development Kit | zestaw narzędzi programistycznych | SDK |
| Software Development LifeCycle (SDLC) | cykl życia wytwarzania oprogramowania (SDLC) |  |
| something you know | „coś, co wiesz" | triada uwierzytelniania |
| source attribution | identyfikacja źródła pochodzenia |  |
| spending limit / billing alerts | limit wydatków / alerty rozliczeniowe |  |
| sponge examples | przykłady gąbkowe (sponge examples) |  |
| spoof-able values | wartości możliwe do podrobienia | Mobile Top 10:2024. |
| spoofing / tampering (STRIDE) | — (z opisem PL w nawiasie) |  |
| spyware | oprogramowanie szpiegujące | Mobile Top 10:2024. |
| SQL/LDAP/XPath/LaTeX injection itp. | wstrzyknięcie SQL/LDAP/XPath/LaTeX | rodzina "wstrzyknięć" |
| SSL chain validation | weryfikacja łańcucha certyfikatów SSL | Mobile Top 10:2024. |
| SSRF | — |  |
| stack traces | ślady stosu |  |
| state-sponsored actors | podmioty wspierane przez państwa | Mobile Top 10:2024. |
| stateful / stateless | stanowy / bezstanowy |  |
| static and dynamic security checking tools | narzędzia statycznej i dynamicznej analizy bezpieczeństwa | Mobile Top 10:2024. |
| static code analyser | narzędzie do statycznej analizy kodu | Mobile Top 10:2024. |
| static component inventory | statyczna ewidencja komponentów |  |
| static credentials | statyczne dane uwierzytelniające |  |
| static success statement | instrukcja bezwarunkowo zwracająca wynik pozytywny | Mobile Top 10:2024. |
| step-up authentication | uwierzytelnianie stopniowe |  |
| storage exhaustion | wyczerpanie przestrzeni dyskowej |  |
| storage media | nośniki danych | Mobile Top 10:2024. |
| strengthening assurance | zwiększanie poziomu pewności co do bezpieczeństwa |  |
| strong user authentication | silne uwierzytelnianie użytkowników | Mobile Top 10:2024. |
| stylometric heuristics | heurystyki stylometryczne |  |
| sub-users | podużytkownicy |  |
| subscription fee | opłata abonamentowa | Mobile Top 10:2024. |
| subsequent installations | kolejne instalacje | Mobile Top 10:2024. |
| supply chain disruption | zakłócenie funkcjonowania łańcucha dostaw | Mobile Top 10:2024. |
| supply-chain transparency | przejrzystość łańcucha dostaw |  |
| symlinks | dowiązania symboliczne |  |
| synthesis | synteza | Mobile Top 10:2024. |
| synthesis document | dokument syntezy | Mobile Top 10:2024. |
| system compromise | kompromitacja systemu | Mobile Top 10:2024. |
| system prompt | polecenie systemowe | Zatwierdzone zamiast „monit systemowy”. |
| tabletop exercise | ćwiczenie symulacyjne przy stole (tabletop) |  |
| taint tracking | śledzenie przepływu niezaufanych danych |  |
| tamper-evident logs | dzienniki umożliwiające wykrycie nieuprawnionych modyfikacji |  |
| tamper-evident storage | przechowywanie z możliwością wykrycia nieautoryzowanych modyfikacji |  |
| tamper-proof area | obszar odporny na nieuprawnione modyfikacje | Mobile Top 10:2024. |
| tampering (ogólnie) | manipulacja |  |
| targeted revenue | docelowe przychody | Mobile Top 10:2024. |
| technical soundness | poprawność techniczna | Mobile Top 10:2024. |
| tenancy | przynależność do dzierżawcy |  |
| tenant | najemca |  |
| the Fallacy of Testability | Złudzenie testowalności |  |
| third-party | strona trzecia / strony trzecie | Mobile Top 10:2024 – podmiot trzeci. |
| third-party analytics companies | zewnętrzni dostawcy usług analitycznych | Mobile Top 10:2024. |
| third-party app stores | sklepy z aplikacjami prowadzone przez podmioty trzecie | Mobile Top 10:2024. |
| third-party integrated identities | tożsamości podmiotów trzecich zintegrowane z systemem |  |
| thread starvation | zagłodzenie wątków |  |
| thread-safe | bezpieczny wątkowo |  |
| Threat Agents / Attack Vectors | Źródła zagrożeń / Wektory ataku | tabela ryzyka |
| threat awareness | świadomość zagrożeń |  |
| threat modeling | modelowanie zagrożeń |  |
| throttle / throttling | dławić (throttling) | Tryb rozkazujący „dław”. ASI 2026 – ograniczanie tempa wykonywania operacji. Dla rzeczownika „throttling”. Mobile Top 10:2024 – throttling – ograniczanie tempa wykonywania operacji. |
| throwaway identities | tożsamości jednorazowe |  |
| thumbnails | miniatury |  |
| tick marks | symbole zaznaczenia |  |
| time constraints | ograniczenia czasowe | Mobile Top 10:2024. |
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
| traceability | możliwość prześledzenia pochodzenia i historii zmian | Mobile Top 10:2024 – możliwość prześledzenia działań. |
| trackers (użytkowników) | trackery użytkowników |  |
| training data governance | zarządzanie danymi treningowymi |  |
| transitive dependencies | zależności przechodnie |  |
| transmission medium | medium transmisyjne | Mobile Top 10:2024. |
| transport channels | kanały transportowe | Mobile Top 10:2024. |
| transport security protocols | protokoły zabezpieczające transmisję | Mobile Top 10:2024. |
| Trojan | koń trojański | Mobile Top 10:2024. |
| trust mark | znak zaufania |  |
| trust object | obiekt zaufania | Mobile Top 10:2024. |
| trust poisoning | zatruwanie mechanizmów zaufania |  |
| trust score | ocena wiarygodności |  |
| trust zones | strefy zaufania |  |
| trusted certificate authority (CA) | zaufany urząd certyfikacji (CA) | Mobile Top 10:2024. |
| trusted client certificates | zaufane certyfikaty klienta | Mobile Top 10:2024. |
| trusted root | zaufany korzeń łańcucha zaufania |  |
| trusted service layer | zaufana warstwa usługowa |  |
| two-factor authentication bypass | obejście uwierzytelniania dwuskładnikowego | Mobile Top 10:2024. |
| type juggling / type confusion | — | nazwy podatności |
| typed contracts | typowane kontrakty |  |
| UI redress attacks | ataki podmiany interfejsu użytkownika |  |
| unauthorized copy | nieautoryzowana kopia | Mobile Top 10:2024. |
| unbiased sources | bezstronne źródła | Mobile Top 10:2024. |
| underlying components | komponenty bazowe | Mobile Top 10:2024. |
| Unexpected Code Execution | Nieoczekiwane wykonanie kodu | ASI05. W tytule zachowano skrót RCE z oryginału. |
| unexpected RCE & code attacks | nieoczekiwane zdalne wykonanie kodu i ataki wykorzystujące kod |  |
| unified view of AI security | spójny obraz bezpieczeństwa sztucznej inteligencji |  |
| uninstallation | odinstalowanie | Mobile Top 10:2024. |
| unintended data leakage | niezamierzony wyciek danych | Mobile Top 10:2024. |
| unintended operations | niezamierzone operacje | Mobile Top 10:2024. |
| unintentional data exposure | niezamierzone ujawnienie danych | Mobile Top 10:2024. |
| unlearning | oduczanie (unlearning) |  |
| unmanaged code | kod niezarządzany |  |
| unnecessary permissions | zbędne uprawnienia | Mobile Top 10:2024. |
| unprotected storage | niezabezpieczone przechowywanie danych | Mobile Top 10:2024. |
| unsuspecting users | niczego niepodejrzewający użytkownicy | Mobile Top 10:2024. |
| untrusted data/input | niezaufane dane (wejściowe) |  |
| untrusted execution environment | niezaufane środowisko wykonawcze | Mobile Top 10:2024. |
| untyped natural-language inputs | nietypowane dane wejściowe w języku naturalnym |  |
| uptime requirements | wymagania dotyczące ciągłości działania | Mobile Top 10:2024. |
| URL parser | parser URL |  |
| URL query parameters | parametry zapytania URL | Mobile Top 10:2024. |
| URL schemes | schematy URL |  |
| usability requirements | wymagania dotyczące użyteczności | Mobile Top 10:2024. |
| usage data | dane dotyczące użytkowania | Mobile Top 10:2024. |
| use-after-free | — |  |
| user adoption | stopień upowszechnienia aplikacji wśród użytkowników | Mobile Top 10:2024. |
| user agent | agent użytkownika |  |
| user experience | doświadczenie użytkownika | Mobile Top 10:2024. |
| user impersonation | podszywanie się pod użytkownika | Mobile Top 10:2024. |
| user prompt | polecenie użytkownika |  |
| user stories | historyjki użytkownika |  |
| user trackers | trackery użytkowników |  |
| user-generated content | treści generowane przez użytkowników | Mobile Top 10:2024. |
| validation gates | punkty kontrolne walidacji |  |
| Vector and Embedding Weaknesses | Słabości wektorów i reprezentacji wektorowych |  |
| vector store / vector database | baza wektorowa |  |
| vendor neutral | neutralny wobec dostawców |  |
| vendors | dostawcy |  |
| Verify that... | Zweryfikuj, że... | kluczowy wzorzec — każde wymaganie |
| vet third-party components | weryfikować komponenty podmiotów trzecich | Mobile Top 10:2024. |
| vibe coding | — |  |
| victims' lawsuits | pozwy sądowe wnoszone przez poszkodowanych | Mobile Top 10:2024. |
| violation of availability | naruszenie dostępności | Mobile Top 10:2024. |
| violation of confidentiality | naruszenie poufności | Mobile Top 10:2024. |
| violation of integrity | naruszenie integralności | Mobile Top 10:2024. |
| violation of legal regulations | naruszenie przepisów prawa | Mobile Top 10:2024. |
| vulnerable application context | kontekst podatnej aplikacji | Mobile Top 10:2024. |
| Vulnerable Third-Party NHI | Podatne tożsamości nieosobowe podmiotów trzecich | NHI3 |
| watchdog agents | agenci monitorujący |  |
| weak ciphers | słabe szyfry | Mobile Top 10:2024. |
| weak handshake negotiation | negocjowanie słabych parametrów podczas uzgadniania połączenia | Mobile Top 10:2024. |
| weak password policy | słaba polityka haseł | Mobile Top 10:2024. |
| weak user authentication | słabe uwierzytelnianie użytkowników | Mobile Top 10:2024. |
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
| world-readable permissions | uprawnienia do odczytu dla wszystkich użytkowników | Mobile Top 10:2024. |
| world-writable permissions | uprawnienia do zapisu dla wszystkich użytkowników | Mobile Top 10:2024. |
| wrap key | klucz opakowujący |  |
| wrong host | niezgodna nazwa hosta | Mobile Top 10:2024. |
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
