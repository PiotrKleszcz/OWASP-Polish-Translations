# A05:2025 Wstrzykiwanie ![icon](../assets/TOP_10_Icons_Final_Injection.png){: style="height:80px;width:80px" align="right"}

## Informacje ogólne.

Wstrzykiwanie spadło o dwie pozycje, z trzeciego na piąte miejsce w rankingu, zachowując swoją pozycję względem kategorii A04:2025 – Błędy kryptograficzne oraz A06:2025 – Niebezpieczny projekt. Wstrzykiwanie jest jedną z najczęściej testowanych kategorii – 100% aplikacji przetestowano pod kątem przynajmniej jednej formy wstrzykiwania. Kategoria ta obejmuje 37 CWE i charakteryzuje się największą liczbą CVE spośród wszystkich kategorii. Obejmuje między innymi Cross-Site Scripting (XSS), o wysokiej częstotliwości występowania i niewielkim wpływie, z ponad 30 000 CVE, oraz wstrzykiwanie SQL (SQL Injection), o niskiej częstotliwości występowania i znacznym wpływie, z ponad 14 000 CVE. Bardzo duża liczba zgłoszonych CVE powiązanych z CWE-79 – Nieprawidłowa neutralizacja danych wejściowych podczas generowania strony internetowej (Cross-Site Scripting) – obniża średnią ważoną ocenę wpływu tej kategorii.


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
   <td>37
   </td>
   <td>13,77%
   </td>
   <td>3,08%
   </td>
   <td>100,00%
   </td>
   <td>42,93%
   </td>
   <td>7,15
   </td>
   <td>4,32
   </td>
   <td>1 404 249
   </td>
   <td>62 445
   </td>
  </tr>
</table>



## Opis.

Podatność na wstrzykiwanie to błąd aplikacji, który umożliwia przekazanie niezaufanych danych wejściowych użytkownika do interpretera (np. przeglądarki, bazy danych lub wiersza poleceń), powodując wykonanie przez interpreter części tych danych jako poleceń.

Aplikacja jest podatna na atak, gdy:

* Dane dostarczane przez użytkownika nie są walidowane, filtrowane ani sanityzowane przez aplikację.
* Dynamiczne zapytania lub nieparametryzowane wywołania bez escapowania uwzględniającego kontekst są przekazywane bezpośrednio do interpretera.
* Dane, które nie zostały poddane sanityzacji, są wykorzystywane w parametrach wyszukiwania mechanizmów mapowania obiektowo-relacyjnego (ORM) w celu uzyskania dodatkowych rekordów zawierających informacje wrażliwe.
* Potencjalnie złośliwe dane są wykorzystywane bezpośrednio lub łączone metodą konkatenacji. W dynamicznych zapytaniach, poleceniach lub procedurach składowanych struktura zapytania SQL lub polecenia występuje razem ze złośliwymi danymi.

Do najczęściej występujących form wstrzykiwania należą wstrzykiwanie SQL, NoSQL, poleceń systemu operacyjnego, wstrzykiwanie w mechanizmach mapowania obiektowo-relacyjnego (ORM), wstrzykiwanie LDAP oraz wstrzykiwanie w języku wyrażeń (Expression Language, EL) lub Object Graph Navigation Library (OGNL). Zasada działania jest identyczna w przypadku wszystkich interpreterów. Najskuteczniejszą metodą wykrywania tych podatności jest połączenie przeglądu kodu źródłowego z automatycznym testowaniem (w tym fuzzingiem) wszystkich parametrów, nagłówków, adresów URL, plików cookie oraz danych wejściowych w formatach JSON, SOAP i XML. Włączenie do potoku CI/CD narzędzi do statycznego (SAST), dynamicznego (DAST) i interaktywnego (IAST) testowania bezpieczeństwa aplikacji może również pomóc w identyfikowaniu podatności na wstrzykiwanie przed wdrożeniem w środowisku produkcyjnym.

Pokrewna klasa podatności na wstrzykiwanie stała się powszechna w dużych modelach językowych (LLM). Podatności te omówiono osobno w [OWASP LLM Top 10](https://genai.owasp.org/llm-top-10/), a w szczególności w kategorii [LLM01:2025 Wstrzykiwanie poleceń](https://genai.owasp.org/llmrisk/llm01-prompt-injection/).


## Jak zapobiegać.

Najskuteczniejszym sposobem zapobiegania wstrzykiwaniu jest oddzielenie danych od poleceń i zapytań:

* Preferowanym rozwiązaniem jest korzystanie z bezpiecznego API, które pozwala całkowicie uniknąć korzystania z interpretera, udostępnia parametryzowany interfejs lub umożliwia przejście na narzędzia do mapowania obiektowo-relacyjnego (ORM).
**Uwaga:** Nawet w przypadku stosowania parametryzacji procedury składowane mogą nadal powodować podatności na wstrzykiwanie SQL, jeżeli PL/SQL lub T-SQL łączy zapytania i dane metodą konkatenacji albo wykonuje złośliwe dane za pomocą EXECUTE IMMEDIATE lub exec().

Jeżeli oddzielenie danych od poleceń nie jest możliwe, można ograniczyć zagrożenia, stosując następujące techniki.

* Stosuj pozytywną walidację danych wejściowych po stronie serwera. Nie zapewnia ona pełnej ochrony, ponieważ wiele aplikacji wymaga obsługi znaków specjalnych, np. w polach tekstowych lub API przeznaczonych dla aplikacji mobilnych.
* W przypadku niewyeliminowanych zapytań dynamicznych stosuj escapowanie znaków specjalnych zgodnie ze składnią escapowania właściwą dla danego interpretera.
**Uwaga:** Elementy składni SQL, takie jak nazwy tabel, nazwy kolumn itp., nie mogą być poddawane escapowaniu, dlatego nazwy tych elementów dostarczane przez użytkownika stwarzają zagrożenie. Jest to częsty problem w oprogramowaniu do generowania raportów.

**Ostrzeżenie:** Techniki te wymagają analizowania składni i escapowania złożonych ciągów znaków, przez co są podatne na błędy i nieodporne na nawet niewielkie zmiany w systemie bazowym.

## Przykładowe scenariusze ataków.

**Scenariusz nr 1:** Aplikacja wykorzystuje niezaufane dane podczas konstruowania następującego podatnego wywołania SQL:

```
String query = "SELECT * FROM accounts WHERE custID='" + request.getParameter("id") + "'";
```

Atakujący modyfikuje wartość parametru „id” w przeglądarce, aby przesłać: `' OR '1'='1`. Na przykład:

```
http://example.com/app/accountView?id=' OR '1'='1
```

Zmienia to znaczenie zapytania, powodując zwrócenie wszystkich rekordów z tabeli accounts. Bardziej niebezpieczne ataki mogą prowadzić do modyfikowania lub usuwania danych, a nawet wywoływania procedur składowanych.

**Scenariusz nr 2:** Bezrefleksyjne zaufanie aplikacji do frameworków może prowadzić do tworzenia zapytań, które nadal są podatne. Przykładem jest Hibernate Query Language (HQL):

```
Query HQLQuery = session.createQuery("FROM accounts WHERE custID='" + request.getParameter("id") + "'");
```

Atakujący przekazuje: `' OR custID IS NOT NULL OR custID='`. Powoduje to ominięcie filtra i zwrócenie wszystkich kont. Chociaż HQL zawiera mniej niebezpiecznych funkcji niż bezpośrednie zapytania SQL, nadal umożliwia uzyskanie nieautoryzowanego dostępu do danych, jeżeli dane wejściowe użytkownika są łączone z zapytaniami metodą konkatenacji.

**Scenariusz nr 3:** Aplikacja przekazuje dane wejściowe użytkownika bezpośrednio do polecenia systemu operacyjnego:

```
String cmd = "nslookup " + request.getParameter("domain");
Runtime.getRuntime().exec(cmd);
```

Atakujący przekazuje `example.com; cat /etc/passwd`, aby wykonać dowolne polecenia na serwerze.

## Źródła.

* [OWASP Proactive Controls: Secure Database Access](https://owasp.org/www-project-proactive-controls/v3/en/c3-secure-database)
* [OWASP ASVS: V5 Input Validation and Encoding](https://owasp.org/www-project-application-security-verification-standard)
* [OWASP Testing Guide: SQL Injection,](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/05-Testing_for_SQL_Injection) [Command Injection](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/12-Testing_for_Command_Injection) oraz [ORM Injection](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/05.7-Testing_for_ORM_Injection)
* [OWASP Cheat Sheet: Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html)
* [OWASP Cheat Sheet: SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
* [OWASP Cheat Sheet: Injection Prevention in Java](https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet_in_Java.html)
* [OWASP Cheat Sheet: Query Parameterization](https://cheatsheetseries.owasp.org/cheatsheets/Query_Parameterization_Cheat_Sheet.html)
* [OWASP Automated Threats to Web Applications – OAT-014](https://owasp.org/www-project-automated-threats-to-web-applications/)
* [PortSwigger: Server-side template injection](https://portswigger.net/kb/issues/00101080_serversidetemplateinjection)
* [Awesome Fuzzing: lista zasobów dotyczących fuzzingu](https://github.com/secfigo/Awesome-Fuzzing)



## Lista powiązanych CWE

* [CWE-20 Nieprawidłowa walidacja danych wejściowych](https://cwe.mitre.org/data/definitions/20.html)

* [CWE-74 Nieprawidłowa neutralizacja elementów specjalnych w danych wyjściowych wykorzystywanych przez komponent podrzędny (Injection)](https://cwe.mitre.org/data/definitions/74.html)

* [CWE-76 Nieprawidłowa neutralizacja równoważnych elementów specjalnych](https://cwe.mitre.org/data/definitions/76.html)

* [CWE-77 Nieprawidłowa neutralizacja elementów specjalnych wykorzystywanych w poleceniu (Command Injection)](https://cwe.mitre.org/data/definitions/77.html)

* [CWE-78 Nieprawidłowa neutralizacja elementów specjalnych wykorzystywanych w poleceniu systemu operacyjnego (OS Command Injection)](https://cwe.mitre.org/data/definitions/78.html)

* [CWE-79 Nieprawidłowa neutralizacja danych wejściowych podczas generowania strony internetowej (Cross-Site Scripting)](https://cwe.mitre.org/data/definitions/79.html)

* [CWE-80 Nieprawidłowa neutralizacja znaczników HTML związanych ze skryptami na stronie internetowej (Basic XSS)](https://cwe.mitre.org/data/definitions/80.html)

* [CWE-83 Nieprawidłowa neutralizacja skryptów w atrybutach strony internetowej](https://cwe.mitre.org/data/definitions/83.html)

* [CWE-86 Nieprawidłowa neutralizacja niedozwolonych znaków w identyfikatorach na stronach internetowych](https://cwe.mitre.org/data/definitions/86.html)

* [CWE-88 Nieprawidłowa neutralizacja separatorów argumentów w poleceniu (Argument Injection)](https://cwe.mitre.org/data/definitions/88.html)

* [CWE-89 Nieprawidłowa neutralizacja elementów specjalnych wykorzystywanych w poleceniu SQL (SQL Injection)](https://cwe.mitre.org/data/definitions/89.html)

* [CWE-90 Nieprawidłowa neutralizacja elementów specjalnych wykorzystywanych w zapytaniu LDAP (LDAP Injection)](https://cwe.mitre.org/data/definitions/90.html)

* [CWE-91 Wstrzykiwanie XML (znane również jako Blind XPath Injection)](https://cwe.mitre.org/data/definitions/91.html)

* [CWE-93 Nieprawidłowa neutralizacja sekwencji CRLF (CRLF Injection)](https://cwe.mitre.org/data/definitions/93.html)

* [CWE-94 Nieprawidłowa kontrola generowania kodu (Code Injection)](https://cwe.mitre.org/data/definitions/94.html)

* [CWE-95 Nieprawidłowa neutralizacja dyrektyw w dynamicznie interpretowanym kodzie (Eval Injection)](https://cwe.mitre.org/data/definitions/95.html)

* [CWE-96 Nieprawidłowa neutralizacja dyrektyw w statycznie zapisanym kodzie (Static Code Injection)](https://cwe.mitre.org/data/definitions/96.html)

* [CWE-97 Nieprawidłowa neutralizacja dyrektyw Server-Side Includes (SSI) na stronie internetowej](https://cwe.mitre.org/data/definitions/97.html)

* [CWE-98 Nieprawidłowa kontrola nazwy pliku w instrukcji Include/Require w programie PHP (PHP Remote File Inclusion)](https://cwe.mitre.org/data/definitions/98.html)

* [CWE-99 Nieprawidłowa kontrola identyfikatorów zasobów (Resource Injection)](https://cwe.mitre.org/data/definitions/99.html)

* [CWE-103 Struts: niekompletna definicja metody validate()](https://cwe.mitre.org/data/definitions/103.html)

* [CWE-104 Struts: komponent Form Bean nie rozszerza klasy walidacji](https://cwe.mitre.org/data/definitions/104.html)

* [CWE-112 Brak walidacji XML](https://cwe.mitre.org/data/definitions/112.html)

* [CWE-113 Nieprawidłowa neutralizacja sekwencji CRLF w nagłówkach HTTP (HTTP Response Splitting)](https://cwe.mitre.org/data/definitions/113.html)

* [CWE-114 Kontrola procesów](https://cwe.mitre.org/data/definitions/114.html)

* [CWE-115 Nieprawidłowa interpretacja danych wyjściowych](https://cwe.mitre.org/data/definitions/115.html)

* [CWE-116 Nieprawidłowe kodowanie lub escapowanie danych wyjściowych](https://cwe.mitre.org/data/definitions/116.html)

* [CWE-129 Nieprawidłowa walidacja indeksu tablicy](https://cwe.mitre.org/data/definitions/129.html)

* [CWE-159 Nieprawidłowa obsługa niedozwolonego użycia elementów specjalnych](https://cwe.mitre.org/data/definitions/159.html)

* [CWE-470 Wykorzystywanie danych wejściowych kontrolowanych z zewnątrz do wyboru klas lub kodu (Unsafe Reflection)](https://cwe.mitre.org/data/definitions/470.html)

* [CWE-493 Krytyczna zmienna publiczna bez modyfikatora final](https://cwe.mitre.org/data/definitions/493.html)

* [CWE-500 Publiczne pole statyczne bez modyfikatora final](https://cwe.mitre.org/data/definitions/500.html)

* [CWE-564 Wstrzykiwanie SQL: Hibernate](https://cwe.mitre.org/data/definitions/564.html)

* [CWE-610 Kontrolowane z zewnątrz odwołanie do zasobu w innej strefie dostępu](https://cwe.mitre.org/data/definitions/610.html)

* [CWE-643 Nieprawidłowa neutralizacja danych w wyrażeniach XPath (XPath Injection)](https://cwe.mitre.org/data/definitions/643.html)

* [CWE-644 Nieprawidłowa neutralizacja składni skryptów w nagłówkach HTTP](https://cwe.mitre.org/data/definitions/644.html)

* [CWE-917 Nieprawidłowa neutralizacja elementów specjalnych wykorzystywanych w instrukcji języka wyrażeń (Expression Language Injection)](https://cwe.mitre.org/data/definitions/917.html)
