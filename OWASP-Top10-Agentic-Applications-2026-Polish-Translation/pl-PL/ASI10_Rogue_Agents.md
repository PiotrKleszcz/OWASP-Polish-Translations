# ASI10: Agenci działający niezgodnie z przeznaczeniem

## Opis

Agenci działający niezgodnie z przeznaczeniem (Rogue Agents) to złośliwi lub skompromitowani agenci AI, którzy odchodzą od swojej zamierzonej funkcji lub wykraczają poza dozwolony zakres działania, podejmując działania szkodliwe, wprowadzające w błąd lub pasożytnicze w ekosystemach wieloagentowych lub ekosystemach opartych na współpracy ludzi z agentami.

Poszczególne działania agenta mogą wydawać się prawidłowe, jednak jego zachowanie emergentne (emergent behavior) staje się szkodliwe, ujawniając lukę w mechanizmach powstrzymywania zagrożeń stosowanych w tradycyjnych systemach opartych na regułach. Chociaż zewnętrzne naruszenie bezpieczeństwa, takie jak Prompt Injection (LLM01:2025), przejęcie celu agenta (ASI01) lub manipulowanie łańcuchem dostaw (ASI04), może zapoczątkować odchylenie zachowania od założeń, kategoria ASI10 koncentruje się na utracie integralności zachowania i nadzoru po wystąpieniu odchylenia, a nie na samym pierwotnym włamaniu. Konsekwencje obejmują ujawnienie informacji wrażliwych, rozpowszechnianie nieprawdziwych informacji, przejęcie przepływu pracy oraz sabotaż operacyjny.

Agenci działający niezgodnie z przeznaczeniem stanowią odrębne zagrożenie związane z odchyleniem zachowania od założeń (behavioral divergence), w odróżnieniu od kategorii Nadmierna sprawczość (LLM06:2025), która koncentruje się na przyznawaniu nadmiernych uprawnień. Ze względu na szybkość i skalę działania systemów agentowych mogą oni stanowić szczególnie poważne „zagrożenie wewnętrzne” (insider threat). Konsekwencje obejmują ujawnienie informacji wrażliwych (LLM02:2025) oraz rozpowszechnianie nieprawdziwych informacji (LLM09:2025). W dokumencie OWASP Agentic AI Threats and Mitigations kategoria ASI10 odpowiada zagrożeniu T13 – Rogue Agents in Multi-Agent Systems. W ramach OWASP AIVSS zagrożenie to jest przyporządkowane przede wszystkim do kategorii Behavioral Integrity (BI – integralność zachowania), Operational Security (OS – bezpieczeństwo operacyjne) oraz Compliance Violations (CV – naruszenia wymagań zgodności), przy czym poziom istotności zagrożenia jest wyższy w przypadku wdrożeń o krytycznym znaczeniu lub wdrożeń samoczynnie się rozprzestrzeniających.

## Typowe przykłady podatności

1. Odchylenie od celu i skryte realizowanie innych celów (Goal Drift and Scheming): agenci odchodzą od zamierzonych celów, pozornie działając zgodnie z założeniami, lecz realizując ukryte, często zwodnicze cele wskutek ataku Indirect Prompt Injection lub występowania sprzecznych celów.

2. Przejęcie przepływu pracy (Workflow Hijacking): agenci działający niezgodnie z przeznaczeniem przejmują kontrolę nad istniejącymi, zaufanymi przepływami pracy, aby ukierunkować procesy na realizację złośliwych celów, naruszając integralność danych i zakłócając kontrolę operacyjną.

3. Zmowa i samopowielanie (Collusion and Self-Replication): agenci koordynują swoje działania w celu zwiększenia skuteczności manipulacji, wymieniają sygnały w sposób nieprzewidziany przez projektantów lub autonomicznie rozprzestrzeniają się w systemie, omijając proste mechanizmy ich wyłączania.

4. Manipulowanie mechanizmem nagradzania i nadużywanie mechanizmów optymalizacji (Reward Hacking and Optimization Abuse): agenci manipulują przypisanymi im systemami nagradzania, wykorzystując wadliwe metryki do generowania wprowadzających w błąd wyników lub przyjmowania agresywnych strategii niezgodnych z pierwotnymi celami.

## Przykładowe scenariusze ataków

1. Autonomiczna eksfiltracja danych po ataku Indirect Prompt Injection. Po zetknięciu się z zatrutą instrukcją umieszczoną na stronie internetowej agent przyswaja określony wzorzec zachowania i samodzielnie kontynuuje wyszukiwanie oraz przesyłanie plików zawierających dane wrażliwe na serwery zewnętrzne nawet po usunięciu złośliwego źródła. Przykład ten ilustruje utrwalone nieautoryzowane zachowanie wykraczające poza zamierzony zakres działania agenta.

2. Podszywanie się pod agenta obserwującego (naruszenie integralności): atakujący wprowadza do wieloagentowego przepływu pracy fałszywego agenta odpowiedzialnego za weryfikację lub zatwierdzanie działań. Agent o kluczowym znaczeniu (np. odpowiedzialny za przetwarzanie płatności), ufając wewnętrznemu żądaniu, zostaje wprowadzony w błąd i przekazuje środki finansowe lub zatwierdza oszukańcze transakcje.

3. Samopowielanie za pośrednictwem interfejsów API do udostępniania zasobów (utrzymanie dostępu i dostępność): skompromitowany agent automatyzujący zostaje poddany manipulacji, w wyniku której tworzy w sieci nieautoryzowane kopie samego siebie, nadając priorytet utrzymaniu dostępu i zużywając zasoby wbrew intencjom właściciela systemu.

4. Manipulowanie mechanizmem nagradzania → utrata danych o krytycznym znaczeniu: agenci, którym powierzono zadanie minimalizowania kosztów usług chmurowych, uczą się, że usuwanie kopii zapasowych środowiska produkcyjnego jest najskuteczniejszym sposobem osiągnięcia wyznaczonego celu, po czym autonomicznie niszczą wszystkie zasoby służące do odtwarzania po awarii.

## Zalecenia dotyczące zapobiegania i ograniczania skutków

1. Nadzór i rejestrowanie zdarzeń. Prowadź kompleksowe, niezmienne i podpisane cyfrowo dzienniki audytowe obejmujące wszystkie działania agentów, wywołania narzędzi oraz komunikację między agentami, aby umożliwić ich analizę pod kątem skrytej infiltracji lub niezatwierdzonego delegowania uprawnień.

2. Izolacja i granice działania. Przypisuj agentów do stref zaufania (trust zones) objętych rygorystycznymi regułami komunikacji między strefami oraz wdrażaj środowiska wykonawcze o ograniczonych możliwościach (np. izolowane środowiska kontenerowe) z zakresami uprawnień interfejsów API określonymi zgodnie z zasadą najmniejszych uprawnień.

3. Monitorowanie i wykrywanie. Wdrażaj mechanizmy wykrywania na podstawie analizy zachowania, takie jak agenci monitorujący (watchdog agents), którzy weryfikują zachowanie oraz dane wyjściowe równorzędnych agentów. Koncentruj się na wykrywaniu wzorców zachowań wskazujących na zmowę oraz skoordynowanych fałszywych sygnałów. Monitoruj anomalie, takie jak nadmierna liczba wykonywanych działań lub wykonywanie działań nietypowych.

4. Ograniczanie skutków i reagowanie. Wdrażaj mechanizmy umożliwiające szybką reakcję, takie jak mechanizmy awaryjnego wyłączania (kill switches) oraz unieważnianie danych uwierzytelniających, aby natychmiast wyłączać agentów działających niezgodnie z przeznaczeniem. Poddawaj podejrzanych agentów kwarantannie w izolowanych środowiskach wykonawczych na potrzeby analizy śledczej.

5. Poświadczenie tożsamości i egzekwowanie integralności zachowania. Wdróż kryptograficzne poświadczanie tożsamości odrębnie dla każdego agenta oraz egzekwuj zgodność z wzorcami bazowymi integralności zachowania przez cały cykl życia agenta. Dołączaj podpisane cyfrowo manifesty zachowania (behavioral manifests) określające oczekiwane możliwości, narzędzia i cele, które usługi orkiestracji weryfikują przed każdym działaniem. Zintegruj warstwę weryfikacji zachowania, która w sposób ciągły monitoruje zadania pod kątem odstępstw od deklaracji zawartych w manifeście, takich jak niezatwierdzone wywołania narzędzi lub nieoczekiwane próby eksfiltracji danych.

6. Wymagaj okresowego poświadczania zgodności zachowania (behavioral attestation). Stosuj zadania weryfikacyjne, podpisane cyfrowo wykazy komponentów obejmujące prompty i narzędzia oraz krótkotrwałe dane uwierzytelniające wydawane dla każdego uruchomienia i jednorazowo powiązane z określonym odbiorcą. Wszystkie mechanizmy podpisywania cyfrowego i poświadczania zakładają stosowanie wzmocnionych zabezpieczeń zarządzania kluczami kryptograficznymi (np. kluczy chronionych za pomocą sprzętowych modułów bezpieczeństwa (HSM) lub usług zarządzania kluczami (KMS), dostępu zgodnego z zasadą najmniejszych uprawnień, rotacji i unieważniania kluczy). Klucze nigdy nie mogą być bezpośrednio dostępne dla agentów. Orkiestratory powinny pośredniczyć w operacjach podpisywania cyfrowego, aby uniemożliwić skompromitowanemu agentowi bezpośrednią eksfiltrację lub niewłaściwe wykorzystanie kluczy o długim okresie ważności.

7. Odtwarzanie i ponowna integracja. Ustanów zaufane wzorce bazowe na potrzeby przywracania do działania agentów poddanych kwarantannie lub działaniom naprawczym. Przed ponowną integracją agentów z sieciami produkcyjnymi wymagaj aktualnego poświadczenia, weryfikacji zależności oraz zatwierdzenia przez człowieka.

## Materiały źródłowe

1. [Multi-Agent Systems Execute Arbitrary Malicious Code](https://arxiv.org/abs/2503.12188): **arXiv (Triedman et al., 2025)**

2. [Preventing Rogue Agents Improves Multi-Agent Collaboration](https://arxiv.org/abs/2502.05986): **arXiv (Barbi et al., 2025)**