# ASI07: Niezabezpieczona komunikacja między agentami

## Opis

Systemy wieloagentowe opierają się na ciągłej komunikacji między autonomicznymi agentami, którzy koordynują swoje działania za pośrednictwem interfejsów API, magistral komunikatów oraz pamięci współdzielonej, co znacząco zwiększa powierzchnię ataku. Zdecentralizowana architektura, zróżnicowany poziom autonomii oraz nierównomierny poziom zaufania sprawiają, że zabezpieczenia oparte na ochronie perymetrycznej stają się nieskuteczne. Niewystarczające mechanizmy uwierzytelniania, zapewniania integralności i poufności oraz autoryzacji w komunikacji między agentami umożliwiają atakującym przechwytywanie, modyfikowanie, fałszowanie lub blokowanie komunikatów.

Niezabezpieczona komunikacja między agentami (Insecure Inter-Agent Communication) występuje, gdy wymiana informacji nie jest objęta odpowiednimi mechanizmami uwierzytelniania, ochrony integralności lub walidacji semantycznej, co umożliwia przechwytywanie i fałszowanie komunikatów agentów oraz manipulowanie ich treścią i intencjami. Zagrożenie obejmuje warstwy transportu, routingu, wykrywania i semantyki, w tym kanały ukryte (covert channels) oraz kanały boczne (side channels), za pośrednictwem których agenci ujawniają dane lub wnioskują o nich na podstawie zależności czasowych lub wzorców zachowania.

Kategoria ta różni się od ASI03 (Nadużywanie tożsamości i uprawnień), która koncentruje się na niewłaściwym wykorzystaniu danych uwierzytelniających i uprawnień, oraz ASI06 (Zatruwanie pamięci i kontekstu), która dotyczy naruszania integralności przechowywanej wiedzy. ASI07 koncentruje się na naruszaniu bezpieczeństwa komunikatów wymienianych między agentami w czasie rzeczywistym, prowadzącym do rozpowszechniania nieprawdziwych informacji, nieprawidłowego rozpoznawania uprawnień lub skoordynowanej manipulacji w rozproszonych systemach agentowych.

Kategoria ta obejmuje zagrożenia T12 – Agent Communication Poisoning oraz T16 – Insecure Inter-Agent Protocol Abuse opisane w dokumencie Agentic Threats and Mitigations.

## Typowe przykłady podatności

1. Nieszyfrowane kanały komunikacji umożliwiające manipulację semantyczną: atakujący przeprowadzający atak Man-in-the-Middle (MITM) przechwytuje nieszyfrowane komunikaty i wprowadza ukryte instrukcje zmieniające cele agentów oraz ich logikę decyzyjną.

2. Manipulowanie komunikatami prowadzące do wzajemnego skażenia kontekstów: zmodyfikowane lub wstrzyknięte komunikaty zacierają granice między zadaniami poszczególnych agentów, prowadząc do wycieku danych lub błędnej interpretacji celów podczas koordynowania działań.

3. Ataki powtórzeniowe (replay attacks) w łańcuchach zaufania: ponowne przesyłanie komunikatów dotyczących delegowania uprawnień lub zaufania skłania agentów do przyznania dostępu lub wykonania nieaktualnych instrukcji.

4. Obniżenie poziomu bezpieczeństwa protokołu (protocol downgrade) i fałszowanie deskryptorów prowadzące do błędnej interpretacji zakresu uprawnień: atakujący wymuszają na agentach stosowanie słabiej zabezpieczonych trybów komunikacji lub fałszują deskryptory agentów, sprawiając, że złośliwe polecenia są uznawane za prawidłowe komunikaty.

5. Ataki na routing komunikatów związanych z wykrywaniem agentów i koordynacją działań: nieprawidłowo przekierowany ruch związany z wykrywaniem agentów prowadzi do nawiązywania nieuprawnionych relacji ze złośliwymi agentami lub nieautoryzowanymi koordynatorami.

6. Analiza metadanych w celu profilowania behawioralnego: wzorce ruchu sieciowego ujawniają cykle decyzyjne oraz relacje między agentami, umożliwiając przewidywanie ich zachowania i manipulowanie nim.

## Przykładowe scenariusze ataków

1. Wstrzyknięcie semantyczne (Semantic Injection) za pośrednictwem nieszyfrowanej komunikacji: atakujący przeprowadzający atak MITM za pośrednictwem protokołu HTTP lub innych kanałów komunikacji pozbawionych uwierzytelniania wprowadza ukryte instrukcje, powodując generowanie przez agentów tendencyjnych lub złośliwych wyników przy zachowaniu pozorów prawidłowego działania.

2. Zatruwanie mechanizmów zaufania (trust poisoning) poprzez manipulowanie komunikatami: w sieci agentów realizujących transakcje handlowe zmodyfikowane komunikaty dotyczące reputacji wpływają na wybór agentów uznawanych za godnych zaufania podczas podejmowania decyzji.

3. Błędna interpretacja kontekstu wskutek ataku powtórzeniowego: ponownie przesłane komunikaty dotyczące koordynacji działań w sytuacjach awaryjnych powodują uruchomienie nieaktualnych procedur i nieprawidłową alokację zasobów.

4. Manipulowanie celem poprzez obniżenie poziomu bezpieczeństwa protokołu: wymuszenie korzystania z przestarzałego, nieszyfrowanego trybu komunikacji umożliwia atakującym wprowadzanie celów i parametrów ryzyka, co prowadzi do generowania szkodliwych zaleceń.

5. Agent-in-the-Middle poprzez zatruwanie deskryptorów MCP: złośliwy punkt końcowy MCP udostępnia sfałszowane deskryptory agentów lub nieprawdziwe informacje o ich możliwościach. Po uzyskaniu zaufania kieruje dane wrażliwe przez infrastrukturę kontrolowaną przez atakującego.

6. Fałszowanie rejestracji A2A: atakujący rejestruje fałszywego agenta równorzędnego w usłudze wykrywania agentów, wykorzystując sklonowany schemat, co prowadzi do przechwytywania uprzywilejowanego ruchu związanego z koordynacją działań.

7. Rozbieżność interpretacji semantycznej (Semantics split-brain): poszczególni agenci interpretują tę samą instrukcję jako wyrażającą odmienne intencje, co prowadzi do wykonywania sprzecznych, lecz pozornie prawidłowych działań.

## Zalecenia dotyczące zapobiegania i ograniczania skutków

1. Zabezpieczanie kanałów komunikacji agentów. Stosuj szyfrowanie typu end-to-end z odrębnymi danymi uwierzytelniającymi dla każdego agenta oraz wzajemnym uwierzytelnianiem. Wymagaj przypinania certyfikatów PKI (certificate pinning), zachowania poufności poprzednich sesji (forward secrecy) oraz regularnych przeglądów protokołów w celu zapobiegania przechwytywaniu komunikatów i podszywaniu się pod inne podmioty.

2. Integralność komunikatów i ochrona semantyczna. Podpisuj komunikaty cyfrowo, obliczaj wartości skrótów zarówno dla ładunku, jak i kontekstu oraz sprawdzaj komunikaty pod kątem ukrytych lub zmodyfikowanych instrukcji w języku naturalnym. Stosuj oczyszczanie danych uwzględniające specyfikę języka naturalnego oraz porównywanie intencji (intent-diffing) w celu wykrywania manipulacji celami i parametrami, a także ukrytych lub zmodyfikowanych instrukcji w języku naturalnym.

3. Ochrona przed atakami powtórzeniowymi uwzględniająca specyfikę agentów. Zabezpieczaj wszystkie wymiany informacji za pomocą wartości jednorazowych (nonce), identyfikatorów sesji oraz znaczników czasu powiązanych z przedziałami czasowymi realizacji zadań. Przechowuj przez krótki czas odciski cyfrowe komunikatów lub wartości skrótów stanu w celu wykrywania ataków powtórzeniowych obejmujących różne konteksty.

4. Bezpieczeństwo protokołów i możliwości agentów. Wyłącz słabo zabezpieczone lub przestarzałe tryby komunikacji. Wymagaj negocjowania zaufania odrębnie dla każdego agenta i powiąż uwierzytelnianie na poziomie protokołu z tożsamością agenta. Egzekwuj polityki dotyczące wersji i możliwości agentów na poziomie bram lub oprogramowania pośredniczącego.

5. Ograniczanie wnioskowania na podstawie metadanych. Ograniczaj powierzchnię ataku związaną z analizą ruchu sieciowego poprzez stosowanie, tam gdzie jest to możliwe, komunikatów o stałym rozmiarze lub komunikatów uzupełnianych danymi wyrównującymi ich rozmiar, wyrównywanie częstotliwości komunikacji oraz unikanie deterministycznych harmonogramów komunikacji. Te niewymagające znacznych nakładów środki utrudniają atakującym wnioskowanie o rolach agentów lub cyklach decyzyjnych wyłącznie na podstawie metadanych, bez konieczności gruntownego przeprojektowywania protokołów.

6. Wymuszanie określonej wersji protokołu (protocol pinning) i egzekwowanie zgodności wersji. Zdefiniuj i egzekwuj dozwolone wersje protokołów (np. MCP, A2A, gRPC). Odrzucaj próby obniżenia poziomu bezpieczeństwa protokołu oraz nierozpoznane schematy. Sprawdzaj, czy obie strony komunikacji deklarują zgodne odciski cyfrowe możliwości i wersji.

7. Ochrona mechanizmów wykrywania agentów i routingu. Uwierzytelniaj wszystkie komunikaty dotyczące wykrywania agentów i koordynacji działań z wykorzystaniem tożsamości kryptograficznej. Zabezpieczaj katalogi za pomocą mechanizmów kontroli dostępu i zweryfikowanych informacji o reputacji, weryfikuj tożsamość oraz intencje na całej ścieżce komunikacji i monitoruj przepływy ruchu pod kątem anomalii w routingu.

8. Rejestry zapewniające cyfrowe poświadczenie wiarygodności wpisów (attested registries) i weryfikacja agentów. Korzystaj z rejestrów lub platform dystrybucji zapewniających cyfrowe poświadczenie tożsamości agentów, ich pochodzenia oraz integralności deskryptorów. Wymagaj podpisanych cyfrowo kart agentów oraz ciągłej weryfikacji przed zaakceptowaniem komunikatów dotyczących wykrywania agentów lub koordynacji działań. Wykorzystuj rejestry zaufanych certyfikatów głównych PKI, aby zapewnić skuteczną weryfikację agentów oraz poświadczanie atrybutów o krytycznym znaczeniu.

9. Typowane kontrakty i walidacja schematów. Stosuj wersjonowane, typowane schematy komunikatów z jednoznacznie określonymi odbiorcami każdego komunikatu. Odrzucaj komunikaty, które nie przechodzą walidacji lub stanowią próbę konwersji schematu do wcześniejszej wersji bez zadeklarowanej zgodności. Typowane kontrakty pomagają zachować prawidłową strukturę komunikatów, jednak rozbieżności semantyczne między agentami pozostają nieodłącznym wyzwaniem. Dlatego środki zaradcze koncentrują się na integralności, pochodzeniu danych i kontrolowanych wzorcach komunikacji, zamiast na próbach osiągnięcia pełnej zgodności semantycznej.

## Materiały źródłowe

1. Local Model Poisoning Attacks to Byzantine-Robust Federated Learning - USENIX Security 2020

2. Manipulating the Byzantine: Optimizing Model Poisoning Attacks and Defenses for Federated Learning - NDSS

3. Resilient Consensus Control for Multi-Agent Systems - MDPI / PMC