---

layout: col-sidebar
title: "M2: Niedostateczne bezpieczeństwo łańcucha dostaw"
---

# Źródła zagrożeń

**Zależne od aplikacji**

Atakujący może manipulować funkcjonalnością aplikacji, wykorzystując podatności w łańcuchu dostaw aplikacji mobilnej. Na przykład może umieścić złośliwy kod w bazie kodu aplikacji mobilnej lub zmodyfikować kod podczas procesu budowania, aby wprowadzić backdoory, oprogramowanie szpiegujące lub inny złośliwy kod.

Może to umożliwić atakującemu kradzież danych, szpiegowanie użytkowników lub przejęcie kontroli nad urządzeniem mobilnym. Ponadto atakujący może wykorzystać podatności związane z bibliotekami oprogramowania podmiotów trzecich, zestawami narzędzi programistycznych (SDK), dostawcami lub danymi uwierzytelniającymi zapisanymi na stałe w kodzie, aby uzyskać dostęp do aplikacji mobilnej lub serwerów backendowych.

Może to prowadzić do nieautoryzowanego dostępu do danych lub manipulowania nimi, odmowy usługi (DoS) bądź całkowitego przejęcia kontroli nad aplikacją lub urządzeniem mobilnym.

# Wektory ataku

**Możliwość wykorzystania: ŚREDNIA**

Istnieje wiele sposobów wykorzystania podatności wynikających z niedostatecznego bezpieczeństwa łańcucha dostaw. Na przykład osoba stanowiąca zagrożenie wewnętrzne lub atakujący może wstrzyknąć złośliwy kod na etapie tworzenia aplikacji, a następnie skompromitować klucze do podpisywania aplikacji lub certyfikaty, aby podpisać złośliwy kod jako zaufany.

Innym sposobem jest wykorzystanie przez atakującego podatności w bibliotekach lub komponentach podmiotów trzecich używanych w aplikacji.

# Słaby punkt bezpieczeństwa

**Powszechność: CZĘSTA**

**Wykrywalność: TRUDNA**

Podatności wynikające z niedostatecznego bezpieczeństwa łańcucha dostaw powstają wskutek braku praktyk bezpiecznego tworzenia kodu oraz niewystarczających przeglądów kodu i testów, co prowadzi do wprowadzenia podatności do aplikacji.

Inne przyczyny występowania podatności związanych z niedostatecznym bezpieczeństwem łańcucha dostaw obejmują niewystarczająco lub niewłaściwie zabezpieczone procesy podpisywania i dystrybucji aplikacji, słabe punkty komponentów lub bibliotek oprogramowania podmiotów trzecich, niewystarczające mechanizmy bezpieczeństwa dotyczące danych, szyfrowania i przechowywania danych lub narażanie danych wrażliwych na nieautoryzowany dostęp.

# Wpływ techniczny

**Wpływ: POWAŻNY**

Jeżeli atakujący skutecznie wykorzysta niedostateczne bezpieczeństwo łańcucha dostaw, konsekwencje techniczne mogą być poważne. Konkretne konsekwencje techniczne zależą od charakteru wykorzystania podatności, ale mogą obejmować:

**Naruszenie bezpieczeństwa danych:** Atakujący może ukraść dane wrażliwe, takie jak dane uwierzytelniające wykorzystywane do logowania, dane osobowe lub informacje finansowe. Naruszenie bezpieczeństwa danych może mieć długotrwałe konsekwencje dla osób nim dotkniętych, takie jak kradzież tożsamości lub oszustwa finansowe.

**Infekcja złośliwym oprogramowaniem:** Atakujący może wprowadzić złośliwe oprogramowanie do aplikacji mobilnej, które może zainfekować urządzenie użytkownika i wykradać dane lub wykonywać złośliwe działania. Złośliwe oprogramowanie może być trudne do wykrycia i usunięcia oraz może spowodować znaczne szkody w urządzeniu użytkownika i jego danych.

**Nieautoryzowany dostęp:** Atakujący może uzyskać dostęp do serwera aplikacji mobilnej lub urządzenia użytkownika i wykonywać nieautoryzowane działania, takie jak modyfikowanie lub usuwanie danych. Może to skutkować utratą danych, zakłóceniem działania usługi lub innymi problemami technicznymi.

**Kompromitacja systemu:** Atakujący może skompromitować cały system aplikacji mobilnej, co może prowadzić do całkowitej utraty kontroli nad systemem. Może to skutkować wyłączeniem aplikacji, znaczną utratą danych oraz długotrwałymi szkodami wizerunkowymi dla twórcy aplikacji mobilnej.

# Wpływ biznesowy

**Wpływ: POWAŻNY**

Jeżeli atakujący skutecznie wykorzysta niedostateczne bezpieczeństwo łańcucha dostaw, konsekwencje biznesowe mogą być znaczące. Konkretne konsekwencje biznesowe zależą od charakteru wykorzystania podatności, wielkości organizacji, branży oraz jej ogólnego poziomu bezpieczeństwa, ale mogą obejmować:

**Straty finansowe:** Organizacja może ponieść straty finansowe w wyniku ataku, takie jak koszty badania naruszenia, powiadamiania osób nim dotkniętych lub zawierania ugód sądowych i pozasądowych. Organizacja może również utracić przychody, jeżeli klienci stracą zaufanie do aplikacji mobilnej i przestaną z niej korzystać.

**Szkody wizerunkowe:** Organizacja może ponieść szkody wizerunkowe w wyniku ataku, co może prowadzić do długotrwałego uszczerbku dla marki organizacji oraz osłabienia zaufania klientów. Może to skutkować zmniejszeniem przychodów i trudnościami w pozyskiwaniu nowych klientów.

**Konsekwencje prawne i regulacyjne:** Organizacja może ponieść konsekwencje prawne i regulacyjne w wyniku ataku, takie jak kary finansowe, pozwy sądowe lub postępowania prowadzone przez organy państwowe. Konsekwencje te mogą skutkować znacznymi stratami finansowymi i szkodami wizerunkowymi dla organizacji.

**Zakłócenie funkcjonowania łańcucha dostaw:** Atak może zakłócić funkcjonowanie łańcucha dostaw organizacji i prowadzić do opóźnień lub przerw w dostarczaniu towarów lub świadczeniu usług. Może to skutkować stratami finansowymi i szkodami wizerunkowymi dla organizacji.

# Czy moja aplikacja jest podatna na zagrożenie „Niedostateczne bezpieczeństwo łańcucha dostaw”?

Możesz być narażony na podatności wynikające z niedostatecznego bezpieczeństwa łańcucha dostaw, szczególnie jeżeli korzystasz z aplikacji mobilnych tworzonych przez programistów podmiotów trzecich lub polegasz na bibliotekach i komponentach podmiotów trzecich. Podatności te mogą wynikać z różnych przyczyn, takich jak:

**Brak zabezpieczeń komponentów podmiotów trzecich:** Komponenty podmiotów trzecich, takie jak biblioteki lub frameworki, mogą zawierać podatności, które mogą zostać wykorzystane przez atakujących. Jeżeli twórca aplikacji mobilnej nie weryfikuje odpowiednio komponentów podmiotów trzecich lub nie aktualizuje ich na bieżąco, aplikacja może być podatna na ataki.

**Zagrożenia ze strony osób wewnątrz organizacji działających w złej wierze:** Osoby działające w złej wierze, takie jak programista lub dostawca, mogą celowo wprowadzać podatności do aplikacji mobilnej. Może to nastąpić, jeżeli twórca aplikacji nie wdroży odpowiednich mechanizmów bezpieczeństwa i monitorowania procesów łańcucha dostaw.

**Niedostateczne testowanie i walidacja:** Jeżeli twórca aplikacji mobilnej nie przeprowadza jej dokładnych testów, aplikacja może być podatna na ataki. Twórca aplikacji może również zaniedbać walidację bezpieczeństwa procesów łańcucha dostaw, co prowadzi do występowania podatności w aplikacji.

**Brak świadomości zagrożeń związanych z bezpieczeństwem:** Jeżeli twórca aplikacji mobilnej nie posiada odpowiedniej świadomości zagrożeń związanych z bezpieczeństwem, może nie wdrożyć niezbędnych mechanizmów bezpieczeństwa zapobiegających atakom na łańcuch dostaw.

# Jak zapobiegać zagrożeniom wynikającym z niedostatecznego bezpieczeństwa łańcucha dostaw?

* Stosuj praktyki bezpiecznego tworzenia kodu, przeprowadzaj przeglądy kodu i testy w całym cyklu życia wytwarzania aplikacji mobilnej, aby identyfikować podatności i ograniczać związane z nimi zagrożenia.
* Zapewnij bezpieczne procesy podpisywania i dystrybucji aplikacji, aby uniemożliwić atakującym podpisywanie i dystrybucję złośliwego kodu.
* Korzystaj wyłącznie z zaufanych i zweryfikowanych bibliotek lub komponentów podmiotów trzecich, aby ograniczyć ryzyko występowania podatności.
* Ustanów mechanizmy bezpieczeństwa dotyczące aktualizacji, poprawek i wydań aplikacji, aby zapobiegać wykorzystywaniu podatności w aplikacji przez atakujących.
* Monitoruj i wykrywaj incydenty bezpieczeństwa łańcucha dostaw za pomocą testów bezpieczeństwa, skanowania lub innych technik, aby wykrywać incydenty i reagować na nie w odpowiednim czasie.

# Przykładowe scenariusze ataków

**Scenariusz nr 1** Wstrzyknięcie złośliwego oprogramowania

Atakujący wstrzykuje złośliwe oprogramowanie do popularnej aplikacji mobilnej na etapie jej tworzenia. Następnie podpisuje aplikację za pomocą ważnego certyfikatu i dystrybuuje ją za pośrednictwem sklepu z aplikacjami, omijając stosowane w nim mechanizmy kontroli bezpieczeństwa.
Użytkownicy pobierają i instalują zainfekowaną aplikację, która wykrada ich dane uwierzytelniające wykorzystywane do logowania oraz inne dane wrażliwe. Atakujący wykorzystuje następnie skradzione dane do popełnienia oszustwa lub kradzieży tożsamości, powodując znaczne straty finansowe ofiar oraz szkody wizerunkowe dla dostawcy aplikacji.

# Źródła
- OWASP
  - [Podatności w łańcuchu dostaw](https://owasp.org/www-project-kubernetes-top-ten/2022/en/src/K02-supply-chain-vulnerabilities)
  - [OWASP Dependency Check](https://owasp.org/www-project-dependency-check/)

- Zewnętrzne
  - [Źródła zewnętrzne](http://cwe.mitre.org/)
