# A04:2025 Błędy kryptograficzne ![icon](../assets/TOP_10_Icons_Final_Crypto_Failures.png){: style="height:80px;width:80px" align="right"}



## Informacje ogólne.

Kategoria ta spadła o dwie pozycje, zajmując obecnie czwarte miejsce. Obejmuje błędy związane z brakiem mechanizmów kryptograficznych, stosowaniem niewystarczająco silnych mechanizmów kryptograficznych, wyciekiem kluczy kryptograficznych oraz innymi powiązanymi problemami. Trzy spośród najczęściej występujących CWE w tej kategorii ryzyka dotyczą stosowania słabego generatora liczb pseudolosowych: *CWE-327 Stosowanie złamanego lub ryzykownego algorytmu kryptograficznego, CWE-331: Niewystarczająca entropia*, *CWE-1241: Stosowanie przewidywalnego algorytmu w generatorze liczb losowych* oraz *CWE-338 Stosowanie kryptograficznie słabego generatora liczb pseudolosowych (PRNG)*.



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
   <td>32
   </td>
   <td>13,77%
   </td>
   <td>3,80%
   </td>
   <td>100,00%
   </td>
   <td>47,74%
   </td>
   <td>7,23
   </td>
   <td>3,90
   </td>
   <td>1 665 348
   </td>
   <td>2 185
   </td>
  </tr>
</table>



## Opis.

Co do zasady wszystkie dane w tranzycie powinny być szyfrowane w [warstwie transportowej](https://en.wikipedia.org/wiki/Transport_layer) (czwartej [warstwie modelu OSI](https://en.wikipedia.org/wiki/OSI_model)). Wcześniejsze ograniczenia związane z wydajnością procesorów oraz zarządzaniem kluczami prywatnymi i certyfikatami zostały w znacznym stopniu przezwyciężone dzięki wyposażeniu procesorów w instrukcje przyspieszające szyfrowanie (np. [obsługa AES](https://en.wikipedia.org/wiki/AES_instruction_set)) oraz uproszczeniu zarządzania kluczami prywatnymi i certyfikatami przez usługi takie jak [LetsEncrypt.org](https://LetsEncrypt.org). Najwięksi dostawcy usług chmurowych oferują jeszcze ściślej zintegrowane usługi zarządzania certyfikatami, dostosowane do ich platform.

Oprócz zabezpieczenia warstwy transportowej ważne jest określenie, które dane wymagają szyfrowania w spoczynku, a które dodatkowego szyfrowania w tranzycie (w [warstwie aplikacji](https://en.wikipedia.org/wiki/Application_layer), siódmej warstwie modelu OSI). Przykładowo hasła, numery kart kredytowych, dokumentacja medyczna, dane osobowe i tajemnice przedsiębiorstwa wymagają dodatkowej ochrony, szczególnie jeżeli podlegają przepisom dotyczącym ochrony prywatności, takim jak unijne ogólne rozporządzenie o ochronie danych (RODO), lub regulacjom takim jak PCI Data Security Standard (PCI DSS). W odniesieniu do wszystkich takich danych należy rozważyć następujące kwestie:



* Czy domyślnie lub w starszym kodzie stosowane są przestarzałe bądź słabe algorytmy lub protokoły kryptograficzne?
* Czy wykorzystywane są domyślne klucze kryptograficzne, generowane są słabe klucze, klucze są ponownie wykorzystywane lub brakuje właściwego zarządzania kluczami i ich rotacji?
* Czy klucze kryptograficzne są zapisywane w repozytoriach kodu źródłowego?
* Czy szyfrowanie nie jest wymuszane, np. z powodu braku dyrektyw bezpieczeństwa lub nagłówków HTTP wykorzystywanych przez przeglądarkę?
* Czy otrzymany certyfikat serwera oraz jego łańcuch zaufania są prawidłowo weryfikowane?
* Czy wektory inicjujące są pomijane, ponownie wykorzystywane lub generowane w sposób, który nie zapewnia wystarczającego bezpieczeństwa dla danego trybu pracy algorytmu kryptograficznego? Czy stosowany jest niebezpieczny tryb pracy, taki jak ECB? Czy stosowane jest zwykłe szyfrowanie w sytuacji, gdy bardziej odpowiednie byłoby szyfrowanie uwierzytelnione?
* Czy hasła są wykorzystywane jako klucze kryptograficzne bez zastosowania funkcji wyprowadzania klucza na podstawie hasła?
* Czy wykorzystywane są źródła losowości, które nie zostały zaprojektowane z myślą o spełnianiu wymagań kryptograficznych? Nawet jeżeli wybrano odpowiednią funkcję, czy wymaga ona zasilenia generatora ziarnem przez programistę? Jeżeli nie, czy programista zastąpił wbudowany, bezpieczny mechanizm zasilania generatora ziarnem o niewystarczającej entropii lub nieprzewidywalności?
* Czy stosowane są przestarzałe funkcje skrótu, takie jak MD5 lub SHA1, bądź niekryptograficzne funkcje skrótu w sytuacjach, w których wymagane są kryptograficzne funkcje skrótu?
* Czy komunikaty o błędach kryptograficznych lub informacje pochodzące z kanałów bocznych mogą zostać wykorzystane w ataku, np. typu Padding Oracle?
* Czy możliwe jest wymuszenie zastosowania słabszego algorytmu kryptograficznego lub obejście stosowanego algorytmu?

Zob. odnośniki do ASVS: Kryptografia (V11), Bezpieczna komunikacja (V12) i Ochrona danych (V14).


## Jak zapobiegać.

Wykonaj co najmniej poniższe działania i zapoznaj się ze źródłami:



* Klasyfikuj i oznaczaj dane przetwarzane, przechowywane lub przesyłane przez aplikację. Określ, które dane są wrażliwe zgodnie z przepisami dotyczącymi ochrony prywatności, wymaganiami regulacyjnymi lub potrzebami biznesowymi.
* Przechowuj najbardziej wrażliwe klucze w sprzętowym module bezpieczeństwa (HSM), dostępnym lokalnie lub w chmurze.
* W miarę możliwości korzystaj ze sprawdzonych i zaufanych implementacji algorytmów kryptograficznych.
* Nie przechowuj danych wrażliwych bez uzasadnionej potrzeby. Usuwaj je tak szybko, jak to możliwe, lub stosuj tokenizację zgodną z PCI DSS, a nawet skracanie danych. Dane, które nie są przechowywane, nie mogą zostać skradzione.
* Upewnij się, że wszystkie dane wrażliwe w spoczynku są szyfrowane.
* Zapewnij stosowanie aktualnych i silnych standardowych algorytmów, protokołów i kluczy oraz właściwe zarządzanie kluczami.
* Szyfruj wszystkie dane w tranzycie, stosując wyłącznie protokoły TLS w wersji 1.2 lub nowszej, z zestawami szyfrów zapewniającymi utajnianie z wyprzedzeniem (forward secrecy, FS). Wycofaj obsługę szyfrów wykorzystujących tryb łańcuchowego wiązania bloków (CBC) i zapewnij obsługę kwantowych algorytmów wymiany kluczy. W przypadku HTTPS wymuszaj szyfrowanie za pomocą HTTP Strict Transport Security (HSTS). Zweryfikuj wszystkie te ustawienia za pomocą odpowiedniego narzędzia.
* Wyłącz przechowywanie w pamięci podręcznej odpowiedzi zawierających dane wrażliwe. Dotyczy to pamięci podręcznej CDN, serwera webowego oraz wszelkich mechanizmów pamięci podręcznej aplikacji (np. Redis).
* Stosuj wymagane mechanizmy bezpieczeństwa zgodnie z klasyfikacją danych.
* Nie stosuj nieszyfrowanych protokołów, takich jak FTP i STARTTLS. Unikaj wykorzystywania SMTP do przesyłania danych poufnych.
* Przechowuj hasła z wykorzystaniem silnych, adaptacyjnych funkcji haszujących z solą i współczynnikiem kosztu obliczeniowego (współczynnikiem opóźnienia), takich jak Argon2, yescrypt, scrypt lub PBKDF2-HMAC-SHA-512. W przypadku systemów starszej generacji wykorzystujących bcrypt zapoznaj się z dodatkowymi zaleceniami zawartymi w [OWASP Cheat Sheet: Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html).
* Wektory inicjujące muszą być dobierane odpowiednio do trybu pracy algorytmu kryptograficznego. Może to oznaczać konieczność wykorzystania kryptograficznie bezpiecznego generatora liczb pseudolosowych (CSPRNG). W przypadku trybów wymagających wartości nonce wektor inicjujący (IV) nie musi być generowany przez CSPRNG. W żadnym przypadku nie należy wykorzystywać tego samego IV dwukrotnie z tym samym kluczem.
* Zawsze stosuj szyfrowanie uwierzytelnione zamiast zwykłego szyfrowania.
* Klucze powinny być generowane w sposób kryptograficznie losowy i przechowywane w pamięci jako tablice bajtów. Jeżeli wykorzystywane jest hasło, musi ono zostać przekształcone w klucz za pomocą odpowiedniej funkcji wyprowadzania klucza na podstawie hasła.
* Upewnij się, że tam, gdzie jest to wymagane, wykorzystywana jest losowość kryptograficzna oraz że generator nie został zasilony przewidywalnym ziarnem lub ziarnem o niskiej entropii. Większość nowoczesnych API nie wymaga od programisty samodzielnego zasilania CSPRNG ziarnem w celu zapewnienia jego bezpieczeństwa.
* Unikaj przestarzałych funkcji kryptograficznych, metod tworzenia bloków i schematów dopełnienia, takich jak MD5, SHA1, tryb łańcuchowego wiązania bloków (CBC) i PKCS #1 v1.5.
* Upewnij się, że ustawienia i konfiguracje spełniają wymagania bezpieczeństwa, poddając je przeglądowi przez specjalistów ds. bezpieczeństwa, wykorzystując narzędzia przeznaczone do tego celu lub łącząc obie metody.
* Już teraz rozpocznij przygotowania do wdrożenia kryptografii postkwantowej (PQC), zob. odnośnik do ENISA, aby systemy wysokiego ryzyka były bezpieczne najpóźniej do końca 2030 roku.


## Przykładowe scenariusze ataków.

**Scenariusz nr 1**: Strona internetowa nie wykorzystuje lub nie wymusza TLS na wszystkich stronach bądź obsługuje słabe mechanizmy szyfrowania. Atakujący monitoruje ruch sieciowy (np. w niezabezpieczonej sieci bezprzewodowej), wymusza zmianę protokołu połączenia z HTTPS na HTTP, przechwytuje żądania i wykrada plik cookie sesji użytkownika. Następnie ponownie wykorzystuje ten plik cookie i przejmuje uwierzytelnioną sesję użytkownika, uzyskując dostęp do jego prywatnych danych lub możliwość ich modyfikowania. Zamiast tego atakujący może zmodyfikować wszystkie przesyłane dane, np. zmienić odbiorcę przelewu pieniężnego.

**Scenariusz nr 2**: Baza danych haseł wykorzystuje skróty bez soli lub skróty generowane za pomocą prostych funkcji skrótu do przechowywania haseł wszystkich użytkowników. Podatność w mechanizmie przesyłania plików umożliwia atakującemu pozyskanie bazy danych haseł. Wszystkie skróty bez soli mogą zostać złamane przy użyciu tablicy tęczowej (rainbow table) zawierającej wcześniej obliczone skróty. Skróty generowane za pomocą prostych lub szybkich funkcji skrótu mogą zostać złamane przy użyciu procesorów graficznych (GPU), nawet jeżeli zastosowano sól.


## Źródła.



* [OWASP Proactive Controls: C2: Use Cryptography to Protect Data ](https://top10proactive.owasp.org/archive/2024/the-top-10/c2-crypto/)
* [OWASP Application Security Verification Standard (ASVS): ](https://owasp.org/www-project-application-security-verification-standard) [V11,](https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x20-V11-Cryptography.md) [12, ](https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x21-V12-Secure-Communication.md) [14](https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x23-V14-Data-Protection.md)
* [OWASP Cheat Sheet: Transport Layer Protection](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html)
* [OWASP Cheat Sheet: User Privacy Protection](https://cheatsheetseries.owasp.org/cheatsheets/User_Privacy_Protection_Cheat_Sheet.html)
* [OWASP Cheat Sheet: Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
* [OWASP Cheat Sheet: Cryptographic Storage](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
* [OWASP Cheat Sheet: HSTS](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Strict_Transport_Security_Cheat_Sheet.html)
* [OWASP Testing Guide: Testing for weak cryptography](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/09-Testing_for_Weak_Cryptography/README)
* [ENISA: A Coordinated Implementation Roadmap for the Transition to Post-Quantum Cryptography](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography)
* [NIST Releases First 3 Finalized Post-Quantum Encryption Standards](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards)


## Lista powiązanych CWE

* [CWE-261 Słabe kodowanie haseł](https://cwe.mitre.org/data/definitions/261.html)

* [CWE-296 Nieprawidłowa weryfikacja łańcucha zaufania certyfikatu](https://cwe.mitre.org/data/definitions/296.html)

* [CWE-319 Przesyłanie informacji wrażliwych w postaci jawnej](https://cwe.mitre.org/data/definitions/319.html)

* [CWE-320 Błędy zarządzania kluczami (niedozwolone)](https://cwe.mitre.org/data/definitions/320.html)

* [CWE-321 Stosowanie klucza kryptograficznego osadzonego bezpośrednio w kodzie](https://cwe.mitre.org/data/definitions/321.html)

* [CWE-322 Wymiana kluczy bez uwierzytelniania podmiotów](https://cwe.mitre.org/data/definitions/322.html)

* [CWE-323 Ponowne wykorzystywanie tej samej pary nonce i klucza podczas szyfrowania](https://cwe.mitre.org/data/definitions/323.html)

* [CWE-324 Stosowanie klucza po upływie jego okresu ważności](https://cwe.mitre.org/data/definitions/324.html)

* [CWE-325 Pominięcie wymaganego etapu operacji kryptograficznej](https://cwe.mitre.org/data/definitions/325.html)

* [CWE-326 Niewystarczająca siła szyfrowania](https://cwe.mitre.org/data/definitions/326.html)

* [CWE-327 Stosowanie złamanego lub ryzykownego algorytmu kryptograficznego](https://cwe.mitre.org/data/definitions/327.html)

* [CWE-328 Odwracalny skrót jednokierunkowy](https://cwe.mitre.org/data/definitions/328.html)

* [CWE-329 Brak losowego wektora inicjującego (IV) w trybie CBC](https://cwe.mitre.org/data/definitions/329.html)

* [CWE-330 Stosowanie wartości o niewystarczającym stopniu losowości](https://cwe.mitre.org/data/definitions/330.html)

* [CWE-331 Niewystarczająca entropia](https://cwe.mitre.org/data/definitions/331.html)

* [CWE-332 Niewystarczająca entropia w PRNG](https://cwe.mitre.org/data/definitions/332.html)

* [CWE-334 Mała przestrzeń wartości losowych](https://cwe.mitre.org/data/definitions/334.html)

* [CWE-335 Nieprawidłowe stosowanie ziaren w generatorze liczb pseudolosowych (PRNG)](https://cwe.mitre.org/data/definitions/335.html)

* [CWE-336 Stosowanie tego samego ziarna w generatorze liczb pseudolosowych (PRNG)](https://cwe.mitre.org/data/definitions/336.html)

* [CWE-337 Przewidywalne ziarno w generatorze liczb pseudolosowych (PRNG)](https://cwe.mitre.org/data/definitions/337.html)

* [CWE-338 Stosowanie kryptograficznie słabego generatora liczb pseudolosowych (PRNG)](https://cwe.mitre.org/data/definitions/338.html)

* [CWE-340 Generowanie przewidywalnych liczb lub identyfikatorów](https://cwe.mitre.org/data/definitions/340.html)

* [CWE-342 Możliwość dokładnego przewidzenia wartości na podstawie poprzednich wartości](https://cwe.mitre.org/data/definitions/342.html)

* [CWE-347 Nieprawidłowa weryfikacja podpisu kryptograficznego](https://cwe.mitre.org/data/definitions/347.html)

* [CWE-523 Niezabezpieczone przesyłanie poświadczeń](https://cwe.mitre.org/data/definitions/523.html)

* [CWE-757 Wybór mniej bezpiecznego algorytmu podczas negocjacji (Algorithm Downgrade)](https://cwe.mitre.org/data/definitions/757.html)

* [CWE-759 Stosowanie jednokierunkowej funkcji skrótu bez soli](https://cwe.mitre.org/data/definitions/759.html)

* [CWE-760 Stosowanie jednokierunkowej funkcji skrótu z przewidywalną solą](https://cwe.mitre.org/data/definitions/760.html)

* [CWE-780 Stosowanie algorytmu RSA bez OAEP](https://cwe.mitre.org/data/definitions/780.html)

* [CWE-916 Stosowanie funkcji haszowania haseł o niewystarczającym koszcie obliczeniowym](https://cwe.mitre.org/data/definitions/916.html)

* [CWE-1240 Stosowanie prymitywu kryptograficznego o ryzykownej implementacji](https://cwe.mitre.org/data/definitions/1240.html)

* [CWE-1241 Stosowanie przewidywalnego algorytmu w generatorze liczb losowych](https://cwe.mitre.org/data/definitions/1241.html)
