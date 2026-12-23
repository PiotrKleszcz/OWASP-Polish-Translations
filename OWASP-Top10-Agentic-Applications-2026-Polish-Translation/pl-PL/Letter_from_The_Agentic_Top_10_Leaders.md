# List od kierowników projektu Agentic Top 10

Systemy agentowej sztucznej inteligencji (ang. Agentic AI) szybko przechodzą od pilotażu do środowisk produkcyjnych w sektorze finansowym, ochronie zdrowia, obronności, infrastrukturze krytycznej oraz sektorze publicznym. W przeciwieństwie do automatyzacji przeznaczonych do realizacji określonych zadań agenci planują, podejmują decyzje i wykonują wieloetapowe działania w różnych systemach, często w imieniu użytkowników i zespołów. W ramach Agentic Security Initiative rozpoczęto już definiowanie środków ochronnych dla aplikacji agentowych, publikując zbiór wytycznych obejmujących cały cykl życia tych aplikacji.

Nasza podstawowa taksonomia (Agentic AI - Threats and Mitigations) zawiera podstawową definicję agentów, przedstawia ich powiązania z aplikacjami wykorzystującymi duże modele językowe (LLM), omawia rolę autonomii oraz szczegółowo opisuje zagrożenia i środki zaradcze. Dodatkowe dokumenty dotyczą modelowania zagrożeń (Agentic Threat Modelling Guide), zapewniania bezpieczeństwa architektury, projektowania, tworzenia i wdrażania aplikacji agentowych (Securing Agentic Applications), a także zarządzania i nadzoru nad sztuczną inteligencją (State of Agentic AI Security and Governance).

Publikacje te stanowią kompleksowy zbiór wytycznych, który ma służyć zarówno jako materiał referencyjny, jak i źródło szczegółowej wiedzy. Jednak ze względu na ich szeroki zakres twórcom systemów, specjalistom odpowiedzialnym za ochronę systemów oraz decydentom może być trudno zastosować je w codziennej praktyce.

Nasza publikacja OWASP Top 10 for Agentic Applications (zwana również OWASP Agentic Top 10) stanowi drogowskaz i podstawowe źródło informacji dla osób kierujących działaniami w zakresie bezpieczeństwa oraz praktyków bezpieczeństwa. Pomaga im zrozumieć dziesięć zagrożeń o najpoważniejszych skutkach, przeciwdziałać im oraz podjąć pierwsze działania w tym zakresie.

Wykorzystuje standardowy i powszechnie stosowany format OWASP Top 10, aby przedstawić zwięzłe, praktyczne wytyczne możliwe do wdrożenia. Każda pozycja zawiera krótki opis, typowe podatności, przykładowe scenariusze oraz, co najważniejsze, środki zaradcze, które zespoły mogą zacząć wdrażać już dziś.

Naszym celem jest uproszczenie i powiązanie istniejących wytycznych oraz uniknięcie dalszego mnożenia nakładających się na siebie zaleceń. Poszczególne kategorie mapujemy na naszą publikację Agentic AI Threats and Mitigations, która pozostaje podstawową, szczegółową taksonomią stanowiącą fundament niniejszego zestawienia Top 10.

Koncentrujemy się na aplikacjach agentowych, jednak nie będą one funkcjonować w izolacji, a ich tworzenie będzie stanowić część procesu tworzenia aplikacji wykorzystujących LLM. Z tego względu poszczególne pozycje naszego zestawienia odwołują się do OWASP Top 10 for LLM Applications oraz innych odpowiednich standardów. Obejmują one różne pozostałe zestawienia OWASP Top 10, standard CycloneDX, Top 10 for Non-Human Identities (NHI) oraz OWASP AI Vulnerability Scoring System (AIVSS), służący do punktacji i ustalania priorytetów.

Agenci zwiększają oddziaływanie istniejących podatności. Rozwijamy koncepcje zasady najmniejszych uprawnień (ang. Least Privilege) oraz nadmiernej sprawczości (ang. Excessive Agency), odwołując się do zasady minimalnej sprawczości (ang. Least Agency). Wyraża ona nasze zalecenie, aby organizacje unikały zbędnej autonomii. Wprowadzanie zachowań agentowych tam, gdzie nie są one potrzebne, zwiększa powierzchnię ataku, nie przynosząc dodatkowych korzyści. Równie nieodzowne staje się zapewnienie wysokiego poziomu obserwowalności (ang. observability). Bez dokładnego wglądu w to, co robią agenci, dlaczego podejmują określone działania i jakie narzędzia wywołują, zbędna autonomia może w sposób niezauważalny zwiększać powierzchnię ataku i przekształcać drobne problemy w awarie obejmujące cały system.

Niniejszy dokument jest dziełem globalnej społeczności OWASP. Dziesiątki ekspertów ds. bezpieczeństwa reprezentujących przemysł, środowisko akademickie i administrację publiczną wniosły wkład w postaci wyników badań nad zagrożeniami, ustaleń z testów red team oraz środków zaradczych sprawdzonych w praktyce. Wsparcia udzieliły organizacje tworzące platformy agentowe, instytucje publiczne oraz dostawcy produktów.

W sekcji „Podziękowania” zamieszczono listę osób odpowiedzialnych za poszczególne kategorie, współtwórców, członków naszego znakomitego zespołu ekspertów recenzujących oraz organizacji uczestniczących w procesie recenzowania. Dzięki ich zaangażowaniu mogliśmy uwzględnić różnorodne wnioski wynikające z praktycznych doświadczeń.

Jesteśmy im niezmiernie wdzięczni i będziemy nadal rozwijać nasze prace zgodnie z przyjętym w OWASP podejściem, w którym eksperci wyznaczają kierunek działań, a społeczność uczestniczy w ich realizacji. Podejście to opiera się na otwartej współpracy, recenzji partnerskiej oraz dowodach pochodzących z badań, analizy exploitów, incydentów i wyzwań związanych z wdrożeniami w rzeczywistych środowiskach.

Z serdecznymi pozdrowieniami,

John Sotiropoulos, członek zarządu OWASP GenAI Security Project i współkierujący ASI, przewodniczący Agentic Top 10

Keren Katz, kierowniczka projektu Agentic Top 10, członkini głównego zespołu ASI w ramach OWASP GenAI Security Project

Ron F. Del Rosario, członek głównego zespołu OWASP GenAI Security Project i współkierujący ASI-