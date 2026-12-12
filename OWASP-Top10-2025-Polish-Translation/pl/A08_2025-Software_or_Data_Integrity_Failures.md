# A08:2025 Naruszenia integralności oprogramowania lub danych ![icon](../assets/TOP_10_Icons_Final_Software_and_Data_Integrity_Failures.png){: style="height:80px;width:80px" align="right"}

## Informacje ogólne.

Naruszenia integralności oprogramowania lub danych utrzymują się na ósmej pozycji, przy czym nazwę kategorii nieznacznie zmieniono w celu jej doprecyzowania z „Naruszenia integralności oprogramowania *i* danych”. Kategoria ta koncentruje się na nieprzestrzeganiu granic zaufania oraz braku weryfikacji integralności oprogramowania, kodu i artefaktów danych na niższym poziomie niż w przypadku naruszeń bezpieczeństwa łańcucha dostaw oprogramowania. Kategoria ta dotyczy przyjmowania założeń dotyczących aktualizacji oprogramowania i danych krytycznych bez weryfikowania ich integralności. Do istotnych CWE należą *CWE-829: Dołączanie funkcjonalności z niezaufanej strefy kontroli*, *CWE-915: Nieprawidłowo kontrolowana modyfikacja dynamicznie określanych atrybutów obiektu* oraz *CWE-502: Deserializacja niezaufanych danych*.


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
   <td>14
   </td>
   <td>8,98%
   </td>
   <td>2,75%
   </td>
   <td>78,52%
   </td>
   <td>45,49%
   </td>
   <td>7,11
   </td>
   <td>4,79
   </td>
   <td>501 327
   </td>
   <td>3 331
   </td>
  </tr>
</table>



## Opis.

Naruszenia integralności oprogramowania i danych dotyczą kodu oraz infrastruktury, które nie zapewniają ochrony przed traktowaniem nieprawidłowego lub niezaufanego kodu bądź danych jako zaufanych i prawidłowych. Przykładem jest sytuacja, w której aplikacja polega na wtyczkach, bibliotekach lub modułach pochodzących z niezaufanych źródeł, repozytoriów i sieci dostarczania treści (CDN). Niezabezpieczony potok CI/CD, który nie weryfikuje integralności otrzymywanego oprogramowania ani nie zapewnia możliwości weryfikacji integralności dostarczanego oprogramowania, może stwarzać ryzyko nieautoryzowanego dostępu, wprowadzenia niebezpiecznego lub złośliwego kodu bądź skompromitowania systemu. Innym przykładem jest potok CI/CD, który pobiera kod lub artefakty z niezaufanych źródeł lub nie weryfikuje ich przed użyciem (poprzez sprawdzenie podpisu lub zastosowanie podobnego mechanizmu), bądź występują oba te problemy. Ponadto wiele aplikacji oferuje obecnie funkcjonalność automatycznych aktualizacji, w ramach której aktualizacje są pobierane bez wystarczającej weryfikacji integralności i instalowane w uprzednio zaufanej aplikacji. Atakujący mogą potencjalnie przesłać własne aktualizacje, które następnie zostaną rozprowadzone i uruchomione we wszystkich instalacjach. Kolejnym przykładem jest sytuacja, w której obiekty lub dane są kodowane lub serializowane do struktury, którą atakujący może odczytywać i modyfikować, co prowadzi do podatności na niebezpieczną deserializację.


## Jak zapobiegać.



* Stosuj podpisy cyfrowe lub podobne mechanizmy w celu weryfikacji, czy oprogramowanie lub dane pochodzą z oczekiwanego źródła i nie zostały zmodyfikowane.
* Upewnij się, że biblioteki i zależności, takie jak te zarządzane za pomocą npm lub Maven, są pobierane wyłącznie z zaufanych repozytoriów. Jeżeli Twój profil ryzyka jest wyższy, rozważ utrzymywanie wewnętrznego, zweryfikowanego repozytorium o potwierdzonej wiarygodności.
* Upewnij się, że istnieje proces przeglądu zmian w kodzie i konfiguracji, aby zminimalizować prawdopodobieństwo wprowadzenia złośliwego kodu lub konfiguracji do potoku tworzenia oprogramowania.
* Upewnij się, że potok CI/CD zapewnia odpowiednią izolację, konfigurację i kontrolę dostępu w celu zachowania integralności kodu przechodzącego przez procesy budowania i wdrażania oprogramowania.
* Upewnij się, że niepodpisane lub niezaszyfrowane dane serializowane nie są odbierane od niezaufanych klientów, a następnie wykorzystywane bez zastosowania mechanizmu weryfikacji integralności lub podpisu cyfrowego umożliwiającego wykrycie manipulowania danymi serializowanymi lub ich ponownego odtworzenia.


## Przykładowe scenariusze ataków.

**Scenariusz nr 1 – Dołączanie funkcjonalności webowej z niezaufanego źródła:** Przedsiębiorstwo korzysta z usług zewnętrznego dostawcy w celu zapewnienia funkcjonalności wsparcia. Dla wygody stosuje mapowanie DNS z `myCompany.SupportProvider.com` na `support.myCompany.com`. Oznacza to, że wszystkie pliki cookie, w tym uwierzytelniające pliki cookie, ustawione w domenie `myCompany.com`, będą teraz przesyłane do dostawcy usług wsparcia. Każda osoba mająca dostęp do infrastruktury tego dostawcy może wykraść pliki cookie wszystkich użytkowników, którzy odwiedzili `support.myCompany.com`, i przeprowadzić atak polegający na przejęciu sesji.

**Scenariusz nr 2 – Aktualizacja bez podpisu cyfrowego:** Wiele domowych routerów, dekoderów, urządzeń z oprogramowaniem układowym i innych rozwiązań nie weryfikuje aktualizacji za pomocą podpisanego oprogramowania układowego. Niepodpisane oprogramowanie układowe coraz częściej staje się celem atakujących i można oczekiwać, że sytuacja będzie się pogarszać. Jest to poważny problem, ponieważ często nie istnieje inny mechanizm naprawczy niż wprowadzenie poprawki w przyszłej wersji i oczekiwanie na stopniowe wycofanie starszych wersji z eksploatacji.

**Scenariusz nr 3 – Wykorzystywanie pakietu z niezaufanego źródła:** Programista ma trudności ze znalezieniem zaktualizowanej wersji poszukiwanego pakietu, dlatego pobiera go nie za pośrednictwem standardowego, zaufanego menedżera pakietów, lecz z witryny internetowej. Pakiet nie jest podpisany, a zatem nie ma możliwości potwierdzenia jego integralności. Pakiet zawiera złośliwy kod.

**Scenariusz nr 4 – Niebezpieczna deserializacja:** Aplikacja React wywołuje zestaw mikrousług Spring Boot. Programiści stosujący programowanie funkcyjne starali się zapewnić niezmienność swojego kodu. Opracowane przez nich rozwiązanie polega na serializowaniu stanu użytkownika i przesyłaniu go w obu kierunkach przy każdym żądaniu. Atakujący zauważa sygnaturę obiektu Java „rO0” (w kodowaniu Base64) i wykorzystuje [Java Deserialization Scanner](https://github.com/federicodotta/Java-Deserialization-Scanner) w celu uzyskania możliwości zdalnego wykonania kodu na serwerze aplikacyjnym.

## Źródła.

* [OWASP Cheat Sheet: Software Supply Chain Security](https://cheatsheetseries.owasp.org/cheatsheets/Software_Supply_Chain_Security_Cheat_Sheet.html)
* [OWASP Cheat Sheet: Infrastructure as Code](https://cheatsheetseries.owasp.org/cheatsheets/Infrastructure_as_Code_Security_Cheat_Sheet.html)
* [OWASP Cheat Sheet: Deserialization](https://wiki.owasp.org/index.php/Deserialization_Cheat_Sheet)
* [SAFECode Software Integrity Controls](https://safecode.org/publication/SAFECode_Software_Integrity_Controls0610.pdf)
* [A 'Worst Nightmare' Cyberattack: The Untold Story Of The SolarWinds Hack](https://www.npr.org/2021/04/16/985439655/a-worst-nightmare-cyberattack-the-untold-story-of-the-solarwinds-hack)
* [CodeCov Bash Uploader Compromise](https://about.codecov.io/security-update)
* [Securing DevOps by Julien Vehent](https://www.manning.com/books/securing-devops)
* [Insecure Deserialization by Tenendo](https://tenendo.com/insecure-deserialization/)


## Lista powiązanych CWE

* [CWE-345 Niewystarczająca weryfikacja autentyczności danych](https://cwe.mitre.org/data/definitions/345.html)

* [CWE-353 Brak obsługi mechanizmu weryfikacji integralności](https://cwe.mitre.org/data/definitions/353.html)

* [CWE-426 Niezaufana ścieżka wyszukiwania](https://cwe.mitre.org/data/definitions/426.html)

* [CWE-427 Niekontrolowany element ścieżki wyszukiwania](https://cwe.mitre.org/data/definitions/427.html)

* [CWE-494 Pobieranie kodu bez weryfikacji integralności](https://cwe.mitre.org/data/definitions/494.html)

* [CWE-502 Deserializacja niezaufanych danych](https://cwe.mitre.org/data/definitions/502.html)

* [CWE-506 Osadzony złośliwy kod](https://cwe.mitre.org/data/definitions/506.html)

* [CWE-509 Samopowielający się złośliwy kod (wirus lub robak)](https://cwe.mitre.org/data/definitions/509.html)

* [CWE-565 Poleganie na plikach cookie bez walidacji i weryfikacji integralności](https://cwe.mitre.org/data/definitions/565.html)

* [CWE-784 Poleganie na plikach cookie bez walidacji i weryfikacji integralności podczas podejmowania decyzji dotyczącej bezpieczeństwa](https://cwe.mitre.org/data/definitions/784.html)

* [CWE-829 Dołączanie funkcjonalności z niezaufanej strefy kontroli](https://cwe.mitre.org/data/definitions/829.html)

* [CWE-830 Dołączanie funkcjonalności webowej z niezaufanego źródła](https://cwe.mitre.org/data/definitions/830.html)

* [CWE-915 Nieprawidłowo kontrolowana modyfikacja dynamicznie określanych atrybutów obiektu](https://cwe.mitre.org/data/definitions/915.html)

* [CWE-926 Nieprawidłowy eksport komponentów aplikacji Android](https://cwe.mitre.org/data/definitions/926.html)
