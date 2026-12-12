# A06:2025 Niebezpieczny projekt ![icon](../assets/TOP_10_Icons_Final_Insecure_Design.png){: style="height:80px;width:80px" align="right"}


## Informacje ogólne.

Niebezpieczny projekt spadł o dwie pozycje, z czwartego na szóste miejsce w rankingu, ponieważ wyprzedziły go kategorie **[A02:2025 – Nieprawidłowa konfiguracja zabezpieczeń](A02_2025-Security_Misconfiguration.md)** oraz **[A03:2025 – Naruszenia bezpieczeństwa łańcucha dostaw oprogramowania](A03_2025-Software_Supply_Chain_Failures.md)**. Kategoria ta została wprowadzona w 2021 roku. Od tego czasu zaobserwowaliśmy zauważalną poprawę w branży w zakresie modelowania zagrożeń oraz większy nacisk na bezpieczne projektowanie. Kategoria ta koncentruje się na ryzyku związanym z błędami projektowymi i architektonicznymi, wskazując na potrzebę szerszego stosowania modelowania zagrożeń, bezpiecznych wzorców projektowych i architektur referencyjnych. Obejmuje to również błędy w logice biznesowej aplikacji, np. brak zdefiniowania niepożądanych lub nieoczekiwanych zmian stanu wewnątrz aplikacji. Jako społeczność musimy wyjść poza podejście „shift-left” ograniczone do etapu tworzenia kodu i objąć nim działania poprzedzające tworzenie kodu, takie jak opracowywanie wymagań i projektowanie aplikacji, które mają kluczowe znaczenie dla zasad bezpieczeństwa na etapie projektowania (Secure by Design), zob. np. **[Tworzenie nowoczesnego programu bezpieczeństwa aplikacji: etap planowania i projektowania](0x03_2025-Establishing_a_Modern_Application_Security_Program.md)**. Istotne CWE obejmują *CWE-256: Niezabezpieczone przechowywanie poświadczeń, CWE-269: Nieprawidłowe zarządzanie uprawnieniami, CWE-434: Nieograniczone przesyłanie plików niebezpiecznego typu, CWE-501: Naruszenie granicy zaufania oraz CWE-522: Niewystarczająco zabezpieczone poświadczenia.*


## Tabela punktacji.


<table>
  <tr>
   <td>Powiązane CWE
   </td>
   <td>Maks. wskaźnik występowania
   </td>
   <td>Śr. wskaźnik występowania
   </td>
   <td>Maks. pokrycie testami
   </td>
   <td>Śr. pokrycie testami
   </td>
   <td>Śr. ważona ocena możliwości wykorzystania
   </td>
   <td>Śr. ważona ocena wpływu
   </td>
   <td>Łączna liczba wystąpień
   </td>
   <td>Łączna liczba CVE
   </td>
  </tr>
  <tr>
   <td>39
   </td>
   <td>22,18%
   </td>
   <td>1,86%
   </td>
   <td>88,76%
   </td>
   <td>35,18%
   </td>
   <td>6,96
   </td>
   <td>4,05
   </td>
   <td>729 882
   </td>
   <td>7 647
   </td>
  </tr>
</table>



## Opis.

Niebezpieczny projekt to szeroka kategoria obejmująca różnego rodzaju błędy, określane jako „brak projektu mechanizmów bezpieczeństwa lub jego nieskuteczność”. Niebezpieczny projekt nie jest przyczyną wszystkich pozostałych kategorii ryzyka ujętych w Top 10. Należy zauważyć, że istnieje różnica między niebezpiecznym projektem a niebezpieczną implementacją. Rozróżnienie błędów projektowych i defektów implementacji jest uzasadnione: mają one różne przyczyny źródłowe, występują na różnych etapach procesu tworzenia oprogramowania i wymagają różnych działań naprawczych. Nawet bezpieczny projekt może zawierać defekty implementacji prowadzące do podatności, które mogą zostać wykorzystane w ataku. Niebezpiecznego projektu nie można naprawić nawet poprzez bezbłędną implementację, ponieważ mechanizmy bezpieczeństwa niezbędne do ochrony przed określonymi atakami nie zostały wcześniej zaprojektowane. Jednym z czynników przyczyniających się do powstawania niebezpiecznych projektów jest brak profilowania ryzyka biznesowego związanego z tworzonym oprogramowaniem lub systemem, a w konsekwencji brak określenia wymaganego poziomu bezpieczeństwa projektu.

Trzy kluczowe elementy zapewnienia bezpiecznego projektu to:

* Gromadzenie wymagań i zarządzanie zasobami
* Tworzenie bezpiecznego projektu
* Stosowanie cyklu życia bezpiecznego tworzenia oprogramowania


### Zarządzanie wymaganiami i zasobami

Gromadź i uzgadniaj wymagania biznesowe dotyczące aplikacji z przedstawicielami biznesu, uwzględniając wymagania dotyczące ochrony poufności, integralności, dostępności i autentyczności wszystkich zasobów danych oraz oczekiwanej logiki biznesowej. Weź pod uwagę stopień ekspozycji aplikacji oraz potrzebę izolacji najemców wykraczającej poza wymagania dotyczące kontroli dostępu. Opracuj zestaw wymagań technicznych, w tym funkcjonalnych i niefunkcjonalnych wymagań bezpieczeństwa. Zaplanuj i uzgodnij budżet obejmujący wszystkie działania związane z projektowaniem, budowaniem oprogramowania, testowaniem i eksploatacją, w tym działania dotyczące bezpieczeństwa.


### Bezpieczne projektowanie

Bezpieczne projektowanie to kultura i metodologia polegająca na ciągłej ocenie zagrożeń oraz zapewnianiu, że kod jest projektowany i testowany w sposób gwarantujący odporność na znane metody ataków. Modelowanie zagrożeń powinno zostać włączone do sesji doprecyzowywania wymagań (refinement sessions) lub podobnych działań. Należy zwracać uwagę na zmiany w przepływach danych, kontroli dostępu oraz innych mechanizmach bezpieczeństwa. Podczas opracowywania historyjek użytkownika określ prawidłowe przepływy i stany awaryjne oraz upewnij się, że są one dobrze rozumiane i uzgodnione przez strony odpowiedzialne oraz strony, których dotyczą. Analizuj założenia i warunki dotyczące oczekiwanych przepływów oraz przepływów w przypadku awarii, aby upewnić się, że pozostają one prawidłowe i pożądane. Określ sposób walidacji założeń i wymuszania warunków niezbędnych do zapewnienia prawidłowego zachowania aplikacji. Upewnij się, że wyniki zostały udokumentowane w historyjce użytkownika. Wyciągaj wnioski z błędów i stosuj pozytywne zachęty, aby promować doskonalenie. Bezpieczne projektowanie nie jest ani dodatkiem, ani narzędziem, które można dołączyć do oprogramowania.


### Cykl życia bezpiecznego tworzenia oprogramowania

Bezpieczne oprogramowanie wymaga stosowania cyklu życia bezpiecznego tworzenia oprogramowania, bezpiecznych wzorców projektowych, metodologii utorowanych ścieżek (paved roads), biblioteki bezpiecznych komponentów, odpowiednich narzędzi, modelowania zagrożeń oraz analiz po incydentach (incident post-mortems), których wyniki są wykorzystywane do doskonalenia procesu. Konsultuj się ze specjalistami ds. bezpieczeństwa na początku projektu informatycznego, przez cały okres jego realizacji oraz podczas bieżącego utrzymania oprogramowania. Rozważ wykorzystanie [OWASP Software Assurance Maturity Model (SAMM)](https://owaspsamm.org/) w celu uporządkowania działań związanych z bezpiecznym tworzeniem oprogramowania.

Znaczenie indywidualnej odpowiedzialności programistów jest często niedoceniane. Rozwijaj kulturę świadomości bezpieczeństwa, odpowiedzialności i proaktywnego ograniczania ryzyka. Regularna wymiana informacji na temat bezpieczeństwa (np. podczas sesji modelowania zagrożeń) może kształtować podejście ukierunkowane na bezpieczeństwo, sprzyjające uwzględnianiu go we wszystkich istotnych decyzjach projektowych.


## Jak zapobiegać.



* Ustanów i stosuj cykl życia bezpiecznego tworzenia oprogramowania przy współudziale specjalistów ds. bezpieczeństwa aplikacji, którzy pomagają oceniać i projektować mechanizmy bezpieczeństwa oraz ochrony prywatności
* Utwórz i wykorzystuj bibliotekę bezpiecznych wzorców projektowych lub komponentów utorowanych ścieżek
* Stosuj modelowanie zagrożeń w odniesieniu do krytycznych części aplikacji, takich jak uwierzytelnianie, kontrola dostępu, logika biznesowa i kluczowe przepływy
* Wykorzystuj modelowanie zagrożeń jako narzędzie edukacyjne kształtujące podejście ukierunkowane na bezpieczeństwo
* Uwzględniaj terminologię i mechanizmy bezpieczeństwa w historyjkach użytkownika
* Wprowadź mechanizmy sprawdzania poprawności logicznej na każdym poziomie aplikacji (od frontendu do backendu)
* Twórz testy jednostkowe i integracyjne w celu potwierdzenia, że wszystkie krytyczne przepływy są odporne na zagrożenia określone w modelu zagrożeń. Opracuj przypadki użycia *oraz* przypadki nadużycia dla każdego poziomu aplikacji.
* Izoluj poszczególne poziomy aplikacji w warstwach systemowej i sieciowej, w zależności od stopnia ekspozycji i potrzeb w zakresie ochrony
* Zapewnij już na etapie projektowania skuteczną izolację najemców na wszystkich poziomach aplikacji


## Przykładowe scenariusze ataków.

**Scenariusz nr 1:** Proces odzyskiwania poświadczeń może obejmować „pytania i odpowiedzi”, co jest zabronione przez NIST 800-63b, OWASP ASVS oraz OWASP Top 10. Pytania i odpowiedzi nie mogą stanowić wiarygodnego dowodu tożsamości, ponieważ odpowiedzi może znać więcej niż jedna osoba. Taką funkcjonalność należy usunąć i zastąpić bezpieczniejszym rozwiązaniem projektowym.

**Scenariusz nr 2:** Sieć kin oferuje zniżki na rezerwacje grupowe i umożliwia rezerwację dla maksymalnie piętnastu uczestników bez konieczności wpłacania zaliczki. Atakujący mogą przeprowadzić modelowanie zagrożeń dotyczące tego przepływu i sprawdzić, czy uda im się znaleźć wektor ataku w logice biznesowej aplikacji, np. zarezerwować sześćset miejsc i wszystkie kina jednocześnie za pomocą kilku żądań, powodując znaczne straty przychodów.

**Scenariusz nr 3:** Witryna handlu elektronicznego sieci detalicznej nie posiada zabezpieczeń przed botami wykorzystywanymi przez spekulantów, którzy kupują wysokiej klasy karty graficzne w celu ich odsprzedaży na portalach aukcyjnych. Powoduje to bardzo niekorzystny rozgłos dla producentów kart graficznych i właścicieli sieci detalicznej oraz długotrwałe niezadowolenie entuzjastów, którzy nie mogą nabyć tych kart za żadną cenę. Starannie zaprojektowane mechanizmy ochrony przed botami oraz reguły logiki domenowej, uwzględniające np. zakupy dokonywane w ciągu kilku sekund od udostępnienia produktu, mogą umożliwić identyfikowanie zakupów realizowanych przez boty i odrzucanie takich transakcji.


## Źródła.



* [OWASP Cheat Sheet: Secure Design Principles](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Product_Design_Cheat_Sheet.html)
* [OWASP SAMM: Design | Secure Architecture](https://owaspsamm.org/model/design/secure-architecture/)
* [OWASP SAMM: Design | Threat Assessment](https://owaspsamm.org/model/design/threat-assessment/)
* [NIST – Guidelines on Minimum Standards for Developer Verification of Software](https://www.nist.gov/publications/guidelines-minimum-standards-developer-verification-software)
* [The Threat Modeling Manifesto](https://threatmodelingmanifesto.org/)
* [Awesome Threat Modeling](https://github.com/hysnsec/awesome-threat-modelling)


## Lista powiązanych CWE

* [CWE-73 Zewnętrzna kontrola nazwy lub ścieżki pliku](https://cwe.mitre.org/data/definitions/73.html)

* [CWE-183 Zbyt liberalna lista dozwolonych danych wejściowych](https://cwe.mitre.org/data/definitions/183.html)

* [CWE-256 Niezabezpieczone przechowywanie poświadczeń](https://cwe.mitre.org/data/definitions/256.html)

* [CWE-266 Nieprawidłowe przypisywanie uprawnień](https://cwe.mitre.org/data/definitions/266.html)

* [CWE-269 Nieprawidłowe zarządzanie uprawnieniami](https://cwe.mitre.org/data/definitions/269.html)

* [CWE-286 Nieprawidłowe zarządzanie użytkownikami](https://cwe.mitre.org/data/definitions/286.html)

* [CWE-311 Brak szyfrowania danych wrażliwych](https://cwe.mitre.org/data/definitions/311.html)

* [CWE-312 Przechowywanie informacji wrażliwych w postaci jawnej](https://cwe.mitre.org/data/definitions/312.html)

* [CWE-313 Przechowywanie danych w postaci jawnej w pliku lub na dysku](https://cwe.mitre.org/data/definitions/313.html)

* [CWE-316 Przechowywanie informacji wrażliwych w postaci jawnej w pamięci](https://cwe.mitre.org/data/definitions/316.html)

* [CWE-362 Współbieżne wykonywanie operacji z wykorzystaniem współdzielonego zasobu przy nieprawidłowej synchronizacji (Race Condition)](https://cwe.mitre.org/data/definitions/362.html)

* [CWE-382 Złe praktyki J2EE: używanie System.exit()](https://cwe.mitre.org/data/definitions/382.html)

* [CWE-419 Niezabezpieczony kanał podstawowy](https://cwe.mitre.org/data/definitions/419.html)

* [CWE-434 Nieograniczone przesyłanie plików niebezpiecznego typu](https://cwe.mitre.org/data/definitions/434.html)

* [CWE-436 Konflikt interpretacji](https://cwe.mitre.org/data/definitions/436.html)

* [CWE-444 Niespójna interpretacja żądań HTTP (HTTP Request Smuggling)](https://cwe.mitre.org/data/definitions/444.html)

* [CWE-451 Wprowadzające w błąd przedstawianie informacji krytycznych w interfejsie użytkownika (UI)](https://cwe.mitre.org/data/definitions/451.html)

* [CWE-454 Zewnętrzna inicjalizacja zaufanych zmiennych lub magazynów danych](https://cwe.mitre.org/data/definitions/454.html)

* [CWE-472 Zewnętrzna kontrola parametru webowego uznawanego za niezmienny](https://cwe.mitre.org/data/definitions/472.html)

* [CWE-501 Naruszenie granicy zaufania](https://cwe.mitre.org/data/definitions/501.html)

* [CWE-522 Niewystarczająco zabezpieczone poświadczenia](https://cwe.mitre.org/data/definitions/522.html)

* [CWE-525 Wykorzystywanie pamięci podręcznej przeglądarki internetowej zawierającej informacje wrażliwe](https://cwe.mitre.org/data/definitions/525.html)

* [CWE-539 Wykorzystywanie trwałych plików cookie zawierających informacje wrażliwe](https://cwe.mitre.org/data/definitions/539.html)

* [CWE-598 Wykorzystywanie metody żądania GET z ciągami zapytań zawierającymi informacje wrażliwe](https://cwe.mitre.org/data/definitions/598.html)

* [CWE-602 Wymuszanie po stronie klienta mechanizmów bezpieczeństwa strony serwerowej](https://cwe.mitre.org/data/definitions/602.html)

* [CWE-628 Wywołanie funkcji z nieprawidłowo określonymi argumentami](https://cwe.mitre.org/data/definitions/628.html)

* [CWE-642 Zewnętrzna kontrola krytycznych danych stanu](https://cwe.mitre.org/data/definitions/642.html)

* [CWE-646 Poleganie na nazwie lub rozszerzeniu pliku dostarczonego z zewnątrz](https://cwe.mitre.org/data/definitions/646.html)

* [CWE-653 Niewystarczająca izolacja komponentów](https://cwe.mitre.org/data/definitions/653.html)

* [CWE-656 Poleganie na bezpieczeństwie przez ukrywanie (Security Through Obscurity)](https://cwe.mitre.org/data/definitions/656.html)

* [CWE-657 Naruszenie zasad bezpiecznego projektowania](https://cwe.mitre.org/data/definitions/657.html)

* [CWE-676 Wykorzystywanie potencjalnie niebezpiecznej funkcji](https://cwe.mitre.org/data/definitions/676.html)

* [CWE-693 Niepowodzenie działania mechanizmu ochronnego](https://cwe.mitre.org/data/definitions/693.html)

* [CWE-799 Nieprawidłowa kontrola częstotliwości interakcji](https://cwe.mitre.org/data/definitions/799.html)

* [CWE-807 Poleganie na niezaufanych danych wejściowych podczas podejmowania decyzji dotyczącej bezpieczeństwa](https://cwe.mitre.org/data/definitions/807.html)

* [CWE-841 Nieprawidłowe wymuszanie przebiegu procesu](https://cwe.mitre.org/data/definitions/841.html)

* [CWE-1021 Nieprawidłowe ograniczanie renderowanych warstw lub ramek interfejsu użytkownika](https://cwe.mitre.org/data/definitions/1021.html)

* [CWE-1022 Wykorzystywanie odnośnika internetowego do niezaufanego miejsca docelowego z dostępem do window.opener](https://cwe.mitre.org/data/definitions/1022.html)

* [CWE-1125 Nadmierna powierzchnia ataku](https://cwe.mitre.org/data/definitions/1125.html)
