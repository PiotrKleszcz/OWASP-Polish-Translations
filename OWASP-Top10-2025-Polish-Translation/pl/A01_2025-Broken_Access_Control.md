#  A01:2025 Niewłaściwa kontrola dostępu ![icon](../assets/TOP_10_Icons_Final_Broken_Access_Control.png){: style="height:80px;width:80px" align="right"}



## Informacje ogólne.

Niewłaściwa kontrola dostępu utrzymuje pierwszą pozycję w zestawieniu Top Ten. W 100% przetestowanych aplikacji wykryto pewną formę nieprawidłowości w kontroli dostępu. Na szczególną uwagę zasługują *CWE-200: Ujawnienie informacji wrażliwych nieuprawnionemu podmiotowi*, *CWE-201: Ujawnienie informacji wrażliwych za pośrednictwem przesyłanych danych*, *CWE-918 Server-Side Request Forgery (SSRF)* oraz *CWE-352: Cross-Site Request Forgery (CSRF)*. Kategoria ta charakteryzuje się największą liczbą wystąpień w przekazanych danych oraz drugą co do wielkości liczbą powiązanych CVE.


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
   <td>40
   </td>
   <td>20,15%
   </td>
   <td>3,74%
   </td>
   <td>100,00%
   </td>
   <td>42,93%
   </td>
   <td>7,04
   </td>
   <td>3,84
   </td>
   <td>1 839 701
   </td>
   <td>32 654
   </td>
  </tr>
</table>



## Opis.

Kontrola dostępu egzekwuje politykę bezpieczeństwa, uniemożliwiając użytkownikom wykonywanie działań wykraczających poza przyznane im uprawnienia. Nieprawidłowości w jej działaniu prowadzą zazwyczaj do nieautoryzowanego ujawnienia informacji, modyfikacji lub zniszczenia wszystkich danych bądź wykonywania funkcji biznesowych wykraczających poza zakres uprawnień użytkownika. Do najczęściej występujących podatności związanych z kontrolą dostępu należą:



* Naruszenie zasady najmniejszych uprawnień, powszechnie określanej jako domyślna odmowa dostępu (deny by default), zgodnie z którą dostęp powinien być przyznawany wyłącznie określonym funkcjom, rolom lub użytkownikom, lecz w praktyce jest dostępny dla każdego.
* Omijanie mechanizmów kontroli dostępu poprzez modyfikowanie adresu URL (manipulowanie parametrami lub Forced Browsing), wewnętrznego stanu aplikacji albo strony HTML, bądź za pomocą narzędzia ataku, które modyfikuje żądania API.
* Umożliwienie przeglądania lub edytowania konta innego użytkownika poprzez podanie jego unikatowego identyfikatora (Insecure Direct Object References, IDOR).
* Udostępnienie API bez mechanizmów kontroli dostępu dla metod POST, PUT i DELETE.
* Eskalacja uprawnień. Wykonywanie działań jako użytkownik bez uprzedniego zalogowania się lub uzyskiwanie uprawnień wykraczających poza uprawnienia przewidziane dla zalogowanego użytkownika (np. dostępu administracyjnego).
* Manipulowanie metadanymi, np. ponowne wykorzystanie lub modyfikowanie tokena kontroli dostępu JSON Web Token (JWT), manipulowanie plikiem cookie lub ukrytym polem w celu eskalacji uprawnień bądź nadużywanie mechanizmu unieważniania JWT.
* Nieprawidłowa konfiguracja CORS umożliwiająca dostęp do API z nieautoryzowanych lub niezaufanych źródeł.
* Forced Browsing (odgadywanie adresów URL), umożliwiające nieuwierzytelnionemu użytkownikowi dostęp do stron wymagających uwierzytelnienia lub zwykłemu użytkownikowi dostęp do stron wymagających podwyższonych uprawnień.


## Jak zapobiegać.

Kontrola dostępu jest skuteczna wyłącznie wtedy, gdy została zaimplementowana w zaufanym kodzie po stronie serwera lub w bezserwerowych API (serverless API), gdzie atakujący nie może modyfikować mechanizmów weryfikacji dostępu ani metadanych.



* Z wyjątkiem zasobów publicznych domyślnie odmawiaj dostępu.
* Zaimplementuj mechanizmy kontroli dostępu jednokrotnie i wykorzystuj je ponownie w całej aplikacji, ograniczając również do minimum stosowanie Cross-Origin Resource Sharing (CORS).
* Mechanizmy kontroli dostępu na poziomie modelu powinny egzekwować własność rekordu, zamiast umożliwiać użytkownikom tworzenie, odczytywanie, aktualizowanie lub usuwanie dowolnych rekordów.
* Modele domenowe powinny egzekwować ograniczenia wynikające ze specyficznych wymagań biznesowych aplikacji.
* Wyłącz listowanie katalogów na serwerze webowym i upewnij się, że metadane plików (np. .git) oraz pliki kopii zapasowych nie znajdują się w katalogach głównych serwera webowego.
* Rejestruj niepowodzenia kontroli dostępu i w uzasadnionych przypadkach powiadamiaj administratorów (np. w przypadku powtarzających się niepowodzeń).
* Wprowadź ograniczenia częstotliwości żądań kierowanych do API i kontrolerów, aby zminimalizować szkody powodowane przez zautomatyzowane narzędzia ataku.
* Identyfikatory sesji stanowych powinny być unieważniane po stronie serwera po wylogowaniu użytkownika. Bezstanowe tokeny JWT powinny mieć krótki okres ważności, aby ograniczyć czas, w którym atakujący może je wykorzystać. W przypadku tokenów JWT o dłuższym okresie ważności rozważ stosowanie tokenów odświeżania oraz przestrzeganie standardów OAuth dotyczących odwoływania dostępu.
* Korzystaj ze sprawdzonych zestawów narzędzi lub wzorców zapewniających proste, deklaratywne mechanizmy kontroli dostępu.

Programiści oraz pracownicy odpowiedzialni za zapewnienie jakości (QA) powinni uwzględniać funkcjonalną kontrolę dostępu w testach jednostkowych i integracyjnych.


## Przykładowe scenariusze ataków.

**Scenariusz nr 1:** Aplikacja wykorzystuje niezweryfikowane dane w wywołaniu SQL uzyskującym dostęp do informacji o koncie:


```
pstmt.setString(1, request.getParameter("acct"));
ResultSet results = pstmt.executeQuery( );
```


Atakujący może po prostu zmodyfikować parametr „acct” w przeglądarce, aby przesłać dowolny numer konta. Jeżeli parametr nie zostanie prawidłowo zweryfikowany, atakujący może uzyskać dostęp do konta dowolnego użytkownika.


```
https://example.com/app/accountInfo?acct=notmyacct
```


**Scenariusz nr 2:** Atakujący po prostu wymusza na przeglądarce przejście pod określone adresy URL. Dostęp do strony administracyjnej wymaga uprawnień administratora.


```
https://example.com/app/getappInfo
https://example.com/app/admin_getappInfo
```


Jeżeli nieuwierzytelniony użytkownik może uzyskać dostęp do którejkolwiek z tych stron, stanowi to błąd bezpieczeństwa. Jeżeli użytkownik nieposiadający uprawnień administratora może uzyskać dostęp do strony administracyjnej, również stanowi to błąd bezpieczeństwa.

**Scenariusz nr 3:** Aplikacja implementuje wszystkie mechanizmy kontroli dostępu w swoim frontendzie. Chociaż kod JavaScript wykonywany w przeglądarce uniemożliwia atakującemu uzyskanie dostępu do `https://example.com/app/admin_getappInfo`, może on po prostu wykonać:


```
$ curl https://example.com/app/admin_getappInfo
```


z poziomu wiersza poleceń.


## Źródła.

* [OWASP Proactive Controls: C1: Implement Access Control](https://top10proactive.owasp.org/archive/2024/the-top-10/c1-accesscontrol/)
* [OWASP Application Security Verification Standard: V8 Authorization](https://github.com/OWASP/ASVS/blob/master/5.0/en/0x17-V8-Authorization.md)
* [OWASP Testing Guide: Authorization Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/README)
* [OWASP Cheat Sheet: Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
* [PortSwigger: Wykorzystywanie nieprawidłowej konfiguracji CORS](https://portswigger.net/blog/exploiting-cors-misconfigurations-for-bitcoins-and-bounties)
* [OAuth: Odwoływanie dostępu](https://www.oauth.com/oauth2-servers/listing-authorizations/revoking-access/)


## Lista powiązanych CWE

* [CWE-22 Niewłaściwe ograniczenie ścieżki do określonego katalogu (Path Traversal)](https://cwe.mitre.org/data/definitions/22.html)

* [CWE-23 Relative Path Traversal (Path Traversal z wykorzystaniem ścieżki względnej)](https://cwe.mitre.org/data/definitions/23.html)

* [CWE-36 Absolute Path Traversal (Path Traversal z wykorzystaniem ścieżki bezwzględnej)](https://cwe.mitre.org/data/definitions/36.html)

* [CWE-59 Nieprawidłowe rozwiązywanie dowiązań przed uzyskaniem dostępu do pliku (Link Following)](https://cwe.mitre.org/data/definitions/59.html)

* [CWE-61 Podążanie za dowiązaniami symbolicznymi w systemach UNIX (Symlink Following)](https://cwe.mitre.org/data/definitions/61.html)

* [CWE-65 Dowiązania twarde w systemie Windows (Windows Hard Link)](https://cwe.mitre.org/data/definitions/65.html)

* [CWE-200 Ujawnienie informacji wrażliwych nieuprawnionemu podmiotowi](https://cwe.mitre.org/data/definitions/200.html)

* [CWE-201 Ujawnienie informacji wrażliwych za pośrednictwem przesyłanych danych](https://cwe.mitre.org/data/definitions/201.html)

* [CWE-219 Przechowywanie plików zawierających dane wrażliwe w katalogu głównym serwera webowego](https://cwe.mitre.org/data/definitions/219.html)

* [CWE-276 Nieprawidłowe uprawnienia domyślne](https://cwe.mitre.org/data/definitions/276.html)

* [CWE-281 Nieprawidłowe zachowywanie uprawnień](https://cwe.mitre.org/data/definitions/281.html)

* [CWE-282 Nieprawidłowe zarządzanie własnością](https://cwe.mitre.org/data/definitions/282.html)

* [CWE-283 Brak weryfikacji własności](https://cwe.mitre.org/data/definitions/283.html)

* [CWE-284 Niewłaściwa kontrola dostępu](https://cwe.mitre.org/data/definitions/284.html)

* [CWE-285 Nieprawidłowa autoryzacja](https://cwe.mitre.org/data/definitions/285.html)

* [CWE-352 Cross-Site Request Forgery (CSRF)](https://cwe.mitre.org/data/definitions/352.html)

* [CWE-359 Ujawnienie prywatnych danych osobowych nieuprawnionemu podmiotowi](https://cwe.mitre.org/data/definitions/359.html)

* [CWE-377 Niebezpieczny plik tymczasowy](https://cwe.mitre.org/data/definitions/377.html)

* [CWE-379 Tworzenie pliku tymczasowego w katalogu z niebezpiecznymi uprawnieniami](https://cwe.mitre.org/data/definitions/379.html)

* [CWE-402 Przekazywanie prywatnych zasobów do nowej strefy dostępu (Resource Leak)](https://cwe.mitre.org/data/definitions/402.html)

* [CWE-424 Nieprawidłowa ochrona alternatywnej ścieżki dostępu](https://cwe.mitre.org/data/definitions/424.html)

* [CWE-425 Bezpośrednie żądanie (Forced Browsing)](https://cwe.mitre.org/data/definitions/425.html)

* [CWE-441 Niezamierzony serwer proxy lub pośrednik (Confused Deputy)](https://cwe.mitre.org/data/definitions/441.html)

* [CWE-497 Ujawnienie wrażliwych informacji systemowych w nieautoryzowanej strefie kontroli](https://cwe.mitre.org/data/definitions/497.html)

* [CWE-538 Umieszczanie informacji wrażliwych w pliku lub katalogu dostępnym z zewnątrz](https://cwe.mitre.org/data/definitions/538.html)

* [CWE-540 Umieszczanie informacji wrażliwych w kodzie źródłowym](https://cwe.mitre.org/data/definitions/540.html)

* [CWE-548 Ujawnienie informacji poprzez listowanie katalogów](https://cwe.mitre.org/data/definitions/548.html)

* [CWE-552 Pliki lub katalogi dostępne dla podmiotów zewnętrznych](https://cwe.mitre.org/data/definitions/552.html)

* [CWE-566 Ominięcie autoryzacji za pomocą klucza głównego SQL kontrolowanego przez użytkownika](https://cwe.mitre.org/data/definitions/566.html)

* [CWE-601 Przekierowanie URL do niezaufanej strony internetowej (Open Redirect)](https://cwe.mitre.org/data/definitions/601.html)

* [CWE-615 Umieszczanie informacji wrażliwych w komentarzach kodu źródłowego](https://cwe.mitre.org/data/definitions/615.html)

* [CWE-639 Ominięcie autoryzacji za pomocą klucza kontrolowanego przez użytkownika](https://cwe.mitre.org/data/definitions/639.html)

* [CWE-668 Udostępnienie zasobu w niewłaściwej strefie dostępu](https://cwe.mitre.org/data/definitions/668.html)

* [CWE-732 Nieprawidłowe przypisanie uprawnień do zasobu krytycznego](https://cwe.mitre.org/data/definitions/732.html)

* [CWE-749 Udostępnienie niebezpiecznej metody lub funkcji](https://cwe.mitre.org/data/definitions/749.html)

* [CWE-862 Brak autoryzacji](https://cwe.mitre.org/data/definitions/862.html)

* [CWE-863 Nieprawidłowa autoryzacja](https://cwe.mitre.org/data/definitions/863.html)

* [CWE-918 Server-Side Request Forgery (SSRF)](https://cwe.mitre.org/data/definitions/918.html)

* [CWE-922 Niebezpieczne przechowywanie informacji wrażliwych](https://cwe.mitre.org/data/definitions/922.html)

* [CWE-1275 Plik cookie zawierający dane wrażliwe z nieprawidłowym atrybutem SameSite](https://cwe.mitre.org/data/definitions/1275.html)
