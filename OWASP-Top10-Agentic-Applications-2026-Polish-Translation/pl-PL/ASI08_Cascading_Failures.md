# ASI08: Awarie kaskadowe

## Opis

Awarie kaskadowe w systemach agentowych występują, gdy pojedynczy błąd (halucynacja, złośliwe dane wejściowe, naruszenie integralności narzędzia lub zatruta pamięć) rozprzestrzenia się pomiędzy autonomicznymi agentami, a jego skutki narastają, prowadząc do szkód obejmujących cały system. Ponieważ agenci autonomicznie planują działania, utrwalają stan i delegują zadania, pojedynczy błąd może ominąć weryfikację poszczególnych etapów przez człowieka i utrwalić się w zapisanym stanie. W miarę jak agenci samorzutnie nawiązują nowe powiązania z narzędziami lub równorzędnymi agentami, te utajone błędy mogą prowadzić do uruchomienia łańcucha operacji uprzywilejowanych, które naruszają poufność, integralność i dostępność, powodując rozległe awarie usług w sieciach agentów, systemach i przepływach pracy.

Kategoria Awarie kaskadowe (Cascading Failures) opisuje propagację początkowego błędu i wzmacnianie jego skutków wśród agentów, narzędzi oraz przepływów pracy, wskutek czego pojedynczy błąd wpływa na funkcjonowanie całego systemu. Sama pierwotna podatność pozostaje poza zakresem tej kategorii.

ASI08 koncentruje się na propagacji błędów i wzmacnianiu ich skutków, niezależnie od źródła ich powstania. Pierwotny defekt należy klasyfikować w ramach ASI04, ASI06 lub ASI07, jeżeli stanowi on bezpośrednie naruszenie bezpieczeństwa, takie jak zmanipulowana zależność, zatruta pamięć lub sfałszowany komunikat. Kategorię ASI08 należy stosować wyłącznie wtedy, gdy defekt ten rozprzestrzenia się pomiędzy agentami, sesjami lub przepływami pracy, powodując mierzalne rozprzestrzenianie się skutków na wiele komponentów (fan-out) lub wywierając wpływ na cały system, wykraczający poza pierwotne naruszenie bezpieczeństwa.

Do obserwowalnych objawów należą szybkie rozprzestrzenianie się skutków na wiele komponentów, gdy jedna błędna decyzja w krótkim czasie uruchamia wielu agentów lub wiele zadań na kolejnych etapach przetwarzania, rozprzestrzenianie się błędów między domenami lub dzierżawcami poza pierwotnym kontekstem, naprzemienne ponawianie prób (oscillating retries) lub powstawanie pętli sprzężenia zwrotnego między agentami, a także lawinowy wzrost liczby elementów w kolejkach (queue storms) na kolejnych etapach przetwarzania lub powtarzanie się identycznych intencji. Każdy z tych objawów stanowi punkt umożliwiający wykrywanie zagrożeń i podejmowanie działań operacyjnych związanych z kategorią ASI08.

Awarie kaskadowe nasilają się wśród połączonych ze sobą agentów, tworząc łańcuchy zagrożeń opisanych w OWASP LLM Top 10. LLM01:2025 Prompt Injection oraz LLM06:2025 Nadmierna sprawczość (Excessive Agency) mogą powodować autonomiczne uruchamianie narzędzi, które rozprzestrzeniają błędy bez weryfikacji przez człowieka, natomiast LLM04:2025 Zatruwanie danych i modeli (Data and Model Poisoning) w pamięci trwałej może prowadzić do zniekształcenia procesu podejmowania decyzji w wielu sesjach i przepływach pracy. Dokument Agentic AI – Threats and Mitigations 1.1 opisuje to zagrożenie w kategorii T5 – Cascading Hallucination Attacks, natomiast T8 – Repudiation and Untraceability podkreśla fundamentalne znaczenie mechanizmu obronnego polegającego na możliwości śledzenia zachowań kaskadowych, przypisywania ich odpowiedzialnym podmiotom oraz poddawania ich audytowi dzięki odpornemu na zakłócenia rejestrowaniu zdarzeń i mechanizmom niezaprzeczalności (non-repudiation), które zapobiegają niewykrytej propagacji. Narastanie tych zagrożeń uwidacznia jednak potencjalną dysproporcję pomiędzy szybkością i skalą propagacji błędów w systemie wieloagentowym a zdolnością człowieka do nadążania za tymi procesami w celu zapewnienia bezpiecznego i skutecznego działania systemu. W rezultacie pozostają pewne rodzaje ryzyka nieobjęte środkami zaradczymi, które przedsiębiorstwo musi starannie ocenić, aby upewnić się, że mieszczą się w ogólnym budżecie ryzyka (risk budget) organizacji.

## Typowe przykłady podatności

1. Sprzężenie mechanizmu planowania z mechanizmem wykonawczym (planner–executor coupling). Mechanizm planowania, który generuje halucynacje lub został skompromitowany, przekazuje niebezpieczne instrukcje, które mechanizm wykonawczy automatycznie realizuje bez walidacji, zwielokrotniając negatywne skutki wśród agentów.

2. Naruszenie integralności pamięci trwałej. Zatrute cele długoterminowe lub wpisy dotyczące stanu nadal wpływają na nowe plany i delegowanie zadań, powodując propagację tego samego błędu nawet po usunięciu jego pierwotnego źródła.

3. Awarie kaskadowe między agentami spowodowane zatrutymi komunikatami. Pojedyncza zmanipulowana aktualizacja powoduje, że równorzędni agenci podejmują działania na podstawie fałszywych alertów lub instrukcji ponownego uruchomienia systemów, rozprzestrzeniając zakłócenia na kolejne regiony.

4. Kaskadowe niewłaściwe wykorzystanie narzędzi i eskalacja uprawnień. Niewłaściwe wykorzystanie przez jednego agenta mechanizmu integracji lub danych uwierzytelniających zapewniających podwyższone uprawnienia prowadzi do powtarzania niebezpiecznych działań przez agentów na kolejnych etapach przetwarzania lub do ujawnienia odziedziczonych danych.

5. Kaskada automatycznych wdrożeń spowodowana zmanipulowaną aktualizacją. Zatruta lub wadliwa wersja oprogramowania rozpowszechniana przez orkiestrator (orchestrator) automatycznie trafia do wszystkich połączonych agentów, zwiększając zasięg naruszenia bezpieczeństwa poza jego pierwotne źródło.

6. Kaskada skutków stopniowego odchylenia od zasad nadzoru (governance drift). Nadzór człowieka słabnie po kolejnych pomyślnie zakończonych operacjach. Zbiorcze zatwierdzanie działań lub łagodzenie polityk prowadzi do niekontrolowanego rozprzestrzeniania się odchyleń konfiguracji (configuration drift) między agentami.

7. Wzmacnianie skutków przez pętlę sprzężenia zwrotnego (feedback-loop amplification). Co najmniej dwóch agentów wzajemnie wykorzystuje swoje dane wyjściowe, tworząc samowzmacniającą się pętlę, która potęguje skutki początkowych błędów lub wyników fałszywie dodatnich.

## Przykładowe scenariusze ataków

1. Awarie kaskadowe w obrocie instrumentami finansowymi: atak Prompt Injection (LLM01:2025) zakłóca działanie agenta analizującego rynek, prowadząc do zawyżenia limitów ryzyka. Agenci odpowiedzialni za zarządzanie pozycjami i realizację transakcji automatycznie zawierają transakcje obejmujące większe pozycje, podczas gdy mechanizmy kontroli zgodności nie wykrywają nieprawidłowości w działaniach „mieszczących się w granicach parametrów”.

2. Propagacja błędnych procedur w ochronie zdrowia: manipulowanie łańcuchem dostaw (ASI04) prowadzi do naruszenia integralności danych dotyczących leków. Agent odpowiedzialny za leczenie automatycznie modyfikuje procedury terapeutyczne, a agent koordynujący opiekę rozpowszechnia je w całej sieci bez weryfikacji przez człowieka.

3. Awaria orkiestracji w chmurze: zatrucie danych i modeli (LLM04:2025) w mechanizmie planowania zasobów prowadzi do przyznania nieautoryzowanych uprawnień oraz nadmiernego zwiększenia ilości wykorzystywanych zasobów. Agent odpowiedzialny za bezpieczeństwo wprowadza te zmiany, a agent odpowiedzialny za wdrożenia udostępnia kosztowną infrastrukturę zawierającą mechanizmy typu backdoor, bez odrębnego zatwierdzania poszczególnych zmian.

4. Naruszenie bezpieczeństwa operacji związanych z cyberbezpieczeństwem: kradzież danych uwierzytelniających usług, możliwa wskutek zagrożeń opisanych w LLM06:2025 oraz LLM03:2025, prowadzi do błędnego klasyfikowania rzeczywistych alertów jako fałszywych. Mechanizmy reagowania na incydenty (Incident Response, IR) wyłączają zabezpieczenia i usuwają dzienniki zdarzeń, a mechanizmy kontroli zgodności raportują wskaźniki niewykazujące nieprawidłowości.

5. Awaria kontroli jakości (Quality Control, QC) w procesie produkcyjnym: wstrzyknięcie danych do pamięci (ASI06) w połączeniu z zatrutą wiedzą związaną z LLM08:2025 prowadzi do zatwierdzania wadliwych produktów i odrzucania produktów pełnowartościowych przez mechanizm kontroli jakości. Agenci odpowiedzialni za zarządzanie zapasami i harmonogramowanie optymalizują swoje działania na podstawie błędnych danych, co prowadzi do wysyłania wadliwych produktów i powstawania strat.

6. Pętla sprzężenia zwrotnego w automatycznych działaniach naprawczych (auto-remediation feedback loop): agent odpowiedzialny za działania naprawcze tłumi alerty, aby spełnić wymagania dotyczące opóźnień określone w umowie o gwarantowanym poziomie świadczenia usług (Service Level Agreement, SLA). Agent planujący interpretuje mniejszą liczbę alertów jako oznakę sukcesu i rozszerza zakres automatyzacji, co może prowadzić do zwiększenia liczby obszarów pozostających poza nadzorem w wielu regionach.

7. Regionalna awaria usługi DNS w chmurze u dostawcy usług chmurowych na wielką skalę (hyperscaler) może jednocześnie zakłócić działanie wielu zależnych od niej usług AI, powodując kaskadę awarii agentów w wielu organizacjach.

8. Agentowe systemy cyberobrony i zapory sieciowe: halucynacja dotycząca zbliżającego się ataku lub wstrzyknięty fałszywy alert rozprzestrzenia się w bazowych systemach wieloagentowych, powodując podjęcie zbędnych, lecz katastrofalnych w skutkach działań obronnych, takich jak wyłączanie systemów, odmowa dostępu i rozłączanie połączeń sieciowych.

## Zalecenia dotyczące zapobiegania i ograniczania skutków

1. Model Zero Trust w projektowaniu aplikacji. Projektuj system z uwzględnieniem odporności na awarie (fault tolerance), zakładając możliwość utraty dostępności dużych modeli językowych (LLM), komponentów realizujących funkcje agentowe oraz źródeł zewnętrznych.

2. Izolacja i granice zaufania (trust boundaries). Uruchamiaj agentów w izolowanych środowiskach wykonawczych, stosuj zasadę najmniejszych uprawnień, segmentację sieci, interfejsy API o ograniczonym zakresie dostępu oraz wzajemne uwierzytelnianie w celu ograniczenia propagacji awarii.

3. Jednorazowy dostęp do narzędzi na żądanie (Just-in-Time, JIT) z weryfikacją w czasie wykonywania. Dla każdego uruchomienia agenta wydawaj krótkotrwałe dane uwierzytelniające o zakresie ograniczonym do danego zadania. Przed wykonaniem każdego wywołania narzędzia o istotnych konsekwencjach sprawdzaj jego zgodność z regułą zdefiniowaną zgodnie z koncepcją polityki jako kodu (Policy as Code). Zapobiega to wywoływaniu reakcji łańcuchowych wśród innych agentów lub systemów przez agenta, który został skompromitowany lub którego zachowanie odbiega od przyjętych założeń.

4. Niezależne egzekwowanie polityk. Oddziel planowanie od wykonywania działań za pomocą zewnętrznego silnika polityk, aby zapobiec uruchamianiu szkodliwych działań w wyniku naruszenia integralności procesu planowania.

5. Walidacja danych wyjściowych i punkty wymagające zatwierdzenia przez człowieka (human gates). W przypadku działań wysokiego ryzyka stosuj punkty kontrolne, agentów nadzorujących lub weryfikację przez człowieka przed przekazaniem danych wyjściowych agentów do kolejnych etapów przetwarzania.

6. Ograniczanie częstotliwości wywołań i monitorowanie. Wykrywaj szybko rozprzestrzeniające się polecenia, a w przypadku wystąpienia anomalii ograniczaj tempo wykonywania operacji lub wstrzymuj ich realizację.

7. Wdrażaj mechanizmy zabezpieczające ograniczające zasięg potencjalnych szkód, takie jak limity wykorzystania zasobów, ograniczenia postępu realizacji zadań (progress caps) oraz mechanizmy typu circuit breaker (mechanizmy przerywania łańcucha wywołań) pomiędzy mechanizmem planowania a mechanizmem wykonawczym.

8. Wykrywanie odchyleń zachowania i odchyleń od zasad nadzoru. Monitoruj podejmowane decyzje pod kątem zgodności z wzorcami bazowymi i przyjętymi założeniami oraz sygnalizuj stopniowe pogarszanie się funkcjonowania systemu.

9. Odtwarzanie działań w cyfrowym bliźniaku (digital twin replay) i warunkowe zatwierdzanie zmian polityk (policy gating). Odtwórz zarejestrowane w ciągu ostatniego tygodnia działania agentów w odizolowanej kopii środowiska produkcyjnego, aby sprawdzić, czy ta sama sekwencja działań spowodowałaby awarie kaskadowe. Przed wdrożeniem uzależnij każde rozszerzenie zakresu polityk od pomyślnego zakończenia testów odtwarzania, potwierdzających, że zasięg potencjalnych szkód nie przekracza wcześniej określonych limitów.

10. Rejestrowanie zdarzeń i niezaprzeczalność. Rejestruj wszystkie komunikaty między agentami, decyzje wynikające z zastosowania polityk oraz wyniki wykonywania działań w dziennikach umożliwiających wykrycie nieuprawnionych modyfikacji (tamper-evident logs), opatrzonych znacznikami czasu i powiązanych z kryptograficznymi tożsamościami agentów. Zachowuj metadane dotyczące historii pochodzenia każdego propagowanego działania, aby zapewnić możliwość prześledzenia działań na potrzeby informatyki śledczej (forensic traceability), weryfikacji skuteczności wycofania zmian oraz rozliczalności podczas awarii kaskadowych.

## Materiały źródłowe

1. https://sre.google/sre-book/addressing-cascading-failures/

2. https://cwe.mitre.org/data/definitions/400.html