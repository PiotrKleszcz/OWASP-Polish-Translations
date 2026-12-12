# A07:2025 Błędy uwierzytelniania ![icon](../assets/TOP_10_Icons_Final_Identification_and_Authentication_Failures.png){: style="height:80px;width:80px" align="right"}


## Informacje ogólne.

Błędy uwierzytelniania utrzymują się na siódmej pozycji, przy czym nazwę kategorii nieznacznie zmieniono, aby dokładniej odzwierciedlała 36 powiązanych z nią CWE. Pomimo korzyści wynikających ze stosowania ustandaryzowanych frameworków kategoria ta utrzymała siódme miejsce zajmowane od 2021 roku. Do istotnych CWE należą *CWE-259 Stosowanie hasła osadzonego bezpośrednio w kodzie*, *CWE-297: Nieprawidłowa walidacja certyfikatu w przypadku niezgodności nazwy hosta*, *CWE-287: Nieprawidłowe uwierzytelnianie*, *CWE-384: Session Fixation* oraz *CWE-798 Stosowanie poświadczeń osadzonych bezpośrednio w kodzie*.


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
   <td>36
   </td>
   <td>15,80%
   </td>
   <td>2,92%
   </td>
   <td>100,00%
   </td>
   <td>37,14%
   </td>
   <td>7,69
   </td>
   <td>4,44
   </td>
   <td>1 120 673
   </td>
   <td>7 147
   </td>
  </tr>
</table>



## Opis.

Podatność ta występuje, gdy atakujący jest w stanie wprowadzić system w błąd, powodując uznanie nieprawidłowego użytkownika za uprawnionego. Błędy uwierzytelniania mogą występować, jeżeli aplikacja:

* Umożliwia przeprowadzanie zautomatyzowanych ataków, takich jak Credential Stuffing, w których atakujący dysponuje pochodzącą z naruszenia bezpieczeństwa listą prawidłowych nazw użytkowników i haseł. W ostatnim czasie ten rodzaj ataku rozszerzono o hybrydowe ataki na hasła (hybrid credential stuffing), określane również jako Password Spraying, w których atakujący wykorzystuje warianty ujawnionych poświadczeń lub zmienia ich wartości w sposób przyrostowy w celu uzyskania dostępu, np. wypróbowując hasła Password1!, Password2!, Password3! itd.

* Umożliwia przeprowadzanie ataków Brute Force lub innych zautomatyzowanych ataków wykorzystujących skrypty, które nie są szybko blokowane.

* Zezwala na stosowanie domyślnych, słabych lub powszechnie znanych haseł, takich jak „Password1”, lub nazwy użytkownika „admin” z hasłem „admin”.

* Umożliwia użytkownikom tworzenie nowych kont z wykorzystaniem poświadczeń, o których wiadomo, że zostały ujawnione w wyniku naruszenia bezpieczeństwa.

* Umożliwia korzystanie ze słabych lub nieskutecznych procesów odzyskiwania poświadczeń i zapomnianych haseł, takich jak „odpowiedzi oparte na wiedzy”, których nie można skutecznie zabezpieczyć.

* Wykorzystuje magazyny danych przechowujące hasła w postaci jawnej, w postaci zaszyfrowanej lub w postaci skrótów generowanych za pomocą słabych funkcji haszujących (zob. [A04:2025 – Błędy kryptograficzne](https://owasp.org/Top10/2025/A04_2025-Cryptographic_Failures/)).

* Nie stosuje uwierzytelniania wieloskładnikowego lub stosuje je w sposób nieskuteczny.

* Umożliwia korzystanie ze słabych lub nieskutecznych mechanizmów zastępczych, gdy uwierzytelnianie wieloskładnikowe jest niedostępne.

* Ujawnia identyfikator sesji w adresie URL, ukrytym polu lub innym niezabezpieczonym miejscu dostępnym dla klienta.

* Ponownie wykorzystuje ten sam identyfikator sesji po pomyślnym zalogowaniu.

* Nie unieważnia prawidłowo sesji użytkownika lub tokenów uwierzytelniających (głównie tokenów logowania jednokrotnego (SSO)) podczas wylogowywania lub po okresie nieaktywności.

* Nie weryfikuje prawidłowo zakresu uprawnień i zamierzonego odbiorcy dostarczonych poświadczeń.

## Jak zapobiegać.

* Tam, gdzie jest to możliwe, wdrażaj i wymuszaj stosowanie uwierzytelniania wieloskładnikowego, aby zapobiegać zautomatyzowanym atakom Credential Stuffing, Brute Force oraz atakom polegającym na ponownym wykorzystywaniu skradzionych poświadczeń.

* Tam, gdzie jest to możliwe, zachęcaj do korzystania z menedżerów haseł i umożliwiaj ich stosowanie, aby pomagać użytkownikom w dokonywaniu lepszych wyborów dotyczących haseł.

* Nie dostarczaj ani nie wdrażaj oprogramowania zawierającego jakiekolwiek domyślne poświadczenia, szczególnie w przypadku użytkowników posiadających uprawnienia administracyjne.

* Wdróż mechanizmy wykrywania słabych haseł, np. sprawdzając nowe lub zmienione hasła względem listy 10 000 najgorszych haseł.

* Podczas tworzenia nowych kont i zmiany haseł sprawdzaj poświadczenia względem list poświadczeń, o których wiadomo, że zostały ujawnione w wyniku naruszenia bezpieczeństwa (np. korzystając z [haveibeenpwned.com](https://haveibeenpwned.com)).

* Dostosuj polityki dotyczące długości, złożoności i rotacji haseł do [wytycznych National Institute of Standards and Technology (NIST) 800-63b zawartych w sekcji 5.1.1](https://pages.nist.gov/800-63-3/sp800-63b.html#:~:text=5.1.1%20Memorized%20Secrets) dotyczących zapamiętywanych sekretów (Memorized Secrets) lub innych nowoczesnych polityk haseł opartych na dowodach.

* Nie wymuszaj okresowej zmiany haseł przez użytkowników, chyba że istnieje podejrzenie naruszenia bezpieczeństwa. W przypadku podejrzenia naruszenia bezpieczeństwa natychmiast wymuś zresetowanie haseł.

* Zapewnij utwardzenie mechanizmów rejestracji, odzyskiwania poświadczeń oraz ścieżek API pod kątem ataków polegających na enumeracji kont, stosując identyczne komunikaty niezależnie od wyniku operacji („Nieprawidłowa nazwa użytkownika lub hasło.”).

* Ograniczaj liczbę nieudanych prób logowania lub stopniowo zwiększaj opóźnienie między nimi, zwracając uwagę, aby nie doprowadzić do sytuacji odmowy usługi. Rejestruj wszystkie niepowodzenia i powiadamiaj administratorów w przypadku wykrycia lub podejrzenia ataków Credential Stuffing, Brute Force lub innych ataków.

* Korzystaj z bezpiecznego, wbudowanego mechanizmu zarządzania sesjami po stronie serwera, który po zalogowaniu generuje nowy losowy identyfikator sesji o wysokiej entropii. Identyfikatory sesji nie powinny znajdować się w adresach URL, powinny być bezpiecznie przechowywane w zabezpieczonych plikach cookie oraz unieważniane po wylogowaniu, przekroczeniu limitu czasu nieaktywności lub bezwzględnego limitu czasu trwania sesji.

* Najlepiej korzystaj z gotowego, zaufanego systemu obsługującego uwierzytelnianie, zarządzanie tożsamością i zarządzanie sesjami. Tam, gdzie jest to możliwe, przenoś to ryzyko poprzez zakup i wykorzystywanie utwardzonego i gruntownie przetestowanego systemu.

* Weryfikuj przeznaczenie dostarczonych poświadczeń, np. w przypadku JWT sprawdzaj deklaracje `aud` i `iss` oraz zakresy uprawnień.


## Przykładowe scenariusze ataków.

**Scenariusz nr 1:** Credential Stuffing, czyli wykorzystywanie list znanych kombinacji nazw użytkowników i haseł, jest obecnie bardzo powszechnym atakiem. W ostatnim czasie zaobserwowano, że atakujący zmieniają wartości haseł w sposób przyrostowy lub modyfikują je w inny sposób, wykorzystując typowe zachowania użytkowników. Przykładowo zmieniają „Winter2025” na „Winter2026” lub „ILoveMyDog6” na „ILoveMyDog7” albo „ILoveMyDog5”. Takie modyfikowanie haseł wykorzystywanych podczas prób logowania jest określane jako hybrydowy atak Credential Stuffing lub atak Password Spraying i może być jeszcze skuteczniejsze niż tradycyjna odmiana tego ataku. Jeżeli aplikacja nie wdraża mechanizmów ochrony przed zautomatyzowanymi zagrożeniami (atakami Brute Force, skryptami lub botami) lub atakami Credential Stuffing, może zostać wykorzystana jako wyrocznia haseł (password oracle) w celu ustalenia, czy poświadczenia są prawidłowe, i uzyskania nieautoryzowanego dostępu.

**Scenariusz nr 2:** Większość skutecznych ataków na mechanizmy uwierzytelniania wynika z dalszego stosowania haseł jako jedynego składnika uwierzytelniania. Wymagania dotyczące rotacji i złożoności haseł, niegdyś uznawane za najlepsze praktyki, skłaniają użytkowników zarówno do ponownego wykorzystywania haseł, jak i stosowania słabych haseł. Zgodnie z NIST 800-63 organizacjom zaleca się zaprzestanie stosowania tych praktyk oraz wymuszanie uwierzytelniania wieloskładnikowego we wszystkich istotnych systemach.

**Scenariusz nr 3:** Limity czasu trwania sesji aplikacji nie zostały prawidłowo zaimplementowane. Użytkownik korzysta z ogólnodostępnego komputera w celu uzyskania dostępu do aplikacji i zamiast wybrać opcję „wyloguj”, po prostu zamyka kartę przeglądarki i odchodzi. Innym przykładem jest sytuacja, w której sesji logowania jednokrotnego (Single Sign-On, SSO) nie można zakończyć za pomocą jednokrotnego wylogowania (Single Logout, SLO). Oznacza to, że jednokrotne zalogowanie zapewnia dostęp np. do klienta poczty elektronicznej, systemu obsługi dokumentów i komunikatora, lecz wylogowanie dotyczy wyłącznie aktualnie wykorzystywanego systemu. Jeżeli atakujący skorzysta z tej samej przeglądarki po tym, jak ofiara uzna, że pomyślnie się wylogowała, podczas gdy nadal pozostaje uwierzytelniona w niektórych aplikacjach, atakujący może uzyskać dostęp do jej konta. Ten sam problem może wystąpić w biurach i przedsiębiorstwach, gdy użytkownik nie zakończył prawidłowo korzystania z aplikacji przetwarzającej dane wrażliwe, a współpracownik uzyskał tymczasowy dostęp do odblokowanego komputera.

## Źródła.

* [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

* [OWASP Secure Coding Practices](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/stable-en/01-introduction/05-introduction)


## Lista powiązanych CWE

* [CWE-258 Puste hasło w pliku konfiguracyjnym](https://cwe.mitre.org/data/definitions/258.html)

* [CWE-259 Stosowanie hasła osadzonego bezpośrednio w kodzie](https://cwe.mitre.org/data/definitions/259.html)

* [CWE-287 Nieprawidłowe uwierzytelnianie](https://cwe.mitre.org/data/definitions/287.html)

* [CWE-288 Obejście uwierzytelniania przy użyciu alternatywnej ścieżki lub kanału](https://cwe.mitre.org/data/definitions/288.html)

* [CWE-289 Obejście uwierzytelniania przy użyciu alternatywnej nazwy](https://cwe.mitre.org/data/definitions/289.html)

* [CWE-290 Obejście uwierzytelniania poprzez podszywanie się (Spoofing)](https://cwe.mitre.org/data/definitions/290.html)

* [CWE-291 Poleganie na adresie IP podczas uwierzytelniania](https://cwe.mitre.org/data/definitions/291.html)

* [CWE-293 Wykorzystywanie pola Referer do uwierzytelniania](https://cwe.mitre.org/data/definitions/293.html)

* [CWE-294 Obejście uwierzytelniania poprzez przechwycenie i ponowne odtworzenie danych (Capture-replay)](https://cwe.mitre.org/data/definitions/294.html)

* [CWE-295 Nieprawidłowa walidacja certyfikatu](https://cwe.mitre.org/data/definitions/295.html)

* [CWE-297 Nieprawidłowa walidacja certyfikatu w przypadku niezgodności nazwy hosta](https://cwe.mitre.org/data/definitions/297.html)

* [CWE-298 Nieprawidłowa walidacja certyfikatu w przypadku niezgodności nazwy hosta](https://cwe.mitre.org/data/definitions/298.html)

* [CWE-299 Nieprawidłowa walidacja certyfikatu w przypadku niezgodności nazwy hosta](https://cwe.mitre.org/data/definitions/299.html)

* [CWE-300 Kanał dostępny dla podmiotu niebędącego punktem końcowym](https://cwe.mitre.org/data/definitions/300.html)

* [CWE-302 Obejście uwierzytelniania przy użyciu danych uznawanych za niezmienne](https://cwe.mitre.org/data/definitions/302.html)

* [CWE-303 Nieprawidłowa implementacja algorytmu uwierzytelniania](https://cwe.mitre.org/data/definitions/303.html)

* [CWE-304 Pominięcie krytycznego etapu uwierzytelniania](https://cwe.mitre.org/data/definitions/304.html)

* [CWE-305 Obejście uwierzytelniania poprzez wykorzystanie pierwotnego błędu](https://cwe.mitre.org/data/definitions/305.html)

* [CWE-306 Brak uwierzytelniania w przypadku funkcji krytycznej](https://cwe.mitre.org/data/definitions/306.html)

* [CWE-307 Nieprawidłowe ograniczanie nadmiernej liczby prób uwierzytelniania](https://cwe.mitre.org/data/definitions/307.html)

* [CWE-308 Stosowanie uwierzytelniania jednoskładnikowego](https://cwe.mitre.org/data/definitions/308.html)

* [CWE-309 Wykorzystywanie systemu haseł do podstawowego uwierzytelniania](https://cwe.mitre.org/data/definitions/309.html)

* [CWE-346 Błąd walidacji źródła](https://cwe.mitre.org/data/definitions/346.html)

* [CWE-350 Poleganie na odwrotnym rozwiązywaniu nazw DNS w przypadku operacji krytycznej dla bezpieczeństwa](https://cwe.mitre.org/data/definitions/350.html)

* [CWE-384 Session Fixation](https://cwe.mitre.org/data/definitions/384.html)

* [CWE-521 Słabe wymagania dotyczące haseł](https://cwe.mitre.org/data/definitions/521.html)

* [CWE-613 Niewystarczające mechanizmy wygasania sesji](https://cwe.mitre.org/data/definitions/613.html)

* [CWE-620 Niezweryfikowana zmiana hasła](https://cwe.mitre.org/data/definitions/620.html)

* [CWE-640 Słaby mechanizm odzyskiwania zapomnianego hasła](https://cwe.mitre.org/data/definitions/640.html)

* [CWE-798 Stosowanie poświadczeń osadzonych bezpośrednio w kodzie](https://cwe.mitre.org/data/definitions/798.html)

* [CWE-940 Nieprawidłowa weryfikacja źródła kanału komunikacyjnego](https://cwe.mitre.org/data/definitions/940.html)

* [CWE-941 Nieprawidłowo określone miejsce docelowe w kanale komunikacyjnym](https://cwe.mitre.org/data/definitions/941.html)

* [CWE-1390 Słabe uwierzytelnianie](https://cwe.mitre.org/data/definitions/1390.html)

* [CWE-1391 Stosowanie słabych poświadczeń](https://cwe.mitre.org/data/definitions/1391.html)

* [CWE-1392 Stosowanie domyślnych poświadczeń](https://cwe.mitre.org/data/definitions/1392.html)

* [CWE-1393 Stosowanie domyślnego hasła](https://cwe.mitre.org/data/definitions/1393.html)
