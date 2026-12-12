# A10:2025 Nieprawidłowa obsługa wyjątków i sytuacji błędnych ![icon](../assets/TOP_10_Icons_Final_Mishandling_of_Exceptional_Conditions.png){: style="height:80px;width:80px" align="right"}


## Informacje ogólne.

Nieprawidłowa obsługa wyjątków i sytuacji błędnych jest nową kategorią w 2025 roku. Kategoria ta obejmuje 24 CWE i koncentruje się na nieprawidłowej obsłudze błędów, błędach logicznych, pozostawaniu w stanie otwartym w przypadku awarii (fail-open) oraz innych powiązanych scenariuszach wynikających z nieprawidłowych warunków, które mogą wystąpić w systemach. Kategoria ta obejmuje niektóre CWE, które wcześniej były powiązane z niską jakością kodu. Było to dla nas zbyt ogólne ujęcie; naszym zdaniem ta bardziej szczegółowa kategoria zapewnia lepsze wskazówki.

Do istotnych CWE uwzględnionych w tej kategorii należą: *CWE-209 Generowanie komunikatu o błędzie zawierającego informacje wrażliwe, CWE-234 Brak obsługi brakującego parametru, CWE-274 Nieprawidłowa obsługa niewystarczających uprawnień, CWE-476 Dereferencja wskaźnika NULL* oraz *CWE-636 Brak bezpiecznego zachowania w przypadku awarii („fail-open”)*.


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
   <td>24
   </td>
   <td>20,67%
   </td>
   <td>2,95%
   </td>
   <td>100,00%
   </td>
   <td>37,95%
   </td>
   <td>7,11
   </td>
   <td>3,81
   </td>
   <td>769 581
   </td>
   <td>3 416
   </td>
  </tr>
</table>



## Opis.

Nieprawidłowa obsługa wyjątków i sytuacji błędnych w oprogramowaniu występuje, gdy programy nie potrafią zapobiegać nietypowym i nieprzewidywalnym sytuacjom, wykrywać ich ani odpowiednio na nie reagować, co prowadzi do awarii, nieoczekiwanego zachowania, a niekiedy również do powstawania podatności. Może to obejmować jeden lub więcej spośród następujących trzech problemów: aplikacja nie zapobiega wystąpieniu nietypowej sytuacji, nie identyfikuje jej w momencie wystąpienia lub reaguje na nią nieprawidłowo bądź nie reaguje wcale.



Wyjątki i sytuacje błędne mogą być spowodowane brakiem walidacji danych wejściowych, jej niską jakością lub niekompletnością, zbyt późną obsługą błędów na wyższym poziomie zamiast bezpośrednio w funkcjach, w których występują, nieoczekiwanymi stanami środowiska, takimi jak problemy z pamięcią, uprawnieniami lub siecią, niespójną obsługą wyjątków bądź całkowitym brakiem ich obsługi, co pozwala systemowi przejść do nieznanego i nieprzewidywalnego stanu. Za każdym razem, gdy aplikacja nie jest w stanie określić następnej instrukcji do wykonania, dochodzi do nieprawidłowej obsługi wyjątku lub sytuacji błędnej. Trudne do wykrycia błędy i wyjątki mogą przez długi czas zagrażać bezpieczeństwu całej aplikacji.



Nieprawidłowa obsługa wyjątków i sytuacji błędnych może prowadzić do powstawania wielu różnych podatności bezpieczeństwa,

takich jak błędy logiczne, przepełnienia, race conditions, oszukańcze transakcje lub problemy związane z pamięcią, stanem systemu, zasobami, zależnościami czasowymi, uwierzytelnianiem i autoryzacją. Tego rodzaju podatności mogą negatywnie wpływać na poufność, dostępność lub integralność systemu bądź jego danych, jak również na kilka z tych właściwości jednocześnie. Atakujący manipulują wadliwymi mechanizmami obsługi błędów aplikacji, aby wykorzystać tę podatność.


## Jak zapobiegać.

Aby prawidłowo obsługiwać wyjątki i sytuacje błędne, musimy uwzględniać takie sytuacje podczas planowania (zakładać najgorszy scenariusz). Musimy „przechwytywać” każdy możliwy błąd systemowy bezpośrednio w miejscu jego wystąpienia, a następnie go obsługiwać (co oznacza podjęcie skutecznych działań w celu rozwiązania problemu i przywrócenia prawidłowego działania). W ramach obsługi powinniśmy uwzględnić zgłoszenie błędu (aby poinformować użytkownika w zrozumiały sposób), zarejestrowanie zdarzenia oraz wygenerowanie alertu, jeżeli uznamy to za uzasadnione. Powinniśmy również wdrożyć globalny mechanizm obsługi wyjątków na wypadek przeoczenia jakiejkolwiek sytuacji. W idealnym przypadku dysponowalibyśmy również narzędziami lub funkcjonalnościami służącymi do monitorowania lub zapewniania obserwowalności, które wykrywałyby powtarzające się błędy lub wzorce wskazujące na trwający atak i mogłyby inicjować odpowiednie działania w zakresie reagowania, obrony lub blokowania. Może to pomóc w blokowaniu skryptów i botów ukierunkowanych na wykorzystywanie błędów w naszych mechanizmach obsługi błędów oraz w reagowaniu na ich działanie.



Przechwytywanie i obsługa wyjątków oraz sytuacji błędnych zapewniają, że infrastruktura bazowa naszych programów nie musi samodzielnie radzić sobie z nieprzewidywalnymi sytuacjami. Jeżeli znajdujesz się w trakcie wykonywania jakiejkolwiek transakcji, niezwykle istotne jest wycofanie wszystkich jej części i rozpoczęcie jej od nowa (określane również jako pozostawanie w stanie zamkniętym w przypadku awarii — fail-closed). Próba przywrócenia prawidłowego przebiegu transakcji w trakcie jej wykonywania często prowadzi do powstawania nieodwracalnych błędów.



Wszędzie, gdzie jest to możliwe, stosuj ograniczanie częstotliwości żądań, limity przydziału zasobów, ograniczanie przepustowości (throttling) oraz inne ograniczenia, aby przede wszystkim zapobiegać występowaniu wyjątków i sytuacji błędnych. W technologiach informacyjnych nic nie powinno pozostawać nieograniczone, ponieważ prowadzi to do braku odporności aplikacji, odmowy usługi, skutecznych ataków Brute Force oraz wyjątkowo wysokich rachunków za usługi chmurowe.

Rozważ, czy identyczne, powtarzające się błędy, których częstotliwość przekracza określony próg, powinny być przedstawiane wyłącznie w postaci statystyk wskazujących, jak często i w jakim przedziale czasowym występowały. Informacje te powinny być dołączane do pierwotnego komunikatu, aby nie zakłócać automatycznego rejestrowania zdarzeń i monitorowania, zob. [A09:2025 Błędy rejestrowania zdarzeń bezpieczeństwa i alertowania](A09_2025-Security_Logging_and_Alerting_Failures.md).

Ponadto powinniśmy stosować rygorystyczną walidację danych wejściowych (z sanityzacją lub escapowaniem potencjalnie niebezpiecznych znaków, które musimy akceptować), *scentralizowaną* obsługę błędów, rejestrowanie zdarzeń, monitorowanie i alertowanie oraz globalny mechanizm obsługi wyjątków. Jedna aplikacja nie powinna zawierać wielu funkcji służących do obsługi wyjątków i sytuacji błędnych — obsługa ta powinna odbywać się w jednym miejscu, za każdym razem w taki sam sposób. Powinniśmy również opracować wymagania bezpieczeństwa projektu uwzględniające wszystkie zalecenia zawarte w tej sekcji, przeprowadzać modelowanie zagrożeń lub przeglądy projektu pod kątem bezpieczeństwa w fazie projektowania naszych projektów, wykonywać przeglądy kodu lub analizę statyczną, a także przeprowadzać testy przeciążeniowe, wydajnościowe i penetracyjne końcowego systemu.



Jeżeli jest to możliwe, cała organizacja powinna obsługiwać wyjątki i sytuacje błędne w jednakowy sposób, ponieważ ułatwia to przegląd i audyt kodu pod kątem błędów w tym istotnym mechanizmie bezpieczeństwa.


## Przykładowe scenariusze ataków.

**Scenariusz nr 1:** Wyczerpanie zasobów wskutek nieprawidłowej obsługi wyjątków i sytuacji błędnych (odmowa usługi — Denial of Service, DoS) może wystąpić, gdy aplikacja przechwytuje wyjątki podczas przesyłania plików, lecz nie zwalnia później prawidłowo zasobów. Każdy kolejny wyjątek powoduje, że zasoby pozostają zablokowane lub w inny sposób niedostępne, aż do całkowitego ich wyczerpania.

**Scenariusz nr 2:** Ujawnienie danych wrażliwych wskutek nieprawidłowej obsługi błędów lub błędów bazy danych, powodujących ujawnienie użytkownikowi pełnego komunikatu o błędzie systemowym. Atakujący nadal wymusza występowanie błędów, aby wykorzystać wrażliwe informacje o systemie do przygotowania skuteczniejszego ataku SQL Injection. Dane wrażliwe zawarte w komunikatach o błędach wyświetlanych użytkownikowi służą do rozpoznania.

**Scenariusz nr 3:** Naruszenie spójności stanu podczas transakcji finansowych może zostać spowodowane przez atakującego przerywającego wieloetapową transakcję poprzez zakłócenia komunikacji sieciowej. Wyobraź sobie następującą kolejność operacji w ramach transakcji: obciążenie rachunku użytkownika, uznanie rachunku docelowego, zarejestrowanie transakcji. Jeżeli system nie wycofa prawidłowo całej transakcji (fail-closed) w przypadku wystąpienia błędu w trakcie jej wykonywania, atakujący może potencjalnie doprowadzić do wyczerpania środków na rachunku użytkownika. Może również wystąpić race condition umożliwiający atakującemu wielokrotne przesłanie środków na rachunek docelowy.


## Źródła.

OWASP MASVS‑RESILIENCE

- [OWASP Cheat Sheet: Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

- [OWASP Cheat Sheet: Error Handling](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html)

- [OWASP Application Security Verification Standard (ASVS): V16.5 Error Handling](https://github.com/OWASP/ASVS/blob/master/5.0/en/0x25-V16-Security-Logging-and-Error-Handling.md#v165-error-handling)

- [OWASP Testing Guide: 4.8.1 Testing for Error Handling](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/08-Testing_for_Error_Handling/01-Testing_For_Improper_Error_Handling)

* [Best practices for exceptions (Microsoft, .Net)](https://learn.microsoft.com/en-us/dotnet/standard/exceptions/best-practices-for-exceptions)

* [Clean Code and the Art of Exception Handling (Toptal)](https://www.toptal.com/developers/abap/clean-code-and-the-art-of-exception-handling)

* [General error handling rules (Google for Developers)](https://developers.google.com/tech-writing/error-messages/error-handling)

* [Rzeczywisty przykład nieprawidłowej obsługi sytuacji błędnej](https://www.firstreference.com/blog/human-error-and-internal-control-failures-cause-us62m-fine/)

## Lista powiązanych CWE
* [CWE-209	Generowanie komunikatu o błędzie zawierającego informacje wrażliwe](https://cwe.mitre.org/data/definitions/209.html)
* [CWE-215	Umieszczanie informacji wrażliwych w kodzie debugowania](https://cwe.mitre.org/data/definitions/215.html)
* [CWE-234	Brak obsługi brakującego parametru](https://cwe.mitre.org/data/definitions/234.html)
* [CWE-235	Nieprawidłowa obsługa dodatkowych parametrów](https://cwe.mitre.org/data/definitions/235.html)
* [CWE-248	Nieprzechwycony wyjątek](https://cwe.mitre.org/data/definitions/248.html)
* [CWE-252	Niesprawdzona wartość zwracana](https://cwe.mitre.org/data/definitions/252.html)
* [CWE-274	Nieprawidłowa obsługa niewystarczających uprawnień](https://cwe.mitre.org/data/definitions/274.html)
* [CWE-280	Nieprawidłowa obsługa niewystarczających uprawnień dostępu lub uprawnień systemowych](https://cwe.mitre.org/data/definitions/280.html)
* [CWE-369	Dzielenie przez zero](https://cwe.mitre.org/data/definitions/369.html)
* [CWE-390	Wykrycie sytuacji błędnej bez podjęcia działania](https://cwe.mitre.org/data/definitions/390.html)
* [CWE-391	Niesprawdzona sytuacja błędna](https://cwe.mitre.org/data/definitions/391.html)
* [CWE-394	Nieoczekiwany kod stanu lub wartość zwracana](https://cwe.mitre.org/data/definitions/394.html)
* [CWE-396	Deklaracja catch dla ogólnego typu wyjątku](https://cwe.mitre.org/data/definitions/396.html)
* [CWE-397	Deklaracja throws dla ogólnego typu wyjątku](https://cwe.mitre.org/data/definitions/397.html)
* [CWE-460	Nieprawidłowe zwalnianie zasobów po zgłoszeniu wyjątku](https://cwe.mitre.org/data/definitions/460.html)
* [CWE-476	Dereferencja wskaźnika NULL](https://cwe.mitre.org/data/definitions/476.html)
* [CWE-478	Brak przypadku domyślnego w wyrażeniu wielowarunkowym](https://cwe.mitre.org/data/definitions/478.html)
* [CWE-484	Pominięcie instrukcji break w instrukcji switch](https://cwe.mitre.org/data/definitions/484.html)
* [CWE-550	Komunikat o błędzie generowany przez serwer, zawierający informacje wrażliwe](https://cwe.mitre.org/data/definitions/550.html)
* [CWE-636	Brak bezpiecznego zachowania w przypadku awarii („fail-open”)](https://cwe.mitre.org/data/definitions/636.html)
* [CWE-703	Nieprawidłowe sprawdzanie lub obsługa wyjątków i sytuacji błędnych](https://cwe.mitre.org/data/definitions/703.html)
* [CWE-754	Nieprawidłowe sprawdzanie występowania nietypowych sytuacji, wyjątków lub sytuacji błędnych](https://cwe.mitre.org/data/definitions/754.html)
* [CWE-755	Nieprawidłowa obsługa wyjątków i sytuacji błędnych](https://cwe.mitre.org/data/definitions/755.html)
* [CWE-756	Brak niestandardowej strony błędu](https://cwe.mitre.org/data/definitions/756.html)
