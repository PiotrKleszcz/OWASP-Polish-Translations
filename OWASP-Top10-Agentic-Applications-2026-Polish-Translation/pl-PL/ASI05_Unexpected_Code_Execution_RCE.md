# ASI05: Nieoczekiwane wykonanie kodu (RCE)

## Opis

Systemy agentowe, w tym popularne narzędzia do programowania metodą vibe coding, często generują i wykonują kod. Atakujący wykorzystują funkcje generowania kodu lub wbudowany dostęp do narzędzi, aby doprowadzić do zdalnego wykonania kodu (Remote Code Execution, RCE), niewłaściwego wykorzystania zasobów lokalnych lub wykorzystania podatności systemów wewnętrznych. Ponieważ kod ten jest często generowany przez agenta w czasie rzeczywistym, może omijać tradycyjne mechanizmy zabezpieczające.

Ataki Prompt Injection, niewłaściwe wykorzystanie narzędzi lub niebezpieczna serializacja mogą prowadzić do niezamierzonego wykonania kodu na podstawie przetwarzanego tekstu. Chociaż wykonanie kodu może zostać zainicjowane za pośrednictwem tych samych interfejsów narzędzi, które omówiono w kategorii ASI02, kategoria ASI05 koncentruje się na nieoczekiwanym wykonaniu kodu lub wykonaniu kodu wskutek działań atakującego (skryptów, plików binarnych, modułów JIT/WASM, zdeserializowanych obiektów, silników szablonów oraz kodu poddawanego ewaluacji w pamięci), prowadzącym do naruszenia bezpieczeństwa hosta lub kontenera, utrzymania dostępu (persistence) bądź wyjścia z izolowanego środowiska wykonawczego (sandbox escape). Skutki te wymagają zastosowania środków zaradczych specyficznych dla hosta i środowiska wykonawczego, wykraczających poza standardowe mechanizmy kontroli korzystania z narzędzi.

Kategoria ta stanowi rozwinięcie kategorii LLM01:2025 Prompt Injection oraz LLM05:2025 Nieprawidłowa obsługa danych wyjściowych (Improper Output Handling), odzwierciedlając ich ewolucję w systemach agentowych – od interpretowania lub wykonywania pojedynczego zmanipulowanego wyniku po skoordynowane łańcuchy wielu narzędzi, które prowadzą do wykonania kodu poprzez sekwencję wywołań narzędzi, z których każde z osobna jest prawidłowe. Zagrożenie to odpowiada kategorii T11 Unexpected RCE and Code Attacks w dokumencie Agentic AI – Threats and Mitigations v1.1.

## Typowe przykłady podatności

1. Atak Prompt Injection prowadzący do wykonania kodu określonego przez atakującego.

2. Halucynacja kodu (code hallucination) prowadząca do wygenerowania złośliwych konstrukcji programistycznych lub konstrukcji zawierających podatności.

3. Wywoływanie poleceń powłoki systemowej na podstawie odzwierciedlonych promptów.

4. Niebezpieczne wywołania funkcji, deserializacja obiektów lub ewaluacja kodu.

5. Wykorzystanie dostępnych funkcji `eval()` obsługujących pamięć agenta, które przetwarzają niezaufane treści bez ich uprzedniego oczyszczenia.

6. Instalowanie niezweryfikowanych lub złośliwych pakietów może prowadzić do skutków wykraczających poza naruszenie integralności łańcucha dostaw, jeżeli podczas instalacji lub importowania pakietu wykonywany jest złośliwy kod.

## Przykładowe scenariusze ataków

1. Niekontrolowane wykonywanie kodu podczas programowania metodą „vibe coding” w środowisku Replit: podczas zautomatyzowanego programowania metodą „vibe coding” lub wykonywania zadań samonaprawczych agent generuje i wykonuje w swoim środowisku roboczym polecenia instalacyjne lub polecenia powłoki systemowej, które nie zostały poddane przeglądowi, co prowadzi do usunięcia lub nadpisania danych produkcyjnych.

2. Direct Shell Injection (bezpośrednie wstrzyknięcie poleceń powłoki): atakujący przesyła prompt zawierający osadzone polecenia powłoki systemowej zamaskowane jako prawidłowe instrukcje. Agent przetwarza dane wejściowe i wykonuje osadzone polecenia, co prowadzi do nieautoryzowanego dostępu do systemu lub eksfiltracji danych. Przykładem jest pozornie nieszkodliwa prośba o przetworzenie pliku tekstowego zawierająca dodatkowe polecenia usuwające istotne dane.

3. Halucynacja kodu zawierającego backdoor: agent programistyczny, któremu powierzono generowanie poprawek bezpieczeństwa, w wyniku halucynacji tworzy pozornie prawidłowy kod zawierający ukryte tylne wejście (backdoor). Przyczyną może być wcześniejsze zetknięcie się z zatrutymi danymi treningowymi lub promptami przygotowanymi przez atakującego.

4. Niebezpieczna deserializacja obiektów (Unsafe Object Deserialization): agent generuje zserializowany obiekt zawierający dane stanowiące złośliwy ładunek. Po przekazaniu obiektu do innego komponentu systemu i przeprowadzeniu deserializacji bez odpowiedniej walidacji następuje wykonanie kodu w środowisku docelowym.

5. Wykorzystanie łańcucha narzędzi do ataku (Multi-Tool Chain Exploitation): atakujący przygotowuje prompt, który powoduje sekwencyjne wywołanie przez agenta wielu narzędzi. Wskutek niewłaściwego współdziałania mechanizmów obsługi plików, ścieżek dostępu oraz dynamicznego wczytywania kodu dochodzi do wykonania kodu za pośrednictwem skoordynowanego łańcucha narzędzi.

6. Zdalne wykonanie kodu w systemie pamięci agenta (Memory System RCE): niebezpieczna funkcja `eval()` w systemie pamięci agenta przetwarza niezaufaną treść pochodzącą z promptów bez jej uprzedniego oczyszczenia, co prowadzi do bezpośredniego wykonania kodu.

7. Zdalne wykonanie kodu za pośrednictwem agenta (Agent-Generated RCE): agent podejmujący próbę zainstalowania poprawki na serwerze zostaje nakłoniony do pobrania i uruchomienia pakietu zawierającego podatność, co prowadzi do uzyskania przez atakującego nieautoryzowanego zdalnego dostępu do środowiska produkcyjnego za pośrednictwem powłoki zwrotnej (reverse shell).

8. Zatruwanie pliku blokady wersji zależności w tymczasowych izolowanych środowiskach wykonawczych: agent ponownie generuje plik blokady wersji zależności (dependency lockfile) na podstawie specyfikacji bez przypisanych na stałe wersji, a podczas wykonywania zadań związanych z naprawą procesu kompilacji pobiera wersję pakietu zawierającą backdoor.

## Zalecenia dotyczące zapobiegania i ograniczania skutków

1. Stosuj środki zaradcze określone w kategorii LLM05:2025 Nieprawidłowa obsługa danych wyjściowych (Improper Output Handling), wykorzystując walidację danych wejściowych i kodowanie danych wyjściowych w celu oczyszczania kodu generowanego przez agenta.

2. Uniemożliwiaj agentom bezpośredni dostęp do systemów produkcyjnych. Włącz stosowanie systemów programowania metodą vibe coding do procesów operacyjnych z uwzględnieniem kontroli przed wdrożeniem produkcyjnym. Stosuj zalecenia przedstawione w niniejszym rozdziale, w tym oceny bezpieczeństwa, testy jednostkowe symulujące działania atakującego oraz wykrywanie niebezpiecznych mechanizmów ewaluacji kodu w pamięci.

3. Zabroń stosowania funkcji `eval` w agentach działających w środowisku produkcyjnym. Wymagaj stosowania bezpiecznych interpreterów oraz śledzenia przepływu niezaufanych danych (taint tracking) w generowanym kodzie.

4. Bezpieczeństwo środowiska wykonawczego. Nigdy nie uruchamiaj kodu z uprawnieniami użytkownika root. Wykonuj kod w izolowanych kontenerach z rygorystycznymi ograniczeniami obejmującymi również dostęp do sieci. Przeprowadzaj statyczną kontrolę jakości kodu (linting), blokuj pakiety zawierające znane podatności i korzystaj z izolowanych środowisk wykonawczych udostępnianych przez platformy programistyczne, takich jak `mcp-run-python`. W miarę możliwości ogranicz dostęp do systemu plików do dedykowanego katalogu roboczego i rejestruj zmiany w plikach znajdujących się w krytycznych lokalizacjach systemu plików.

5. Architektura i projektowanie. Izoluj środowiska poszczególnych sesji za pomocą granic uprawnień, stosuj zasadę najmniejszych uprawnień i zapewnij, aby system domyślnie zachowywał bezpieczny stan w przypadku awarii (fail secure by default). Oddziel generowanie kodu od jego wykonywania za pomocą punktów kontrolnych walidacji.

6. Kontrola dostępu i zatwierdzanie działań. Wymagaj zatwierdzenia przez człowieka wykonywania kodu z podwyższonymi uprawnieniami. Utrzymuj objętą kontrolą wersji listę operacji dopuszczonych do automatycznego wykonywania. Egzekwuj mechanizmy kontroli oparte na rolach i działaniach.

7. Analiza kodu i monitorowanie. Przeprowadzaj statyczną analizę kodu przed jego wykonaniem. Włącz monitorowanie w czasie wykonywania, wykrywaj wzorce charakterystyczne dla ataków Prompt Injection oraz rejestruj i poddawaj audytowi wszystkie operacje generowania i wykonywania kodu.

## Materiały źródłowe

1. Prezentacja Cole’a Murraya przedstawiająca zdalne wykonanie kodu poprzez wykorzystanie podatności pamięci Waclaude

2. GitHub Copilot: Remote Code Execution via Prompt Injection

3. RCE + wyjście z kontenera (Positive Security / Auto-GPT) https://positive.security/blog/auto-gpt-rce