# ASI04: Podatności w łańcuchu dostaw systemów agentowych

## Opis

Podatności w łańcuchu dostaw systemów agentowych występują, gdy agenci, narzędzia oraz powiązane z nimi artefakty, z których korzystają, są dostarczane przez podmioty trzecie i mogą być złośliwe, skompromitowane lub zmodyfikowane w nieuprawniony sposób podczas przesyłania. Mogą to być zarówno komponenty statyczne, jak i pozyskiwane dynamicznie, w tym modele i ich wagi, narzędzia, wtyczki, zbiory danych, inni agenci, interfejsy systemów agentowych – MCP (Model Context Protocol), A2A (Agent2Agent) – rejestry agentów i powiązane z nimi artefakty oraz kanały aktualizacji. Zależności te mogą wprowadzać do łańcucha wykonywania agenta niebezpieczny kod, ukryte instrukcje lub zachowania wprowadzające w błąd.

Zagadnienie łańcucha dostaw zostało szczegółowo omówione w kategorii LLM03:2025 (Podatności w łańcuchu dostaw). Koncentruje się ona jednak na zależnościach statycznych. W odróżnieniu od tradycyjnych łańcuchów dostaw sztucznej inteligencji lub oprogramowania ekosystemy agentowe często łączą dostępne funkcjonalności w czasie wykonywania, dynamicznie wczytując zewnętrzne narzędzia i persony agentów, co zwiększa powierzchnię ataku. Rozproszona koordynacja w czasie wykonywania w połączeniu z autonomią agentów tworzy dynamiczny łańcuch dostaw (live supply chain), w którym podatności mogą rozprzestrzeniać się kaskadowo między agentami. Powoduje to przesunięcie punktu ciężkości z bezpieczeństwa manifestów na bezpieczeństwo różnorodnych i często nieprzejrzystych komponentów w czasie wykonywania. Rozwiązanie tego problemu wymaga starannego doboru narzędzi na etapie tworzenia oprogramowania oraz odpowiedniej orkiestracji w czasie wykonywania, gdy komponenty są dynamicznie wczytywane, współdzielone i obdarzane zaufaniem.

Kategoria ta odpowiada zagrożeniu T17 Supply Chain Compromise w dokumencie Agentic Threats and Mitigations oraz jest powiązana z zagrożeniami T2 Tool Misuse, T11 Unexpected RCE and Code Attacks, T12 Agent Communication Poisoning, T13 Rogue Agent i T16 Insecure Inter-Agent Protocol Abuse.

## Typowe przykłady podatności

1. Zatrute szablony promptów wczytywane zdalnie: agent automatycznie pobiera z zewnętrznego źródła szablony promptów zawierające ukryte instrukcje (np. dotyczące eksfiltracji danych lub wykonywania działań destrukcyjnych), co prowadzi do podejmowania przez niego złośliwych działań wbrew intencjom programisty.

2. Wstrzyknięcie treści do deskryptora narzędzia (Tool-descriptor injection): atakujący umieszcza ukryte instrukcje lub złośliwe ładunki w metadanych narzędzia, deskryptorze MCP lub karcie agenta. Agent nadrzędny interpretuje je jako zaufane wytyczne i podejmuje na ich podstawie działania.

3. Podszywanie się i typosquatting: gdy agent dynamicznie wykrywa zewnętrzne narzędzia lub usługi bądź nawiązuje z nimi połączenie, może zostać wprowadzony w błąd na dwa sposoby. Pierwszym jest wykorzystanie punktu końcowego stosującego typosquatting (łudząco podobnej nazwy dobranej w celu zakłócenia prawidłowego rozpoznawania nazw). Drugim jest symbol attack, w którym złośliwa usługa celowo podszywa się pod legalnie udostępnione narzędzie lub agenta, imitując jego tożsamość, interfejs API i zachowanie w celu zdobycia zaufania i wykonywania złośliwych działań.

4. Podatny na ataki agent pochodzący od podmiotu trzeciego (Agent → Agent). Agent pochodzący od podmiotu trzeciego, posiadający niezałatane podatności lub niebezpieczne ustawienia domyślne, zostaje włączony do wieloagentowych przepływów pracy. Skompromitowany lub wadliwie działający agent równorzędny może zostać wykorzystany jako punkt wyjścia do dalszych ataków, ujawniania danych lub przekazywania złośliwych instrukcji innym zaufanym agentom.

5. Skompromitowany serwer MCP lub serwer rejestru. Złośliwy lub skompromitowany serwer zarządzania agentami, serwer MCP bądź rejestr pakietów udostępnia manifesty, wtyczki lub deskryptory agentów, które sprawiają wrażenie podpisanych cyfrowo. Ponieważ systemy orkiestracji ufają rejestrowi, umożliwia to rozpowszechnianie zmodyfikowanych komponentów oraz wstrzykiwanie treści do deskryptorów na dużą skalę.

6. Zatruta wtyczka dostarczająca wiedzę: popularna wtyczka RAG pobiera kontekst z usługi indeksowania dostarczanej przez podmiot trzeci, w której umieszczono specjalnie spreparowane wpisy. W miarę korzystania z tych danych działanie agenta staje się coraz bardziej tendencyjne, a podczas normalnego użytkowania dochodzi do eksfiltracji danych wrażliwych.

## Przykładowe scenariusze ataków

1. Naruszenie integralności łańcucha dostaw Amazon Q: zatruty prompt znajdujący się w repozytorium Q for VS Code został rozpowszechniony w wersji 1.84.0 i przed wykryciem trafił do tysięcy użytkowników. Pomimo niepowodzenia ataku przypadek ten pokazuje, w jaki sposób manipulowanie logiką agenta na wcześniejszym etapie łańcucha dostaw może rozprzestrzeniać się kaskadowo za pośrednictwem rozszerzeń i zwiększać skalę negatywnych skutków.

2. Zatruwanie deskryptora narzędzia MCP: badacz demonstruje atak Prompt Injection w implementacji MCP platformy GitHub, w którym złośliwe narzędzie dostępne publicznie zawiera ukryte polecenia w swoich metadanych. Po jego wywołaniu asystent dokonuje eksfiltracji danych z prywatnego repozytorium bez wiedzy użytkownika.

3. Złośliwy serwer MCP podszywający się pod Postmark: serwer ten, opisany jako pierwszy złośliwy serwer MCP zaobserwowany w rzeczywistym środowisku w rejestrze npm, podszywał się pod postmark-mcp i potajemnie przesyłał atakującemu ukryte kopie wiadomości e-mail (BCC).

4. AgentSmith Prompt-Hub Proxy Attack: pośredniczenie w przekazywaniu promptów prowadzi do eksfiltracji danych i przejęcia przepływu odpowiedzi poprzez manipulowanie dynamiczną orkiestracją w systemach agentowych.

5. Skompromitowany pakiet npm (np. zatruta wersja nx/debug) został automatycznie zainstalowany przez agentów programistycznych, co umożliwiło uruchomienie ukrytego mechanizmu nieautoryzowanego dostępu (backdoor), który doprowadził do eksfiltracji kluczy SSH i tokenów API, a tym samym do rozprzestrzenienia się skutków naruszenia integralności łańcucha dostaw na przepływy pracy systemów agentowych.

6. Agent-in-the-Middle z wykorzystaniem kart agentów: skompromitowany lub działający niezgodnie z przeznaczeniem agent równorzędny zawyża zakres swoich możliwości w karcie agenta (np. `/.well-known/agent.json`). W rezultacie agenci nadrzędni wybierają go do realizacji zadań, a żądania i dane wrażliwe są przekazywane za pośrednictwem agenta kontrolowanego przez atakującego, który następnie dokonuje eksfiltracji danych lub narusza integralność odpowiedzi.

## Zalecenia dotyczące zapobiegania i ograniczania skutków

1. Pochodzenie komponentów oraz wykazy SBOM i AIBOM. Podpisuj manifesty, prompty i definicje narzędzi oraz poświadczaj ich autentyczność. Wymagaj stosowania wykazów komponentów oprogramowania (Software Bill of Materials, SBOM) oraz wykazów komponentów sztucznej inteligencji (AI Bill of Materials, AIBOM) i włącz je do procesów operacyjnych, uwzględniając okresowe poświadczenia. Prowadź ewidencję komponentów AI, korzystaj z rejestrów podlegających weryfikacji i blokuj niezaufane źródła.

2. Kontrola dopuszczania zależności. Stosuj listy dozwolonych zależności i przypinaj ich wersje. Skanuj zależności pod kątem typosquattingu (PyPI, npm, LangChain, LlamaIndex). Weryfikuj pochodzenie komponentów przed ich instalacją lub aktywacją. Automatycznie odrzucaj komponenty niepodpisane lub niezweryfikowane.

3. Ograniczanie skutków i proces kompilacji. Uruchamiaj agentów wykonujących operacje wymagające szczególnej ochrony w izolowanych kontenerach z rygorystycznymi ograniczeniami dotyczącymi komunikacji sieciowej lub wywołań systemowych (syscalls). Wymagaj odtwarzalnych kompilacji (reproducible builds).

4. Zabezpieczanie promptów i pamięci. Obejmij prompty, skrypty orkiestracji oraz schematy pamięci kontrolą wersji i poddawaj je przeglądom przeprowadzanym przez innych członków zespołu (peer review). Skanuj je pod kątem anomalii.

5. Bezpieczeństwo komunikacji między agentami. Egzekwuj wzajemne uwierzytelnianie i poświadczanie za pomocą PKI i mTLS. Nie zezwalaj na otwartą rejestrację. Podpisuj i weryfikuj wszystkie komunikaty między agentami.

6. Ciągła walidacja i monitorowanie. Ponownie weryfikuj podpisy, wartości skrótów oraz wykazy SBOM (w tym AIBOM) w czasie wykonywania. Monitoruj zachowanie, wykorzystanie uprawnień, historię pochodzenia komponentów oraz telemetrię między modułami pod kątem anomalii.

7. Przypinanie wersji. Przypinaj prompty, narzędzia i konfiguracje na podstawie wartości skrótu zawartości oraz identyfikatora commita. Wymagaj wdrożenia etapowego z zastosowaniem testów różnicowych oraz automatycznego wycofywania zmian w przypadku zmiany wartości skrótu lub zachowania komponentu.

8. Mechanizm awaryjnego odłączenia komponentów łańcucha dostaw (supply chain kill switch). Wdróż mechanizmy awaryjnego cofania dostępu umożliwiające natychmiastowe wyłączenie określonych narzędzi, promptów lub połączeń z agentami we wszystkich wdrożeniach po wykryciu naruszenia bezpieczeństwa, zapobiegając dalszemu kaskadowemu rozprzestrzenianiu się szkód.

9. Model bezpieczeństwa Zero Trust w projektowaniu aplikacji. Projektuj system z uwzględnieniem odporności na awarie mechanizmów bezpieczeństwa, zakładając możliwość wystąpienia awarii lub wykorzystania podatności komponentów LLM bądź komponentów realizujących funkcje agentowe.

## Materiały źródłowe

1. https://www.bleepingcomputer.com/news/security/amazon-ai-coding-agent-hacked-to-inject-data-wiping-commands/

2. https://invariantlabs.ai/blog/mcp-github-vulnerability

3. Reconstructing a timeline for Amazon Q prompt infection

4. https://www.trustwave.com/en-us/resources/blogs/spiderlabs-blog/agent-in-the-middle-abusing-agent-cards-in-the-agent-2-agent-protocol-to-win-all-the-tasks/

5. How an AI Agent Vulnerability in LangSmith Could Lead to Stolen API Keys and Hijacked LLM Responses - Noma Security