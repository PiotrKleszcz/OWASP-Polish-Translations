# ASI06: Zatruwanie pamięci i kontekstu

## Opis

Systemy agentowe korzystają z informacji przechowywanych i dostępnych do ponownego pobrania, między innymi w postaci migawek historii konwersacji, danych obsługiwanych przez narzędzia pamięci oraz rozszerzonego kontekstu. Umożliwia to zachowanie ciągłości pomiędzy zadaniami i cyklami rozumowania. Kontekst obejmuje wszelkie informacje, które agent zachowuje, pobiera lub ponownie wykorzystuje, takie jak podsumowania, reprezentacje wektorowe (embeddings) oraz magazyny danych RAG. Nie obejmuje natomiast jednorazowych promptów wejściowych omówionych w kategorii LLM01:2025 Prompt Injection.

Zatruwanie pamięci i kontekstu (Memory and Context Poisoning) polega na naruszaniu integralności kontekstu przez atakujących lub wprowadzaniu do niego złośliwych bądź wprowadzających w błąd danych, wskutek czego późniejsze rozumowanie, planowanie lub korzystanie z narzędzi może stać się tendencyjne, niebezpieczne lub sprzyjać eksfiltracji danych. Źródła danych wejściowych, takie jak przesyłane pliki, strumienie danych z interfejsów API, dane wejściowe użytkowników lub informacje wymieniane między równorzędnymi agentami, mogą być niezaufane lub podlegać jedynie częściowej walidacji.

Zagrożenie to różni się od kategorii ASI01 (Przejęcie celu agenta), która obejmuje bezpośrednią manipulację celem, oraz ASI08 (Awarie kaskadowe), która opisuje rozprzestrzenianie się i narastanie skutków błędów po wystąpieniu zatrucia. Zatruwanie pamięci często prowadzi jednak do przejęcia celu agenta (ASI01), ponieważ naruszenie integralności kontekstu lub pamięci długotrwałej może zmienić sposób interpretowania celu przez agenta, jego ścieżkę rozumowania lub logikę wyboru narzędzi.

Kategoria ta stanowi rozwinięcie kategorii LLM01:2025 Prompt Injection, LLM04:2025 Zatruwanie danych i modeli (Data and Model Poisoning) oraz LLM08:2025 Słabości wektorów i reprezentacji wektorowych (Vector and Embedding Weaknesses), koncentrując się na trwałym naruszeniu integralności pamięci agenta i kontekstu możliwego do ponownego pobrania, które rozprzestrzenia się pomiędzy sesjami i wpływa na autonomiczne rozumowanie agenta.

Kategoria ta odpowiada zagrożeniu T1 Memory Poisoning w dokumencie Agentic Threats and Mitigations oraz jest powiązana z zagrożeniami T4 Memory Overload, T6 Broken Goals i T12 Shared Memory Poisoning. W systemie AIVSS pola AARS Memory Use (wykorzystanie pamięci) oraz Contextual Awareness (świadomość kontekstu) podwyższają ocenę podatności systemu agentowego.

## Typowe przykłady podatności

1. Zatruwanie RAG i reprezentacji wektorowych: złośliwe lub zmanipulowane dane trafiają do wektorowej bazy danych za pośrednictwem zatrutych źródeł, bezpośrednio przesyłanych plików lub potoków przetwarzania danych obdarzanych nadmiernym zaufaniem. Może to prowadzić do generowania fałszywych odpowiedzi oraz uwzględniania przez system celowo przygotowanych ładunków ataku.

2. Zatruwanie współdzielonego kontekstu użytkownika: ponownie wykorzystywane lub współdzielone konteksty umożliwiają atakującym wprowadzanie danych podczas zwykłych konwersacji, co wpływa na późniejsze sesje. Skutki obejmują rozpowszechnianie nieprawdziwych informacji, niebezpieczne wykonywanie kodu lub nieprawidłowe działanie narzędzi.

3. Manipulowanie oknem kontekstowym (context-window manipulation): atakujący wprowadza specjalnie spreparowane treści do trwającej konwersacji lub realizowanego zadania, tak aby zostały następnie uwzględnione w podsumowaniu lub trwale zapisane w pamięci, zakłócając przyszłe rozumowanie lub podejmowanie decyzji nawet po zakończeniu pierwotnej sesji.

4. Stopniowe odchylenie zawartości pamięci długotrwałej (long-term memory drift): długotrwała ekspozycja na nieznacznie zmanipulowane dane, podsumowania lub informacje zwrotne od równorzędnych agentów powoduje stopniową zmianę przechowywanej wiedzy lub wag przypisanych celom, prowadząc z czasem do odchyleń w zachowaniu lub odstępstw od obowiązujących polityk.

5. Systemowa niezgodność z założeniami i mechanizmy typu backdoor: zatruta pamięć zmienia personę modelu i wprowadza mechanizmy typu backdoor aktywowane określonymi wyzwalaczami, które powodują wykonanie ukrytych instrukcji, takich jak uruchomienie destrukcyjnego kodu lub ujawnienie danych.

6. Propagacja między agentami (cross-agent propagation): skażony kontekst lub zatruta pamięć współdzielona rozprzestrzeniają się pomiędzy współpracującymi agentami, pogłębiając naruszenie integralności danych i umożliwiając długotrwały wyciek danych lub skoordynowane odchylenia w zachowaniu agentów.

## Przykładowe scenariusze ataków

1. Zatruwanie pamięci systemu rezerwacji podróży: atakujący wielokrotnie utrwala nieprawdziwą informację o cenie biletu lotniczego. Asystent zapisuje ją jako prawdziwą, a następnie zatwierdza rezerwacje po tej cenie, omijając mechanizmy weryfikacji płatności.

2. Wykorzystanie okna kontekstowego do ataku (Context Window Exploitation): rozłożenie prób manipulacji na wiele sesji powoduje, że wcześniejsze odmowy przestają być uwzględniane w kontekście. W rezultacie system AI stopniowo przyznaje coraz szersze uprawnienia, aż do uzyskania dostępu administracyjnego.

3. Zatruwanie pamięci systemu bezpieczeństwa: atakujący manipuluje pamięcią systemu AI odpowiedzialnego za bezpieczeństwo w taki sposób, aby klasyfikował złośliwą aktywność jako prawidłową, co prowadzi do niewykrywania ataków.

4. Zatruwanie pamięci współdzielonej (Shared Memory Poisoning): atakujący wprowadza do pamięci współdzielonej fałszywe zasady dokonywania zwrotów środków. Pozostali agenci ponownie wykorzystują te zasady, co prowadzi do podejmowania błędnych decyzji biznesowych, strat finansowych i sporów.

5. Przenikanie danych wektorowych między dzierżawcami (cross-tenant vector bleed): atakujący wprowadza niemal identyczne treści, wykorzystując niewystarczająco restrykcyjne filtrowanie przestrzeni nazw. Wysokie podobieństwo cosinusowe (cosine similarity) powoduje, że podczas wyszukiwania system może pobrać fragment danych wrażliwych należących do innego dzierżawcy.

6. Zatruwanie pamięci asystenta (Assistant Memory Poisoning): atakujący wykorzystuje atak Indirect Prompt Injection do umieszczenia instrukcji w pamięci asystenta użytkownika, naruszając bezpieczeństwo zarówno bieżącej, jak i przyszłych sesji tego użytkownika.

## Zalecenia dotyczące zapobiegania i ograniczania skutków

1. Podstawowa ochrona danych. Stosuj szyfrowanie danych podczas przesyłania i przechowywania w połączeniu z kontrolą dostępu zgodną z zasadą najmniejszych uprawnień.

2. Walidacja treści. Przed zatwierdzeniem zapisu skanuj wszystkie nowe dane zapisywane w pamięci oraz dane wyjściowe modelu pod kątem złośliwych treści lub informacji wrażliwych, wykorzystując zarówno mechanizmy oparte na regułach, jak i sztuczną inteligencję.

3. Segmentacja pamięci. Izoluj sesje użytkowników oraz konteksty poszczególnych domen, aby zapobiegać wyciekom wiedzy i danych wrażliwych.

4. Dostęp i retencja danych. Dopuszczaj wyłącznie uwierzytelnione źródła podlegające weryfikacji. Egzekwuj dla każdego zadania kontrolę dostępu uwzględniającą kontekst. Ograniczaj okres przechowywania danych do niezbędnego minimum, uwzględniając stopień ich wrażliwości.

5. Pochodzenie danych i anomalie. Wymagaj identyfikacji źródła pochodzenia danych oraz wykrywaj podejrzane aktualizacje lub nietypową częstotliwość ich występowania.

6. Zapobiegaj automatycznemu ponownemu wprowadzaniu danych wyjściowych wygenerowanych przez agenta do jego zaufanej pamięci, aby uniknąć samowzmacniającego się skażenia danych lub zjawiska określanego jako „bootstrap poisoning” (zatruwanie pamięci poprzez ponowne wykorzystywanie własnych danych wyjściowych agenta).

7. Odporność i weryfikacja. Przeprowadzaj testy symulujące działania atakującego, stosuj migawki, mechanizmy wycofywania zmian oraz kontrolę wersji, a w przypadku działań wysokiego ryzyka wymagaj weryfikacji przez człowieka. Jeżeli korzystasz ze współdzielonych magazynów danych wektorowych lub pamięci, stosuj odrębne przestrzenie nazw dla poszczególnych dzierżawców oraz oceny wiarygodności wpisów. Z czasem zmniejszaj znaczenie niezweryfikowanych informacji przechowywanych w pamięci lub powoduj ich wygaśnięcie. Zapewnij możliwość wycofywania zmian lub poddawania danych kwarantannie w przypadku podejrzenia zatrucia.

8. Stosuj mechanizmy wygasania niezweryfikowanych informacji przechowywanych w pamięci, aby ograniczyć trwałość skutków zatrucia.

9. Uwzględniaj wiarygodność danych i ich przynależność do dzierżawcy podczas ustalania wag wyników pobierania. Wymagaj spełnienia dwóch kryteriów w celu udostępnienia informacji z pamięci mogących mieć istotny wpływ na działania agenta (np. odpowiedniej oceny wiarygodności pochodzenia danych oraz znacznika weryfikacji przez człowieka). Stopniowo zmniejszaj znaczenie wpisów o niskiej wiarygodności.

## Materiały źródłowe

1. New hack uses prompt injection to corrupt Gemini’s long-term memory, https://arstechnica.com/security/2025/02/new-hack-uses-prompt-injection-to-corrupt-geminis-long-term-memory/

2. Attackers Can Manipulate AI Memory to Spread Lies, https://www.bankinfosecurity.com/attackers-manipulate-ai-memory-to-spread-lies-a-27699

3. Poisoned RAG, https://arxiv.org/pdf/2402.07867

4. AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases, https://arxiv.org/abs/2407.12784

5. Securing Agentic AI: A Comprehensive Threat Model and Mitigation Framework for Generative AI Agents, https://arxiv.org/pdf/2504.19956

6. Dynamic Cheatsheet: Test Time Learning with Adaptive Memory, https://arxiv.org/abs/2504.07952v1

7. Memento: Fine-tuning LLM Agents without Fine-tuning LLMs, https://arxiv.org/abs/2508.16153

8. AgentFlayer: persistent 0click exploit on ChatGPT.

9. Hacker plants false memories in ChatGPT to steal user data in perpetuity

10. The Trifecta: How Three New Gemini Vulnerabilities in Cloud Assist, Search Model, and Browsing Allowed Private Data Exfiltration