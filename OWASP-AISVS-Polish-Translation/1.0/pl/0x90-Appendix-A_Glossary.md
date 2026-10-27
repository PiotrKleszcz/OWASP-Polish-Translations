
# Dodatek A: Glosariusz

Niniejszy glosariusz definiuje najważniejsze terminy dotyczące sztucznej inteligencji (AI), uczenia maszynowego (ML) i bezpieczeństwa, używane w całym dokumencie AISVS, aby zapewnić ich jednoznaczne i spójne rozumienie.

* **Adapter** – Lekki moduł (np. LoRA, QLoRA) dodawany do wcześniej wytrenowanego modelu w celu dostosowania jego zachowania do określonego zadania bez modyfikowania oryginalnych wag.

* **Adversarial Example (Przykład adwersarialny)** – Dane wejściowe celowo przygotowane w taki sposób, aby spowodować błąd modelu AI, często przez dodanie subtelnych perturbacji niezauważalnych dla człowieka.

* **Adversarial Robustness (Odporność na ataki adwersarialne)** – Zdolność modelu do zachowania jakości działania i przeciwstawiania się próbom wprowadzenia go w błąd lub manipulowania nim za pomocą celowo przygotowanych złośliwych danych wejściowych.

* **Adversarial Training (Trenowanie adwersarialne)** – Technika trenowania polegająca na rozszerzaniu danych treningowych o przykłady adwersarialne w celu zwiększenia odporności modelu na ataki wykorzystujące perturbacje.

* **Agent** – System oprogramowania AI wykorzystujący rozumowanie, planowanie i pamięć do realizowania celów oraz wykonywania zadań w imieniu użytkowników, dysponujący pewnym stopniem autonomii w podejmowaniu decyzji, uczeniu się i dostosowywaniu swojego działania. Określany również jako Agentic AI.

* **AI BOM (AI Bill of Materials)** – Ustrukturyzowany wykaz wszystkich komponentów systemu AI, obejmujący modele, zbiory danych, wagi, hiperparametry, frameworki i licencje. Może być zgodny z formatami SPDX lub CycloneDX. W odróżnieniu od tradycyjnego SBOM obejmuje również artefakty specyficzne dla modeli, wykraczające poza zależności oprogramowania. Określany również jako AIBOM lub MBOM (Model Bill of Materials).

* **Alignment (Zgodność z założeniami)** – Stopień, w jakim zachowanie modelu i generowane przez niego dane wyjściowe odpowiadają intencjom i wartościom ludzi oraz wymaganiom bezpieczeństwa. Zgodność z założeniami jest kształtowana podczas trenowania za pomocą technik takich jak RLHF i Constitutional AI. Ataki adwersarialne, w tym jailbreak, mają na celu naruszenie tej zgodności.

* **AppArmor** – Moduł bezpieczeństwa jądra Linux ograniczający możliwości programów za pomocą profili bezpieczeństwa przypisanych do poszczególnych programów. Wykorzystywany do izolowania obciążeń AI w środowiskach sandbox.

* **Attention Map (Mapa uwagi)** – Wizualizacja wskazująca, na które części danych wejściowych model oparty na architekturze transformera kieruje uwagę podczas generowania danych wyjściowych. Wykorzystywana jako narzędzie interpretacji działania modelu.

* **Attribute-Based Access Control (ABAC) (Kontrola dostępu oparta na atrybutach)** – Model kontroli dostępu, w którym decyzje autoryzacyjne są podejmowane na podstawie atrybutów użytkownika, zasobu, działania i środowiska, ocenianych podczas wykonywania zapytania.

* **Backdoor Attack (Atak z wykorzystaniem ukrytego mechanizmu dostępu)** – Rodzaj ataku polegającego na zatruwaniu danych, podczas którego model jest trenowany tak, aby reagował w określony sposób na konkretne wyzwalacze, a w pozostałych przypadkach zachowywał się normalnie.

* **Bias (Stronniczość)** – Systematyczne błędy w danych wyjściowych modeli AI, które mogą prowadzić do niesprawiedliwych lub dyskryminujących rezultatów wobec określonych grup albo w określonych kontekstach.

* **Bias Exploitation (Wykorzystywanie stronniczości)** – Technika ataku wykorzystująca znane uprzedzenia lub stronniczość modeli AI w celu manipulowania ich danymi wyjściowymi lub rezultatami działania.

* **Blue-Green Deployment** – Strategia wdrażania wykorzystująca dwa identyczne środowiska produkcyjne (niebieskie i zielone), umożliwiająca natychmiastowe przywrócenie poprzedniej wersji przez przełączenie ruchu między środowiskami.

* **Byzantine Fault Tolerance (Odporność na błędy bizantyjskie)** – Zdolność systemu rozproszonego do osiągania konsensusu i zachowania prawidłowego działania nawet wtedy, gdy niektóre węzły ulegają awarii lub działają złośliwie.

* **Canary Deployment** – Strategia wdrażania polegająca na stopniowym kierowaniu niewielkiej części ruchu do nowej wersji modelu w celu wykrycia problemów przed pełnym wdrożeniem.

* **Cedar** – Otwarty język definiowania polityk oraz silnik ich oceny, opracowany pierwotnie przez Amazon. Wykorzystywany do implementowania szczegółowej kontroli uprawnień, w tym ABAC, w systemach AI.

* **Certified Robustness (Certyfikowana odporność)** – Formalna gwarancja matematyczna, że predykcja modelu nie zmieni się w określonych granicach perturbacji danych wejściowych, weryfikowana za pomocą technik takich jak interval-bound propagation.

* **Chain of Thought** – Technika usprawniania rozumowania modeli językowych przez generowanie pośrednich etapów rozumowania przed utworzeniem odpowiedzi końcowej.

* **CI/CD (Continuous Integration / Continuous Deployment)** – Praktyka inżynierii oprogramowania automatyzująca budowanie, testowanie i wdrażanie zmian kodu, wykorzystywana w systemach AI do wdrażania modeli i potoków przetwarzania.

* **Circuit Breaker** – Mechanizm automatycznie zatrzymujący działanie systemu AI po przekroczeniu określonych progów ryzyka, na przykład w przypadku niekontrolowanych pętli agentów lub wyczerpania budżetu wykonania.

* **CMP (Consent Management Platform)** – System monitorujący preferencje użytkowników dotyczące zgody, w tym status wyrażenia zgody, jej cel i okres przechowywania danych, oraz egzekwujący decyzje dotyczące zgody w potokach przetwarzania danych.

* **Concept Drift (Dryf pojęciowy)** – Zmiana statystycznej zależności między danymi wejściowymi a wyjściowymi modelu w czasie, powodująca spadek dokładności predykcji, nawet jeżeli rozkłady danych wejściowych pozostają stabilne.

* **Confidential Computing (Przetwarzanie poufne)** – Podejście do bezpieczeństwa chroniące dane podczas ich przetwarzania przez wykonywanie obliczeń w zaufanych środowiskach wykonawczych zabezpieczonych sprzętowo. Zapewnia szyfrowanie i izolację kodu oraz danych od systemu gospodarza.

* **Confidential Inference (Poufne wnioskowanie)** – Usługa wnioskowania uruchamiająca modele AI w zaufanym środowisku wykonawczym (TEE), zapewniająca szyfrowanie, zabezpieczenie i ochronę wag modelu oraz danych wykorzystywanych podczas wnioskowania przed nieautoryzowanym dostępem lub manipulacją.

* **Constitutional AI** – Podejście do trenowania, w którym model kieruje się zestawem spisanych zasad („konstytucją”) i jest trenowany do krytycznej oceny oraz korygowania własnych odpowiedzi pod kątem zgodności z politykami. Wykorzystuje mechanizm samooceny jako alternatywę lub uzupełnienie informacji zwrotnych od ludzi. Zobacz także: RLHF.

* **Context Window (Okno kontekstowe)** – Maksymalna ilość tekstu, mierzona w tokenach, którą model językowy może przetworzyć podczas pojedynczego wywołania wnioskowania. Obejmuje polecenie systemowe, historię konwersacji, pobrane dokumenty i dane wyjściowe narzędzi. Okno kontekstowe określa informacje dostępne dla modelu podczas wnioskowania i stanowi ograniczony zasób, który może zostać wyczerpany lub poddany manipulacji za pomocą adwersarialnych danych wejściowych.

* **Counterfactual Explanation (Wyjaśnienie kontrfaktyczne)** – Technika interpretacji działania modelu polegająca na wyjaśnieniu podjętej decyzji przez wskazanie minimalnych zmian cech danych wejściowych, które spowodowałyby zmianę wyniku predykcji.

* **Covert Channel (Ukryty kanał komunikacji)** – Niezamierzona ścieżka komunikacyjna, którą można wykorzystać do przesyłania informacji z naruszeniem polityki bezpieczeństwa, na przykład przez wzorce czasowe lub wykorzystanie zasobów we współdzielonej infrastrukturze AI.

* **CycloneDX** – Otwarty standard wykazów komponentów oprogramowania i systemów AI, umożliwiający ewidencjonowanie komponentów, śledzenie podatności oraz weryfikację zgodności z wymaganiami licencyjnymi.

* **DAG (Directed Acyclic Graph)** – Struktura grafowa zawierająca krawędzie skierowane i pozbawiona cykli, wykorzystywana w systemach AI do przedstawiania ścieżek decyzyjnych agentów, przebiegów rozumowania oraz zależności między etapami przepływu pracy.

* **Data Augmentation (Augmentacja danych)** – Technika tworzenia zmodyfikowanych kopii danych treningowych, na przykład przez obrót, dodawanie szumu lub parafrazowanie, w celu zwiększenia różnorodności zbioru danych i poprawy odporności modelu.

* **Data Drift (Dryf danych)** – Zmiana rozkładu statystycznego danych wejściowych modelu w czasie względem danych, na których model był trenowany, mogąca powodować pogorszenie jakości predykcji.

* **Data Leakage (Wyciek danych)** – Niezamierzone ujawnienie informacji wrażliwych przez dane wyjściowe lub zachowanie modelu AI.

* **Data Lineage (Śledzenie pochodzenia i przekształceń danych)** – Udokumentowany łańcuch pochodzenia, przekształceń i przepływu danych w całym cyklu życia systemu AI, od ich gromadzenia, przez przetwarzanie wstępne, trenowanie, dostrajanie i tworzenie osadzeń, aż po wnioskowanie. Zapisy te obejmują tożsamość źródła, operacje przekształcania, znaczniki czasu i podmioty odpowiedzialne, umożliwiając audyt oraz usuwanie danych, których pochodzenia nie można zweryfikować.

* **Data Minimization (Minimalizacja danych)** – Zasada gromadzenia, przetwarzania i przechowywania wyłącznie minimalnej ilości danych niezbędnej do realizacji określonego i udokumentowanego celu. W systemach AI obejmuje również dobór danych treningowych, inżynierię cech, konstruowanie okna kontekstowego, dołączanie pobranych fragmentów danych oraz polityki przechowywania pamięci i osadzeń.

* **Data Poisoning (Zatruwanie danych)** – Celowe uszkadzanie lub modyfikowanie danych treningowych w celu naruszenia integralności modelu, często przez wprowadzenie ukrytych mechanizmów dostępu lub pogorszenie jakości jego działania.

* **Defense-in-Depth (Obrona w głąb)** – Strategia bezpieczeństwa polegająca na stosowaniu wielu niezależnych warstw zabezpieczeń, tak aby awaria lub obejście jednej z nich nie pozbawiały systemu ochrony zapewnianej przez pozostałe warstwy.

* **Defensive Distillation (Destylacja obronna)** – Technika trenowania, w której model uczy się na podstawie miękkich rozkładów prawdopodobieństwa generowanych przez inny model, aby wygładzić granice decyzyjne i zmniejszyć podatność na perturbacje adwersarialne.

* **Differential Privacy (Prywatność różnicowa)** – Matematycznie rygorystyczne podejście do udostępniania informacji statystycznych o zbiorach danych przy jednoczesnej ochronie prywatności poszczególnych osób, określane za pomocą budżetu prywatności epsilon (ε).

* **DoS (Denial of Service)** – Atak mający na celu uniemożliwienie korzystania z systemu przez przeciążenie go żądaniami lub wyczerpanie jego zasobów.

* **Downgrade (response) (Ograniczenie zakresu odpowiedzi)** – Zwrócenie odpowiedzi modelu o mniejszej szczegółowości, niższym stopniu personalizacji lub w inny sposób ograniczonym zakresie, gdy pełne przetwarzanie przekraczałoby granice autoryzacji lub zgody. Przykłady obejmują odfiltrowanie fragmentów danych pobranych od osób, które nie wyraziły zgody, pominięcie spersonalizowanych pól lub zwrócenie ogólnej odpowiedzi zamiast odpowiedzi w istotnym stopniu wykorzystującej dane objęte ograniczeniami. Odmowa udzielenia odpowiedzi zawsze stanowi dopuszczalną formę ograniczenia jej zakresu. Akceptowalne sposoby ograniczania odpowiedzi powinny być udokumentowane dla każdej ścieżki wnioskowania.

* **DPIA (Data Protection Impact Assessment)** – Formalna ocena wymagana przez przepisy takie jak RODO, służąca identyfikowaniu i ograniczaniu zagrożeń dla danych osobowych przed rozpoczęciem ich przetwarzania.

* **DPoP (Demonstrating Proof-of-Possession)** – Mechanizm OAuth 2.0 (RFC 9449) wiążący token dostępu z kluczem kryptograficznym posiadanym przez klienta, dzięki czemu skradzionego tokenu nie może ponownie wykorzystać inny podmiot. Stosowany wraz z mTLS lub zamiast niego do kryptograficznego powiązania tokenów z posiadaczem klucza w komunikacji między klientami a serwerami MCP. Zobacz także: Sender-Constrained Token, mTLS.

* **DP-SGD (Differentially Private Stochastic Gradient Descent)** – Algorytm trenowania dodający odpowiednio skalibrowany szum do aktualizacji gradientów podczas trenowania modelu w celu zapewnienia formalnych gwarancji prywatności różnicowej.

* **DRTM (Dynamic Root of Trust for Measurement)** – Mechanizm sprzętowy ustanawiający zaufany punkt początkowy wykonywania podczas działania systemu, umożliwiający weryfikację integralności obciążeń realizowanych przez akceleratory AI.

* **Embedding Inversion** – Technika ataku polegająca na odtwarzaniu przybliżonej treści w postaci tekstu jawnego na podstawie osadzeń wektorowych, potencjalnie ujawniająca informacje wrażliwe, które uznawano za chronione dzięki przekształceniu ich w osadzenia. Powiązane: MITRE ATLAS AML.T0024.001. Zobacz także: Model Inversion.

* **Embeddings (Osadzenia)** – Gęste reprezentacje wektorowe danych (tekstu, obrazów itp.), odwzorowujące ich znaczenie semantyczne w przestrzeni wielowymiarowej.

* **Excessive Agency** – Klasa podatności, w której agentowi AI przyznano większe możliwości, uprawnienia lub autonomię, niż wymaga tego realizowane zadanie, przez co nawet nieszkodliwe lub zmanipulowane zachowanie może powodować nieproporcjonalnie duże szkody. Ryzyko ogranicza się przez stosowanie zasady najmniejszych uprawnień, narzędzi o ograniczonym zakresie dostępu oraz zatwierdzania działań o dużym wpływie przez człowieka (human-in-the-loop).

* **Exfiltration (Eksfiltracja danych)** – Nieautoryzowane przesyłanie danych poza system lub granicę zaufania. W systemach AI eksfiltracja może następować przez dane wyjściowe modelu, ukryte kanały komunikacji w generowanych treściach, skutki uboczne działania narzędzi oraz wycieki informacji z pamięci lub osadzeń.

* **Explainability (Wyjaśnialność)** – Zdolność systemu AI do przedstawiania zrozumiałych dla człowieka uzasadnień swoich decyzji i predykcji za pomocą technik takich jak SHAP, LIME, mapy uwagi i wyjaśnienia kontrfaktyczne. Określana również jako Explainable AI (XAI).

* **Fail-Closed / Fail-Open** – Fail-closed oznacza zachowanie systemu, który w przypadku błędu lub awarii komponentu domyślnie przechodzi do bezpiecznego stanu, blokując dalsze działanie i zapobiegając niekontrolowanym operacjom. Fail-open oznacza zachowanie odwrotne: w przypadku awarii system kontynuuje działanie bez ograniczeń. AISVS wymaga, aby komponenty AI odpowiedzialne za bezpieczeństwo lub autoryzację działały zgodnie z zasadą fail-closed.

* **Feature Attribution (Przypisywanie istotności cechom)** – Metoda interpretacji działania modelu polegająca na przypisywaniu poszczególnym cechom danych wejściowych wartości określających ich wpływ na konkretną predykcję modelu.

* **Federated Learning (Uczenie federacyjne)** – Podejście do uczenia maszynowego, w którym modele są trenowane na wielu zdecentralizowanych urządzeniach przechowujących lokalne próbki danych, bez konieczności wymiany samych danych między urządzeniami.

* **Fine-tuning (Dostrajanie modelu)** – Proces kontynuowania trenowania wcześniej wytrenowanego modelu na mniejszym zbiorze danych właściwym dla określonego zadania w celu dostosowania modelu do konkretnego zastosowania.

* **FIPS 140-3** – Standard administracji rządowej Stanów Zjednoczonych określający wymagania bezpieczeństwa dotyczące modułów kryptograficznych. Poziom 3 wymaga odporności na fizyczną manipulację oraz uwierzytelniania opartego na tożsamości.

* **Guardrails (Mechanizmy zabezpieczające)** – Ograniczenia wdrażane w celu zapobiegania generowaniu przez systemy AI szkodliwych, stronniczych lub w inny sposób niepożądanych danych wyjściowych.

* **Hallucination (Halucynacja)** – Zjawisko polegające na generowaniu przez model AI nieprawidłowych lub wprowadzających w błąd informacji, które nie znajdują potwierdzenia w danych treningowych, pobranym kontekście ani rzeczywistości.

* **Homoglyph (Homoglif)** – Znak wizualnie podobny do innego znaku pochodzącego z odmiennego systemu pisma lub kodowania (np. cyrylickie „а” i łacińskie „a”), wykorzystywany w atakach do omijania walidacji danych wejściowych opartej na analizie tekstu.

* **HSM (Hardware Security Module)** – Dedykowane urządzenie fizyczne zarządzające kluczami kryptograficznymi, przetwarzające je i przechowujące w środowisku odpornym na manipulację.

* **Human-in-the-Loop (HITL)** – Rozwiązania systemowe zaprojektowane tak, aby wymagały nadzoru, weryfikacji lub interwencji człowieka w kluczowych punktach podejmowania decyzji.

* **Indirect Prompt Injection** – Atak prompt injection (wstrzykiwanie poleceń), w którym złośliwe instrukcje nie są przekazywane bezpośrednio przez użytkownika, lecz umieszczane w zewnętrznych treściach przetwarzanych później przez model, takich jak pobrany dokument, strona internetowa, wiadomość e-mail lub dane wyjściowe narzędzia. Ponieważ agent traktuje te treści jako zaufany kontekst, wstrzyknięte instrukcje mogą przejąć kontrolę nad jego zachowaniem. Zobacz także: Prompt Injection.

* **Inference (Wnioskowanie)** – Proces przetwarzania nowych danych wejściowych przez wytrenowany model w celu wygenerowania danych wyjściowych, odmienny od procesu trenowania. Podczas wnioskowania polecenie systemowe, dane wejściowe użytkownika, pobrany kontekst i dane wyjściowe narzędzi są łączone oraz przetwarzane. Jest to etap, na którym stosuje się wiele zabezpieczeń działających w środowisku wykonawczym.

* **Infrastructure as Code (IaC)** – Zarządzanie infrastrukturą i jej udostępnianie za pomocą kodu zamiast ręcznie wykonywanych operacji, umożliwiające automatyczne skanowanie bezpieczeństwa i spójne wdrożenia.

* **Interval-Bound Propagation** – Technika formalnej weryfikacji polegająca na propagowaniu ograniczeń wartości przez kolejne warstwy sieci neuronowej w celu certyfikowania odporności predykcji modelu w określonych zakresach perturbacji danych wejściowych.

* **Jailbreak** – Techniki wykorzystywane do obchodzenia mechanizmów zabezpieczających systemy AI, zwłaszcza duże modele językowe, w celu uzyskania treści, których generowanie jest zabronione.

* **JIT (Just-in-Time) Privileged Access (Uprzywilejowany dostęp przyznawany na żądanie)** – Praktyka bezpieczeństwa polegająca na przyznawaniu podwyższonych uprawnień wyłącznie na krótki, określony czas, gdy są potrzebne do wykonania konkretnego zadania, oraz automatycznym odbieraniu ich po zakończeniu tego okresu. Ogranicza ryzyko wynikające z utrzymywania stale przyznanych uprawnień.

* **JWT (JSON Web Token)** – Kompaktowy, samodzielny format tokenu służący do bezpiecznego przekazywania między podmiotami oświadczeń dotyczących tożsamości i autoryzacji, podpisywanych cyfrowo w celu zapewnienia integralności.

* **k-anonymity (k-anonimowość)** – Właściwość ochrony prywatności, zgodnie z którą każdy rekord w zbiorze danych jest nierozróżnialny od co najmniej k−1 innych rekordów pod względem określonych atrybutów identyfikujących.

* **Kill-Switch (Mechanizm awaryjnego zatrzymania)** – Mechanizm umożliwiający natychmiastowe zatrzymanie wnioskowania modelu AI, wykonywania działań przez agentów lub generowania danych wyjściowych na polecenie bądź w odpowiedzi na zdarzenie związane z bezpieczeństwem. Polecenia awaryjnego zatrzymania autonomicznych agentów muszą być przekazywane kanałem, do którego środowisko wykonawcze agenta nie ma dostępu i którego nie może zablokować, aby przejęty agent nie mógł uniemożliwić własnego zatrzymania.

* **KMS (Key Management Service)** – Usługa zarządzana służąca do tworzenia, przechowywania i rotowania kluczy kryptograficznych oraz kontrolowania dostępu do nich. Klucze te są wykorzystywane do ochrony danych i artefaktów.

* **Labeling (Etykietowanie danych)** – Proces przypisywania rekordom lub polom danych treningowych etykiet klasyfikacyjnych, anotacji albo wartości referencyjnych (ground truth), realizowany przez osoby wykonujące anotację, systemy automatyczne lub z wykorzystaniem obu tych metod. Etykietowanie obejmuje cały potok anotacji, w tym śledzenie tożsamości osób wykonujących anotację, weryfikację integralności etykiet oraz gromadzenie danych o preferencjach na potrzeby RLHF.

* **l-diversity (l-różnorodność)** – Właściwość ochrony prywatności rozszerzająca k-anonimowość, zgodnie z którą każda klasa równoważności musi zawierać co najmniej l różnych wartości atrybutów wrażliwych, co zapobiega ujawnianiu tych atrybutów.

* **Least Privilege (Zasada najmniejszych uprawnień)** – Zasada bezpieczeństwa polegająca na przyznawaniu użytkownikom i procesom wyłącznie minimalnych uprawnień niezbędnych do wykonywania ich zadań.

* **LIME (Local Interpretable Model-agnostic Explanations)** – Technika wyjaśniania predykcji dowolnego klasyfikatora uczenia maszynowego przez lokalne przybliżanie jego działania za pomocą modelu umożliwiającego interpretację.

* **Linkage Attack** – Atak polegający na łączeniu quasi-identyfikatorów pochodzących z wielu zbiorów danych w celu ponownej identyfikacji osób, których dane miały być zanonimizowane.

* **LLM (Large Language Model)** – Sieć neuronowa, zwykle oparta na architekturze transformera, trenowana na dużych korpusach tekstowych w celu przewidywania i generowania języka. Stanowi podstawowy rodzaj modelu wykorzystywanego w większości aplikacji generatywnej AI, asystentów i agentów.

* **Machine Unlearning (Eliminowanie wpływu danych treningowych na model)** – Techniki służące do eliminowania wpływu określonych danych treningowych na wytrenowany model, wspierające realizację żądań usunięcia danych osób, których dane dotyczą, oraz zapewnienie zgodności z wymaganiami regulacyjnymi.

* **Many-Shot Jailbreaking** – Technika ataku polegająca na umieszczeniu w oknie kontekstowym dużej liczby sfabrykowanych par wypowiedzi użytkownika i modelu w celu zmiany pozornego wzorca zachowania modelu oraz obejścia jego mechanizmów zabezpieczających przez nagromadzenie przykładów w kontekście.

* **MCP (Model Context Protocol)** – Protokół umożliwiający modelom i agentom AI dostęp do zewnętrznych narzędzi, źródeł danych i zasobów przez wymianę ustrukturyzowanych żądań i odpowiedzi o określonych typach, z wykorzystaniem zdefiniowanego mechanizmu transportowego.

* **Membership Inference Attack** – Atak mający na celu ustalenie, czy określony punkt danych został wykorzystany podczas trenowania modelu uczenia maszynowego.

* **MIG (Multi-Instance GPU)** – Technologia NVIDIA umożliwiająca podział pojedynczego GPU na wiele odizolowanych instancji, z których każda dysponuje przydzieloną pamięcią i zasobami obliczeniowymi, przeznaczonych do bezpiecznej obsługi obciążeń w środowiskach wielodzierżawczych.

* **MITRE ATLAS** – Adversarial Threat Landscape for Artificial-Intelligence Systems; baza wiedzy o taktykach i technikach ataków adwersarialnych wymierzonych w systemy AI.

* **Model Card (Karta modelu)** – Dokument przedstawiający w ustandaryzowany sposób informacje o jakości działania modelu AI, jego ograniczeniach, zamierzonych zastosowaniach oraz aspektach etycznych, służący zwiększaniu przejrzystości i wspieraniu odpowiedzialnego rozwoju AI.

* **Model Extraction (Ekstrakcja modelu)** – Atak, w którym przeciwnik wielokrotnie wysyła zapytania do modelu docelowego, aby bez upoważnienia utworzyć jego kopię o podobnych właściwościach funkcjonalnych. Określany również jako model stealing lub model theft.

* **Model Inversion** – Atak polegający na próbie odtworzenia danych treningowych przez analizę danych wyjściowych modelu.

* **Model Lifecycle Management (Zarządzanie cyklem życia modelu)** – Proces nadzorowania wszystkich etapów istnienia modelu AI, obejmujących projektowanie, rozwój, wdrażanie, monitorowanie, utrzymanie oraz ostateczne wycofanie z eksploatacji.

* **Model Poisoning (Zatruwanie modelu)** – Wprowadzanie podatności lub ukrytych mechanizmów dostępu (backdoor) bezpośrednio do modelu podczas procesu trenowania.

* **mTLS (Mutual TLS)** – Konfiguracja protokołu TLS, w której zarówno klient, jak i serwer wzajemnie uwierzytelniają się za pomocą certyfikatów, zapewniając dwustronną weryfikację tożsamości podczas komunikacji między usługami.

* **Multi-agent System (System wieloagentowy)** – System składający się z wielu współpracujących lub wchodzących ze sobą w interakcje agentów AI, z których każdy może mieć inne możliwości i cele.

* **NFC (Normal Form Composed)** – Forma normalizacji Unicode polegająca na rozkładaniu znaków, a następnie ich ponownym składaniu do reprezentacji kanonicznej, stosowana w celu zapobiegania atakom polegającym na obchodzeniu zabezpieczeń za pomocą kodowania znaków.

* **Non-repudiation (Niezaprzeczalność)** – Właściwość bezpieczeństwa zapewniająca, że podmiot nie może wiarygodnie zaprzeczyć wykonaniu określonego działania. W systemach AI jest osiągana przez kryptograficzne podpisywanie działań agentów i wpisów dzienników audytowych, umożliwiające przypisywanie decyzji konkretnym podmiotom bezpieczeństwa.

* **NVLink** – Technologia połączeń o wysokiej przepustowości, umożliwiająca komunikację między procesorami GPU. W środowiskach AI obsługujących wielu dzierżawców wymaga stosowania uwierzytelniania i szyfrowania.

* **OAuth 2.1** – Framework autoryzacji łączący najlepsze praktyki OAuth 2.0 w jednej specyfikacji, stosowany w AISVS jako wymagany mechanizm uwierzytelniania klientów i serwerów MCP.

* **OIDC (OpenID Connect)** – Warstwa zarządzania tożsamością oparta na OAuth 2.0, umożliwiająca klientom weryfikowanie tożsamości użytkownika na podstawie uwierzytelnienia przeprowadzonego przez serwer autoryzacji.

* **OPA (Open Policy Agent)** – Otwarty silnik polityk ogólnego przeznaczenia, oceniający polityki autoryzacji i kontroli dopuszczania zapisane w języku Rego. Umożliwia jednolite egzekwowanie polityk w aplikacjach, interfejsach API i infrastrukturze.

* **PDP (Policy Decision Point)** – Komponent architektury egzekwowania polityk, który ocenia żądania autoryzacji względem zdefiniowanych polityk i zwraca decyzję o zezwoleniu na dostęp lub jego odmowie. W systemach agentowej AI komponent PDP jest odizolowany od środowiska wykonawczego agenta, aby przejęty agent nie mógł wpływać na decyzje dotyczące własnych uprawnień.

* **PII (Personally Identifiable Information)** – Wszelkie informacje umożliwiające identyfikację konkretnej osoby, skontaktowanie się z nią lub ustalenie jej lokalizacji, samodzielnie albo w połączeniu z innymi danymi.

* **Policy-as-Code (Polityki jako kod)** – Praktyka definiowania polityk bezpieczeństwa i zgodności z wymaganiami w postaci kodu czytelnego maszynowo, który może być wersjonowany, testowany i automatycznie egzekwowany w potokach CI/CD.

* **Privacy-Preserving Machine Learning (PPML) (Uczenie maszynowe z ochroną prywatności)** – Techniki i metody trenowania oraz wdrażania modeli uczenia maszynowego przy jednoczesnej ochronie prywatności danych treningowych.

* **Prompt Injection** – Atak polegający na umieszczaniu złośliwych instrukcji w danych wejściowych w celu wymuszenia na modelu zachowania niezgodnego z jego zamierzonym działaniem.

* **Prompt Template (Szablon polecenia)** – Ustrukturyzowany wzorzec tekstowy służący do tworzenia poleceń przekazywanych modelowi AI, zawierający stałe instrukcje, zmienne pola przeznaczone na dane wejściowe użytkownika oraz dyrektywy formatowania. Szablony poleceń są artefaktami konfiguracyjnymi charakterystycznymi dla AI i wymagają wersjonowania, ochrony integralności oraz mechanizmów kontroli dostępu równoważnych stosowanym do kodu źródłowego.

* **Quantization (Kwantyzacja)** – Technika kompresji stosowana po wytrenowaniu modelu, polegająca na zmniejszaniu precyzji reprezentacji wag modelu (np. z 32-bitowej do 8-bitowej lub 4-bitowej reprezentacji całkowitoliczbowej) w celu ograniczenia wykorzystania pamięci i opóźnień wnioskowania. Kwantyzacja może zmienić zachowanie modelu, dlatego po jej zastosowaniu konieczna jest ponowna ocena właściwości modelu związanych z bezpieczeństwem i odpornością.

* **RAG (Retrieval-Augmented Generation)** – Technika rozszerzająca możliwości dużych modeli językowych przez pobieranie odpowiednich informacji z zewnętrznych źródeł wiedzy przed wygenerowaniem odpowiedzi.

* **RBAC (Role-Based Access Control)** – Model kontroli dostępu, w którym uprawnienia są przypisywane rolom, a nie bezpośrednio poszczególnym użytkownikom. Użytkownicy uzyskują dostęp przez przypisanie im odpowiednich ról.

* **Red-Teaming** – Praktyka aktywnego testowania systemów AI przez symulowanie ataków adwersarialnych w celu identyfikowania podatności.

* **Re-identification Risk (Ryzyko ponownej identyfikacji)** – Prawdopodobieństwo zidentyfikowania konkretnej osoby na podstawie zbioru danych uznawanego za zanonimizowany, oceniane względem zdefiniowanych progów.

* **Remote Attestation (Zdalna atestacja)** – Mechanizm umożliwiający zaufanemu środowisku wykonawczemu przedstawienie zdalnemu podmiotowi kryptograficznego dowodu, że określony kod działa w autentycznym, niezmodyfikowanym środowisku TEE.

* **Reward Model (Model nagrody)** – Model uczenia maszynowego trenowany w celu przewidywania ocen preferencji ludzi dotyczących danych wyjściowych AI, wykorzystywany jako zastępczy sygnał nagrody w potokach trenowania RLHF. Ponieważ modele nagrody są artefaktami uczenia maszynowego, mogą być celem ataków polegających na zatruwaniu danych, które mogą naruszyć proces trenowania modelu w celu zapewnienia zgodności jego zachowania z założeniami.

* **RLHF (Reinforcement Learning from Human Feedback)** – Technika trenowania, w której model jest dostrajany na podstawie ludzkich ocen preferencji wykorzystywanych jako sygnał nagrody, aby zwiększyć zgodność zachowania modelu z ludzkimi wartościami i wymaganiami bezpieczeństwa.

* **SAML (Security Assertion Markup Language)** – Standard oparty na XML, służący do wymiany danych dotyczących uwierzytelniania i autoryzacji między dostawcami tożsamości a dostawcami usług.

* **Sandboxing (Izolowanie w środowisku sandbox)** – Technika izolacji ograniczająca proces lub komponent do kontrolowanego środowiska z ograniczonym dostępem do systemu plików, możliwością nawiązywania wychodzących połączeń sieciowych i uprawnieniami do wykonywania wywołań systemowych. W systemach AI sandboxing służy do izolowania wykonywania narzędzi i wtyczek, obciążeń AI oraz wnioskowania modeli dostarczanych przez podmioty trzecie, aby zapobiegać nieautoryzowanemu dostępowi do systemu gospodarza lub przenikaniu danych i operacji między dzierżawcami.

* **SBOM (Software Bill of Materials)** – Formalny wykaz zawierający szczegółowe informacje o komponentach oprogramowania wykorzystanych do budowy aplikacji oraz ich powiązaniach w łańcuchu dostaw. Zobacz także: AI BOM — w odniesieniu do artefaktów charakterystycznych dla modeli.

* **Scanned (Poddany skanowaniu bezpieczeństwa)** – Poddany zautomatyzowanej analizie bezpieczeństwa za pomocą narzędzia zintegrowanego z potokiem przetwarzania lub kontrolowanym procesem, w odróżnieniu od kontroli doraźnej bądź ręcznej.

* **SCVS (Software Component Verification Standard)** – Standard OWASP służący do weryfikowania właściwości bezpieczeństwa komponentów oprogramowania. AISVS odwołuje się do niego w zakresie zabezpieczeń integralności łańcucha dostaw mających zastosowanie do frameworków AI, bibliotek i zależności modeli.

* **seccomp (Secure Computing Mode)** – Mechanizm jądra Linux ograniczający wywołania systemowe, które może wykonywać proces. Służy do izolowania obciążeń AI w środowiskach sandbox i zmniejszania powierzchni ataku.

* **Secure Boot** – Mechanizm bezpieczeństwa oprogramowania układowego, który przed wykonaniem weryfikuje podpis kryptograficzny każdego komponentu łańcucha rozruchowego, zapobiegając uruchomieniu nieautoryzowanego lub zmodyfikowanego oprogramowania.

* **Secure Multi-Party Computation (SMPC) (Bezpieczne obliczenia wielostronne)** – Technika kryptograficzna umożliwiająca wielu podmiotom wspólne obliczanie funkcji na podstawie ich prywatnych danych wejściowych bez ujawniania tych danych pozostałym podmiotom.

* **SELinux (Security-Enhanced Linux)** – Moduł bezpieczeństwa jądra Linux zapewniający obowiązkową kontrolę dostępu za pomocą polityk bezpieczeństwa, wykorzystywany do egzekwowania szczegółowej izolacji procesów obsługujących obciążenia AI.

* **Sender-Constrained Token (Token kryptograficznie powiązany z nadawcą)** – Token dostępu powiązany kryptograficznie z uprawnionym klientem, dzięki czemu w razie kradzieży nie może zostać wykorzystany przez inny podmiot. Powiązanie jest realizowane za pomocą mechanizmów takich jak mTLS lub DPoP. AISVS wymaga stosowania takich tokenów w komunikacji między klientami a serwerami MCP. Zobacz także: DPoP, mTLS.

* **Sensitive Fields (Pola zawierające informacje wrażliwe)** – Poszczególne atrybuty danych, kolumny lub elementy rekordów w zbiorze danych zawierające informacje osobowe, regulowane lub chronione w inny sposób (np. imiona i nazwiska, identyfikatory, dane dotyczące zdrowia, dane finansowe lub biometryczne). Pola te wymagają stosowania kontroli dostępu, minimalizacji danych, maskowania lub szyfrowania. W systemach AI identyfikowanie pól zawierających informacje wrażliwe jest wymagane przed wykorzystaniem danych do trenowania, tworzenia osadzeń lub wnioskowania, aby zapobiegać niezamierzonym wyciekom informacji lub ich zapamiętywaniu przez model.

* **Shadow Deployment (Wdrożenie równoległe bez udostępniania odpowiedzi)** – Model wdrażania, w którym nowa wersja modelu otrzymuje kopię rzeczywistego ruchu produkcyjnego równolegle z aktualną wersją, ale nie przekazuje swoich odpowiedzi użytkownikom końcowym. Umożliwia to porównanie zachowania modeli i weryfikację bezpieczeństwa przed udostępnieniem nowej wersji użytkownikom.

* **Shadow Model (Model pomocniczy naśladujący model docelowy)** – Model trenowany przez atakującego w celu naśladowania zachowania modelu docelowego. Jest wykorzystywany w atakach polegających na ustalaniu przynależności danych do zbioru treningowego oraz jako punkt odniesienia przy ocenie skuteczności eliminowania wpływu danych treningowych na model (machine unlearning).

* **SHAP (SHapley Additive exPlanations)** – Metoda oparta na teorii gier, służąca do wyjaśniania danych wyjściowych dowolnego modelu uczenia maszynowego przez obliczanie wkładu poszczególnych cech w predykcję.

* **Side-Channel Attack (Atak kanałem bocznym)** – Atak polegający na pozyskiwaniu informacji z systemu przez pośrednią obserwację jego właściwości fizycznych, takich jak czas wykonywania operacji, pobór energii, emisja elektromagnetyczna lub zachowanie pamięci podręcznej, zamiast wykorzystywania podatności oprogramowania.

* **SIEM (Security Information and Event Management)** – Platforma gromadząca, korelująca i analizująca dane o zdarzeniach bezpieczeństwa z wielu źródeł w celu wykrywania zagrożeń, wspierania reagowania na incydenty oraz spełniania wymagań dotyczących zgodności.

* **SLSA (Supply-chain Levels for Software Artifacts)** – Framework bezpieczeństwa definiujący kolejne poziomy gwarancji integralności łańcucha dostaw, od podstawowej dokumentacji procesu budowania po w pełni odtwarzalne i odizolowane procesy budowania z uwierzytelnionymi informacjami o pochodzeniu artefaktów. AISVS odwołuje się do SLSA w zakresie zabezpieczeń łańcucha dostaw modeli AI i powiązanych artefaktów.

* **SOC (Security Operations Center)** – Zespół lub jednostka organizacyjna odpowiedzialna za monitorowanie, wykrywanie, analizowanie i obsługę incydentów bezpieczeństwa. W AISVS zespoły SOC wykorzystują dzienniki zdarzeń bezpieczeństwa AI do korelacji zdarzeń, wstępnej oceny zagrożeń i reagowania na incydenty.

* **SPDX (Software Package Data Exchange)** – Otwarty standard przekazywania informacji o wykazach komponentów oprogramowania i systemów AI, obejmujących pochodzenie komponentów, licencje oraz odniesienia dotyczące bezpieczeństwa.

* **SSE (Server-Sent Events)** – Technologia internetowa umożliwiająca serwerowi przesyłanie aktualizacji do klienta w czasie rzeczywistym przez połączenie HTTP, wykorzystywana jako mechanizm transportowy w MCP.

* **stdio (Standard Input/Output)** – Mechanizm komunikacji między procesami wykorzystujący standardowe strumienie wejścia, wyjścia i błędów. W MCP jest stosowany jako lokalny mechanizm transportowy ograniczony do komunikacji procesów działających na tym samym komputerze.

* **Steganography (Steganografia)** – Praktyka ukrywania danych w innych nośnikach, takich jak obrazy, nagrania dźwiękowe lub wideo, w sposób niezauważalny dla obserwatorów. Może być wykorzystywana jako metoda ataku do przemycania złośliwych danych z pominięciem filtrów treści.

* **Strong Authentication (Silne uwierzytelnianie)** – Uwierzytelnianie odporne na kradzież danych uwierzytelniających i ataki polegające na ponownym wykorzystaniu przechwyconych danych, wymagające co najmniej dwóch składników uwierzytelniania (wiedzy, posiadania lub cech biometrycznych) oraz mechanizmów odpornych na phishing, takich jak FIDO2/WebAuthn, uwierzytelnianie usług za pomocą certyfikatów lub tokeny o krótkim okresie ważności.

* **Supply Chain Attack (Atak na łańcuch dostaw)** – Atak polegający na naruszeniu bezpieczeństwa systemu przez wykorzystanie słabiej zabezpieczonych elementów jego łańcucha dostaw, takich jak biblioteki podmiotów trzecich, zbiory danych lub wcześniej wytrenowane modele.

* **Synthetic Data (Dane syntetyczne)** – Dane wygenerowane sztucznie, które zachowują właściwości statystyczne danych rzeczywistych, ale nie zawierają rzeczywistych rekordów poszczególnych osób. Są wykorzystywane do ochrony prywatności podczas trenowania i testowania modeli.

* **System Prompt (Polecenie systemowe)** – Instrukcje przekazywane modelowi przez aplikację lub programistę, określające jego rolę, ograniczenia i polityki, niezależnie od danych wejściowych użytkownika. Treść polecenia systemowego jest informacją wrażliwą: jej ujawnienie może zdradzić mechanizmy zabezpieczające i ułatwić ich obejście. Dlatego AISVS wymaga stosowania filtrów danych wyjściowych zapobiegających wyciekom poleceń systemowych. Zobacz także: Prompt Template, Context Window.

* **TEE (Trusted Execution Environment)** – Sprzętowo izolowane środowisko przetwarzania zapewniające poufność i integralność kodu oraz danych, chroniące je przed systemem operacyjnym gospodarza i innymi dzierżawcami.

* **Temperature Scaling (Skalowanie temperatury)** – Technika kalibracji stosowana po wytrenowaniu modelu, która dostosowuje wartości pewności predykcji modelu tak, aby lepiej odzwierciedlały rzeczywiste prawdopodobieństwa przewidywanych wyników.

* **TLS (Transport Layer Security)** – Protokół kryptograficzny zapewniający szyfrowanie transmisji danych, uwierzytelnianie i integralność danych przesyłanych przez sieć. AISVS wymaga stosowania TLS w wersji 1.3 lub nowszej.

* **Tokenizer (Tokenizer)** – Komponent przekształcający tekst źródłowy w sekwencję tokenów (fragmentów wyrazów, całych wyrazów lub znaków), które model językowy może przetwarzać jako dane wejściowe.

* **TPM (Trusted Platform Module)** – Dedykowany układ sprzętowy udostępniający funkcje kryptograficzne, w tym bezpieczne generowanie i przechowywanie kluczy oraz pomiary integralności platformy.

* **Transfer Learning (Uczenie transferowe)** – Technika, w której model opracowany do realizacji jednego zadania jest ponownie wykorzystywany jako punkt wyjścia do utworzenia modelu przeznaczonego do innego zadania.

* **Trust Boundary (Granica zaufania)** – Punkt, w którym dane lub sterowanie przepływają między strefami o różnych poziomach zaufania, na przykład z niezaufanego zewnętrznego źródła danych wejściowych do bardziej uprzywilejowanego komponentu wewnętrznego. Przepływy przekraczające granicę zaufania powinny podlegać walidacji, autoryzacji i monitorowaniu, a treści wprowadzane do strefy o wyższym poziomie zaufania powinny być traktowane jako niezaufane do czasu ich sprawdzenia.

* **Vector Database (Wektorowa baza danych)** – Specjalizowana baza danych przeznaczona do przechowywania wektorów wielowymiarowych (osadzeń) i wydajnego wyszukiwania na podstawie podobieństwa.

* **VRAM (Video Random Access Memory)** – Pamięć procesora GPU wykorzystywana do przechowywania wag modeli, aktywacji i pośrednich wyników obliczeń podczas wnioskowania oraz trenowania AI. W środowiskach wielodzierżawczych wymaga wyzerowania między wykonywaniem obciążeń poszczególnych dzierżawców.

* **Vulnerability Scanning (Skanowanie podatności)** – Wykorzystywanie zautomatyzowanych narzędzi do identyfikowania znanych podatności bezpieczeństwa w komponentach oprogramowania, w tym frameworkach AI i ich zależnościach.

* **WASM (WebAssembly)** – Przenośny format instrukcji binarnych umożliwiający wykonywanie kodu w izolowanym środowisku sandbox, wykorzystywany jako mechanizm izolowania narzędzi i wtyczek AI.

* **Watermarking (Znakowanie wodne)** – Techniki osadzania niedostrzegalnych znaczników w treściach generowanych przez AI lub w wagach modeli w celu śledzenia ich pochodzenia, wykrywania nieautoryzowanych kopii albo identyfikowania materiałów wygenerowanych przez AI.

* **WORM (Write-Once-Read-Many)** – Technologia przechowywania danych uniemożliwiająca ich modyfikowanie lub usunięcie po zapisaniu, wykorzystywana do ochrony dzienników audytowych przed niezauważoną manipulacją oraz do zabezpieczania kopii zapasowych.

* **Zero-Day Vulnerability (Podatność typu zero-day)** – Wcześniej nieznana podatność, którą atakujący mogą wykorzystać, zanim jej twórcy opracują i wdrożą poprawkę.

* **Zero Standing Privilege (ZSP) (Brak przyznawania uprawnień uprzywilejowanych na stałe)** – Zasada bezpieczeństwa wymagająca, aby żaden użytkownik, konto usługi ani agent nie posiadał trwale przyznanych podwyższonych uprawnień. Każdy dostęp uprzywilejowany jest przyznawany wyłącznie na czas realizacji określonego zadania, ograniczany do minimalnych niezbędnych uprawnień i automatycznie odbierany po upływie maksymalnego czasu trwania sesji lub po zakończeniu zadania.

* **Zero-Trust** – Model bezpieczeństwa zakładający brak domyślnego zaufania do jakiegokolwiek użytkownika, urządzenia lub sieci, wymagający ciągłej weryfikacji tożsamości i autoryzacji przy każdym żądaniu dostępu.
