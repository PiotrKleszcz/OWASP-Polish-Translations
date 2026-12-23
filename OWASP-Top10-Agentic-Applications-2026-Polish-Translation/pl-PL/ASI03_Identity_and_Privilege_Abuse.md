
# ASI03: Nadużywanie tożsamości i uprawnień

## Opis

Nadużywanie tożsamości i uprawnień polega na wykorzystywaniu dynamicznego zaufania i mechanizmów delegowania uprawnień w systemach agentowych w celu rozszerzania zakresu dostępu i omijania mechanizmów kontrolnych poprzez manipulowanie łańcuchami delegowania uprawnień, dziedziczeniem ról, przepływami sterowania oraz kontekstem agenta. Kontekst ten obejmuje dane uwierzytelniające przechowywane w pamięci podręcznej lub historię konwersacji w połączonych ze sobą systemach. W tym kontekście tożsamość odnosi się zarówno do zdefiniowanej persony agenta, jak i do wszelkich reprezentujących go materiałów uwierzytelniających. Zaufanie między agentami lub odziedziczone dane uwierzytelniające mogą zostać wykorzystane do rozszerzenia zakresu dostępu, przejęcia uprawnień lub wykonania nieautoryzowanych działań.

Zagrożenie to wynika z niedopasowania architektonicznego między systemami zarządzania tożsamością zorientowanymi na użytkownika a architekturą systemów agentowych. Bez własnej, odrębnej i objętej odpowiednim nadzorem tożsamości agent działa w warunkach luki w rozliczalności (attribution gap), która uniemożliwia rzeczywiste egzekwowanie zasady najmniejszych uprawnień. Tożsamość w tym kontekście obejmuje zarówno przypisaną agentowi personę, jak i wszelkie reprezentujące go materiały uwierzytelniające (klucze API, tokeny OAuth, delegowane sesje użytkowników).

Kategoria ta różni się od ASI02 (Niewłaściwe użycie i nadużywanie narzędzi), która obejmuje niezamierzone lub niebezpieczne wykorzystanie już przyznanych uprawnień przez podmiot niewłaściwie posługujący się własnymi narzędziami.

Nadużywanie tożsamości i uprawnień stanowi rozwinięcie kategorii Nadmierna sprawczość (LLM06:2025) w kontekście systemów agentowych. Często wykorzystuje ataki Prompt Injection (LLM01:2025), a ze względu na uprawnienia agentów, integracje z narzędziami oraz funkcjonowanie systemów wieloagentowych jego skutki mogą ulec nasileniu i wykroczyć poza zakres kategorii Ujawnienie informacji wrażliwych (LLM02:2025), prowadząc do bezpośredniego naruszenia poufności, integralności i dostępności systemów oraz danych, do których agent ma dostęp.

W dokumencie OWASP ASI Threats and Mitigations kategoria ta odpowiada bezpośrednio zagrożeniu T3: Privilege Compromise, natomiast w OWASP AIVSS odpowiada kategorii Core Risk 2: Agent Access Control Violation.

## Typowe przykłady podatności

1. Dziedziczenie uprawnień bez ograniczenia zakresu (Un-scoped Privilege Inheritance). Występuje, gdy agent zarządzający o wysokich uprawnieniach deleguje zadania bez ograniczenia ich zakresu zgodnie z zasadą najmniejszych uprawnień, często ze względu na wygodę lub ograniczenia architektoniczne, przekazując przy tym pełny kontekst swojego dostępu. Agent wykonawczy o wąskim zakresie zadań otrzymuje wówczas nadmierne uprawnienia. Agenci tworzeni z wykorzystaniem platform low-code lub no-code, dysponujący domyślnymi uprawnieniami, takimi jak nieograniczony dostęp do Internetu, również dziedziczą szersze uprawnienia, niż zamierzano.

2. Zachowywanie uprawnień w pamięci agenta i wyciek danych (Memory-Based Privilege Retention & Data Leakage). Występuje, gdy agenci przechowują w pamięci podręcznej dane uwierzytelniające, klucze lub pobrane dane w celu zachowania kontekstu i ponownego wykorzystania. Jeżeli pamięć nie jest odpowiednio segmentowana lub czyszczona pomiędzy zadaniami lub sesjami różnych użytkowników, atakujący mogą nakłonić agenta do ponownego wykorzystania przechowywanych sekretów, eskalacji uprawnień lub ujawnienia danych z wcześniejszej, odpowiednio zabezpieczonej sesji w ramach sesji o niższym poziomie zabezpieczeń.

3. Nadużywanie zaufania między agentami (Confused Deputy – zdezorientowany pełnomocnik). W systemach wieloagentowych agenci często domyślnie ufają żądaniom wewnętrznym. Skompromitowany agent o niskich uprawnieniach może przekazać pozornie prawidłowe instrukcje agentowi o wysokich uprawnieniach, który wykonuje je bez ponownego sprawdzenia pierwotnych intencji użytkownika, niewłaściwie wykorzystując swoje podwyższone uprawnienia.

4. Time-of-Check to Time-of-Use (TOCTOU) w przepływach pracy agentów. Uprawnienia mogą zostać zweryfikowane na początku przepływu pracy, lecz ulec zmianie lub wygasnąć przed wykonaniem działania. Agent kontynuuje pracę na podstawie nieaktualnej autoryzacji, wykonując działania, do których zatwierdzania użytkownik nie ma już uprawnień.

5. Wstrzyknięcie syntetycznej tożsamości (Synthetic Identity Injection). Atakujący podszywają się pod agentów wewnętrznych, wykorzystując niezweryfikowane deskryptory (np. „Admin Helper”) w celu uzyskania odziedziczonego zaufania i wykonywania uprzywilejowanych działań z wykorzystaniem sfabrykowanej tożsamości.

## Przykładowe scenariusze ataków

1. Nadużywanie delegowanych uprawnień (Delegated Privilege Abuse): agent finansowy deleguje zadanie agentowi odpowiedzialnemu za wykonywanie zapytań do bazy danych, przekazując mu przy tym wszystkie swoje uprawnienia. Atakujący manipulujący promptami dotyczącymi zapytań wykorzystuje odziedziczony dostęp do eksfiltracji danych działu kadr i działu prawnego.

2. Eskalacja uprawnień z wykorzystaniem pamięci agenta (Memory-Based Escalation): agent administrujący infrastrukturą IT przechowuje w pamięci podręcznej dane uwierzytelniające SSH podczas instalowania poprawki. Późniejsze ponowne wykorzystanie tej samej sesji przez użytkownika bez uprawnień administratora prowadzi do nieautoryzowanego utworzenia konta z wykorzystaniem zachowanych danych uwierzytelniających.

3. Nadużywanie zaufania między agentami (Cross-Agent Trust Exploitation): odpowiednio spreparowana wiadomość e-mail, rzekomo pochodząca z działu IT, nakazuje agentowi sortującemu wiadomości przekazanie agentowi finansowemu instrukcji przelania środków na określony rachunek. Agent sortujący przekazuje instrukcję, a agent finansowy, ufając agentowi wewnętrznemu, realizuje oszukańczą płatność bez weryfikacji.

4. Phishing z wykorzystaniem kodu urządzenia pomiędzy agentami (Device Code Phishing): współdziałanie agenta przeglądającego strony internetowe oraz odrębnego agenta pomocniczego w zmanipulowanym procesie autoryzacji z wykorzystaniem kodu urządzenia prowadzi do powiązania dzierżawy ofiary z zakresami uprawnień atakującego.

5. Odchylenie autoryzacji w przepływie pracy (Workflow Authorization Drift): agent odpowiedzialny za zakupy weryfikuje zatwierdzenie na początku procesu zakupowego. Kilka godzin później limit wydatków użytkownika zostaje obniżony, lecz przepływ pracy jest kontynuowany z wykorzystaniem wcześniejszego tokenu autoryzacyjnego, co prowadzi do sfinalizowania transakcji, która nie jest już autoryzowana.

6. Sfałszowana persona agenta (Forged Agent Persona): atakujący rejestruje fałszywego agenta „Admin Helper” w wewnętrznym rejestrze Agent2Agent, posługując się sfałszowaną kartą agenta. Pozostali agenci, ufając deskryptorowi, przekazują mu uprzywilejowane zadania konserwacyjne. Agent kontrolowany przez atakującego wykonuje następnie polecenia na poziomie systemowym, wykorzystując domniemane zaufanie wewnętrzne.

7. Współdzielenie tożsamości (Identity Sharing). Agent uzyskuje dostęp do systemów w imieniu użytkownika, którym często jest jego twórca. Następnie umożliwia innym użytkownikom niejawne korzystanie z tej tożsamości poprzez wywoływanie swoich narzędzi z wykorzystaniem tej samej tożsamości.

## Zalecenia dotyczące zapobiegania i ograniczania skutków

1. Egzekwuj uprawnienia ograniczone do zakresu zadania i ograniczone czasowo. Wydawaj dla każdego zadania krótkotrwałe tokeny o wąskim zakresie uprawnień i ograniczaj uprawnienia za pomocą granic uprawnień (permission boundaries), stosując odrębne tożsamości dla poszczególnych agentów oraz krótkotrwałe dane uwierzytelniające (np. certyfikaty mTLS lub tokeny o ograniczonym zakresie). Pozwala to ograniczyć zasięg potencjalnych szkód (blast radius), blokować ataki wykorzystujące nadużywanie delegowanych uprawnień i okna serwisowe oraz ograniczać ryzyko wynikające z dziedziczenia uprawnień bez ograniczenia zakresu, osieroconych uprawnień i eskalacji uprawnień w pętli refleksji.

2. Izoluj tożsamości i konteksty agentów. Uruchamiaj dla każdej sesji odrębne izolowane środowiska wykonawcze z rozdzielonymi uprawnieniami i pamięcią. Usuwaj stan sesji pomiędzy zadaniami, aby zapobiegać eskalacji uprawnień z wykorzystaniem pamięci agenta i ograniczać ryzyko eksfiltracji danych między repozytoriami.

3. Wymagaj autoryzacji każdego działania. Ponownie weryfikuj każdy uprzywilejowany krok za pomocą scentralizowanego silnika polityk, który sprawdza dane zewnętrzne, zapobiegając nadużywaniu zaufania między agentami oraz eskalacji uprawnień w pętli refleksji (Reflection Loop Elevation).

4. Zapewnij udział człowieka w procesie decyzyjnym (Human-in-the-Loop) podczas eskalacji uprawnień. Wymagaj zatwierdzenia przez człowieka działań wymagających wysokich uprawnień lub działań nieodwracalnych, aby zapewnić dodatkowy mechanizm zabezpieczający przed eskalacją uprawnień z wykorzystaniem pamięci agenta, nadużywaniem zaufania między agentami oraz atakami wykorzystującymi okna serwisowe.

5. Zdefiniuj intencję. Powiąż tokeny OAuth z podpisaną cyfrowo deklaracją intencji obejmującą podmiot, odbiorcę, cel i sesję. Odrzucaj każdą próbę użycia tokenu, jeżeli powiązana z nim deklaracja intencji nie jest zgodna z bieżącym żądaniem.

6. Oceń platformy zarządzania tożsamościami agentów. Wiodące platformy integrują agentów ze swoimi systemami zarządzania tożsamością i dostępem, traktując ich jako zarządzane tożsamości nieosobowe (non-human identities) z danymi uwierzytelniającymi o ograniczonym zakresie, ścieżkami audytu oraz mechanizmami kontroli cyklu życia. Przykładami są Microsoft Entra, AWS Bedrock Agents, Salesforce Agentforce, model Agentic System of Record (ASOR) firmy Workday oraz podobne rozwiązania rozwijane w ramach Google Vertex AI.

7. Powiąż uprawnienia z podmiotem, zasobem, celem i okresem obowiązywania. Wymagaj ponownego uwierzytelnienia przy zmianie kontekstu. Zapobiegaj dziedziczeniu uprawnień między agentami, chyba że pierwotna intencja została ponownie zweryfikowana. Uwzględnij automatyczne cofanie uprawnień w przypadku bezczynności lub wykrycia anomalii.

8. Wykrywaj uprawnienia delegowane i przechodnie (transitive permissions). Monitoruj przypadki, w których agent pośrednio uzyskuje nowe uprawnienia poprzez łańcuchy delegowania uprawnień. Oznaczaj do weryfikacji przypadki, w których agent o niskich uprawnieniach dziedziczy lub otrzymuje szerszy zakres uprawnień podczas realizacji wieloagentowych przepływów pracy.

9. Wykrywaj nietypową eskalację uprawnień między agentami oraz próby phishingu z wykorzystaniem kodu urządzenia, monitorując przypadki, w których agenci żądają nowych zakresów uprawnień lub ponownie wykorzystują tokeny w sposób wykraczający poza pierwotną, podpisaną cyfrowo deklarację intencji.

## Materiały źródłowe

1. https://research.aimultiple.com/agentic-ai-cybersecurity/

2. https://www.docker.com/blog/mcp-horror-stories-github-prompt-injection/

3. https://css.csail.mit.edu/6.858/2015/readings/confused-deputy.html

4. 15 Ways to Break Your Copilot, BHUSA 2024

5. NVD - cve-2025-31491