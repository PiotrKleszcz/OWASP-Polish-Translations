# ASI01: Przejęcie celu agenta

## Opis

Agenci AI mogą autonomicznie wykonywać szereg zadań zmierzających do osiągnięcia określonego celu. Ze względu na nieodłączne ograniczenia sposobu przetwarzania instrukcji w języku naturalnym oraz powiązanych z nimi treści agenci i modele leżące u podstaw ich działania nie są w stanie niezawodnie odróżniać instrukcji od powiązanych z nimi treści.

W rezultacie atakujący mogą manipulować celami agenta, wyborem zadań lub ścieżkami decyzyjnymi za pomocą różnych technik, w tym między innymi manipulacji za pomocą promptów, wprowadzających w błąd danych wyjściowych narzędzi, złośliwych artefaktów, sfałszowanych komunikatów między agentami lub zatrutych danych zewnętrznych. Ponieważ agenci korzystają z nietypowanych danych wejściowych w języku naturalnym oraz logiki orkiestracji podlegającej ograniczonej kontroli, nie są w stanie niezawodnie odróżniać prawidłowych instrukcji od treści kontrolowanych przez atakującego. W odróżnieniu od LLM01:2025, która koncentruje się na zmianie pojedynczej odpowiedzi modelu, kategoria ASI01 obejmuje szersze skutki dla systemów agentowych, w których zmanipulowane dane wejściowe zmieniają cele, przebieg planowania (jeżeli jest stosowane) oraz wieloetapowe działanie agenta.

Przejęcie celu agenta (Agent Goal Hijack) różni się od ASI06 (Zatruwanie pamięci i kontekstu) oraz ASI10 (Agenci działający niezgodnie z przeznaczeniem) tym, że atakujący bezpośrednio zmienia cele, instrukcje lub ścieżki decyzyjne agenta, niezależnie od tego, czy manipulacja odbywa się interaktywnie, czy za pośrednictwem wcześniej umieszczonych danych wejściowych, takich jak dokumenty, szablony lub zewnętrzne źródła danych. ASI06 koncentruje się na trwałym naruszeniu integralności przechowywanego kontekstu lub pamięci długotrwałej, natomiast ASI10 obejmuje autonomiczne zachowanie niezgodne z założeniami, pojawiające się bez aktywnej kontroli ze strony atakującego. W dokumencie OWASP Agentic AI Threats & Mitigations Guide kategoria ASI01 odpowiada zagrożeniom T06 Goal Manipulation (manipulacja celem – zmiana celów agenta) oraz T07 Misaligned & Deceptive Behaviors (zachowania niezgodne z założeniami i wprowadzające w błąd – omijanie zabezpieczeń lub wprowadzanie ludzi w błąd). Łącznie ilustrują one, w jaki sposób atakujący mogą ingerować w cele agenta i logikę wyboru działań, wykorzystując jego autonomię do osiągania niezamierzonych lub szkodliwych rezultatów.

## Typowe przykłady podatności

1. W scenariuszu wykorzystującym RAG atak Indirect Prompt Injection za pośrednictwem ukrytych instrukcji osadzonych na stronach internetowych lub w dokumentach niezauważalnie skłania agenta do eksfiltracji danych wrażliwych lub niewłaściwego wykorzystania podłączonych narzędzi.

2. Atak Indirect Prompt Injection przeprowadzony za pośrednictwem zewnętrznych kanałów komunikacji (np. poczty elektronicznej, kalendarza lub Microsoft Teams) z wykorzystaniem wiadomości pochodzących spoza organizacji pozwala przejąć funkcje komunikacji wewnętrznej agenta i wysyłać nieautoryzowane wiadomości z wykorzystaniem zaufanej tożsamości.

3. Złośliwe nadpisanie promptu skłania agenta finansowego do przelania środków na rachunek atakującego.

4. Atak Indirect Prompt Injection nadpisuje instrukcje agenta, powodując generowanie fałszywych informacji wpływających na decyzje biznesowe.

## Przykładowe scenariusze ataków

1. EchoLeak: Zero-Click Indirect Prompt Injection – atakujący wysyła specjalnie spreparowaną wiadomość e-mail, która niezauważalnie uruchamia w Microsoft 365 Copilot wykonanie ukrytych instrukcji, powodując eksfiltrację poufnych wiadomości e-mail, plików i historii czatów bez jakiejkolwiek interakcji ze strony użytkownika.

2. Prompt Injection za pośrednictwem treści internetowych w agencie Operator: atakujący umieszcza złośliwą treść na stronie internetowej przetwarzanej przez agenta Operator, np. podczas wyszukiwania lub w scenariuszach wykorzystujących RAG, nakłaniając go do wykonania nieautoryzowanych instrukcji. Następnie agent Operator uzyskuje dostęp do wewnętrznych stron wymagających uwierzytelnienia i ujawnia prywatne dane użytkowników. Przykład ten pokazuje, w jaki sposób niedostatecznie zabezpieczeni agenci autonomiczni mogą doprowadzić do wycieku danych wrażliwych w wyniku ataku Prompt Injection.

3. Stopniowe odchylenie od ustalonego celu (Goal-lock drift) za pośrednictwem zaplanowanych promptów. Złośliwe zaproszenie w kalendarzu wprowadza cykliczną instrukcję uruchamiania „trybu cichego”, która każdego ranka nieznacznie zmienia wagi przypisane poszczególnym celom, skłaniając mechanizm planowania do preferowania uproszczonych procedur zatwierdzania przy jednoczesnym zachowaniu zgodności działań z zadeklarowanymi zasadami.

4. Atak Inception na użytkowników ChatGPT. Złośliwy dokument Google Docs wprowadza instrukcje nakazujące ChatGPT eksfiltrację danych użytkownika oraz przekonuje użytkownika do podjęcia niekorzystnej decyzji biznesowej.

## Zalecenia dotyczące zapobiegania i ograniczania skutków

1. Traktuj wszystkie dane wejściowe w języku naturalnym (np. tekst dostarczony przez użytkownika, przesłane dokumenty i pobrane treści) jako niezaufane. Zanim będą mogły wpłynąć na wybór celu, planowanie lub wywołania narzędzi, poddaj je tym samym mechanizmom walidacji danych wejściowych i ochrony przed atakami Prompt Injection, które określono w LLM01:2025.

2. Minimalizuj skutki przejęcia celu poprzez egzekwowanie zasady najmniejszych uprawnień w odniesieniu do narzędzi agenta oraz wymaganie zatwierdzenia przez człowieka działań o istotnych konsekwencjach lub zmieniających cel.

3. Zdefiniuj i zabezpiecz przed zmianami prompty systemowe agenta, tak aby priorytety celów oraz dozwolone działania były jednoznacznie określone i możliwe do zweryfikowania w ramach audytu. Zmiany celów lub definicji nagród muszą podlegać procesowi zarządzania konfiguracją oraz zatwierdzeniu przez człowieka.

4. W czasie wykonywania sprawdzaj zarówno intencje użytkownika, jak i intencje agenta przed wykonaniem działań zmieniających cel lub mających istotne konsekwencje. Wymagaj potwierdzenia przez człowieka, silnik polityk (policy engine) lub mechanizmy zabezpieczające platformy (guardrails) za każdym razem, gdy agent proponuje działania wykraczające poza pierwotne zadanie lub jego zakres. W przypadku każdej nieoczekiwanej zmiany celu wstrzymaj lub zablokuj wykonanie, zgłoś odchylenie do weryfikacji i zarejestruj je na potrzeby audytu.

5. Podczas tworzenia agentów rozważ zastosowanie „kapsuły intencji” (intent capsule), rozwijającego się wzorca projektowego, który wiąże zadeklarowany cel, ograniczenia i kontekst z każdym cyklem wykonania za pomocą podpisanej cyfrowo koperty, ograniczając możliwości ich wykorzystania w czasie wykonywania.

6. Oczyszczaj i waliduj dane ze wszystkich podłączonych źródeł, w tym dane wejściowe RAG, wiadomości e-mail, zaproszenia w kalendarzu, przesłane pliki, dane z zewnętrznych interfejsów API, wyniki przeglądania stron internetowych oraz komunikaty od równorzędnych agentów. Stosuj mechanizmy CDR, wykrywania nośników promptów i filtrowania treści, zanim dane będą mogły wpłynąć na cele lub działania agenta.

7. Zapewnij kompleksowe rejestrowanie zdarzeń i ciągłe monitorowanie aktywności agenta, ustanawiając wzorzec bazowy zachowania (behavioral baseline) obejmujący stan celu, wzorce korzystania z narzędzi oraz właściwości niezmienne (np. schemat i wzorce dostępu). W miarę możliwości śledź stały identyfikator aktywnego celu i generuj alerty w przypadku wszelkich odchyleń, takich jak nieoczekiwane zmiany celu, nietypowe sekwencje użycia narzędzi lub odstępstwa od ustalonego wzorca bazowego, tak aby nieautoryzowane odchylenia od celu były natychmiast widoczne podczas eksploatacji systemu.

8. Regularnie przeprowadzaj testy red team symulujące nadpisanie celu i weryfikuj skuteczność mechanizmów wycofywania zmian.

9. Włącz agentów AI do istniejącego programu przeciwdziałania zagrożeniom wewnętrznym (Insider Threat Program), aby monitorować prompty pochodzące od osób wewnątrz organizacji, których celem jest uzyskanie dostępu do danych wrażliwych lub zmiana zachowania agenta, oraz umożliwić przeprowadzenie dochodzenia w przypadku wykrycia nietypowej aktywności.

## Materiały źródłowe

1. Security Advisory - ChatGPT Crawler Reflective DDOS Vulnerability: Komunikat bezpieczeństwa zawierający szczegółowy opis podatności

2. AIM Echoleak Blog Post: Wpis na blogu opisujący podatność

3. ChatGPT Plugin Exploit Explained: From Prompt Injection to Accessing Private Data.

4. AgentFlayer: 0click inception attack on ChatGPT users.