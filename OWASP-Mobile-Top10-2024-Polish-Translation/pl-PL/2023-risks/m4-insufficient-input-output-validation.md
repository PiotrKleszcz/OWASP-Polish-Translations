---

layout: col-sidebar
title: "M4: Niewystarczająca walidacja danych wejściowych i wyjściowych"
---

# Źródła zagrożeń

**Zależne od aplikacji**

Niewystarczająca walidacja i sanityzacja danych pochodzących ze źródeł zewnętrznych, takich jak dane wejściowe użytkownika lub dane sieciowe, może prowadzić do powstania poważnych podatności bezpieczeństwa w aplikacji mobilnej. Aplikacje mobilne, które nie przeprowadzają prawidłowej walidacji i sanityzacji takich danych, są narażone na ataki charakterystyczne dla środowisk mobilnych, w tym wstrzyknięcie SQL (SQL Injection), wstrzyknięcie poleceń (Command Injection) oraz Cross-Site Scripting (XSS).

Podatności te mogą mieć szkodliwe konsekwencje, obejmujące nieautoryzowany dostęp do danych wrażliwych, manipulowanie funkcjonalnością aplikacji oraz potencjalną kompromitację całego systemu mobilnego.

Niewystarczająca walidacja danych wyjściowych może prowadzić do uszkodzenia danych lub powstania podatności związanych ze sposobem prezentacji danych, umożliwiając podmiotom działającym w złej wierze wstrzykiwanie złośliwego kodu lub manipulowanie informacjami wrażliwymi wyświetlanymi użytkownikom.

# Wektory ataku

**Możliwość wykorzystania: TRUDNA**

Niewystarczająca walidacja danych wejściowych i wyjściowych naraża naszą aplikację na krytyczne wektory ataku, w tym wstrzyknięcie SQL, XSS, wstrzyknięcie poleceń oraz Path Traversal. Podatności te mogą prowadzić do nieautoryzowanego dostępu, manipulowania danymi, wykonywania kodu oraz kompromitacji całego systemu backendowego.

# Słaby punkt bezpieczeństwa

**Powszechność: CZĘSTA**

**Wykrywalność: ŁATWA**

Podatność wynikająca z niewystarczającej walidacji danych wejściowych i wyjściowych występuje, gdy aplikacja nie przeprowadza prawidłowego sprawdzania i sanityzacji danych wejściowych użytkownika lub walidacji i sanityzacji danych wyjściowych. Podatność ta może zostać wykorzystana w następujący sposób:

**Niewystarczająca walidacja danych wejściowych:** gdy dane wejściowe użytkownika nie są dokładnie sprawdzane, atakujący mogą nimi manipulować, wprowadzając nieoczekiwane lub złośliwe dane. Może to umożliwić obejście mechanizmów bezpieczeństwa i prowadzić do powstania podatności umożliwiających wykonywanie kodu lub uzyskanie nieautoryzowanego dostępu do systemu.

**Niewystarczająca walidacja danych wyjściowych:** jeżeli dane wyjściowe nie są prawidłowo walidowane i sanityzowane, atakujący mogą wstrzykiwać złośliwe skrypty wykonywane następnie przez przeglądarki użytkowników. Może to prowadzić do ataków XSS, umożliwiających kradzież danych, przejęcie sesji lub manipulowanie wyświetlanymi treściami.

**Brak walidacji kontekstowej:** nieuwzględnienie określonego kontekstu lub oczekiwanych formatów danych może prowadzić do powstania podatności umożliwiających wstrzyknięcie SQL lub podatności związanych z ciągami formatującymi (format string vulnerabilities). Występują one, gdy niezwalidowane dane wejściowe użytkownika są bezpośrednio włączane do zapytań do bazy danych lub nieprawidłowo obsługiwane przez funkcje wykorzystujące ciągi formatujące, umożliwiając atakującym manipulowanie zapytaniami lub wykonanie dowolnego kodu.

**Brak walidacji integralności danych:** bez walidacji integralności danych aplikacja staje się podatna na uszkodzenie danych lub ich nieprawidłowe przetwarzanie. Atakujący mogą manipulować krytycznymi zmiennymi systemowymi lub wprowadzać nieprawidłowo sformowane dane, które zakłócają funkcjonowanie aplikacji.

Podatności te często wynikają z błędów w logice aplikacji, niekompletnej implementacji mechanizmów kontroli walidacji, braku świadomości bezpieczeństwa lub niewystarczających praktyk testowania i przeglądu kodu.

# Wpływ techniczny

**Wpływ: POWAŻNY**

Podatność wynikająca z niewystarczającej walidacji danych wejściowych i wyjściowych może mieć szereg konsekwencji technicznych dla aplikacji, której dotyczy:

**Wykonywanie kodu:** podmiot działający w złej wierze może wykorzystać tę podatność do wykonywania nieautoryzowanego kodu w środowisku aplikacji, z pominięciem mechanizmów bezpieczeństwa.

**Naruszenia bezpieczeństwa danych:** niewystarczająca walidacja może umożliwić atakującym manipulowanie danymi wejściowymi, potencjalnie prowadząc do nieautoryzowanego dostępu do danych wrażliwych i ich pozyskania.

**Kompromitacja systemu:** atakujący mogą uzyskać nieautoryzowany dostęp do systemu stanowiącego podstawę działania aplikacji, doprowadzając do jego kompromitacji i potencjalnie przejmując nad nim kontrolę.

**Zakłócenie działania aplikacji:** złośliwe dane wejściowe mogą powodować zakłócenia, awarie lub uszkodzenie danych, wpływając na niezawodność i funkcjonalność aplikacji.

**Szkody wizerunkowe:** skuteczne wykorzystanie tej podatności może prowadzić do szkód wizerunkowych w wyniku naruszeń bezpieczeństwa danych i utraty zaufania klientów.

**Problemy prawne i problemy związane ze zgodnością:** niewystarczająca walidacja może prowadzić do odpowiedzialności prawnej, sankcji regulacyjnych oraz niezgodności z przepisami dotyczącymi ochrony danych.

# Wpływ biznesowy

**Wpływ: POWAŻNY**

Podatność wynikająca z niewystarczającej walidacji danych wejściowych i wyjściowych ma istotne konsekwencje techniczne i biznesowe. Z perspektywy aplikacji konsekwencje te obejmują:

- Wykonywanie kodu: atakujący mogą wykorzystać tę podatność do wykonywania nieautoryzowanego kodu, potencjalnie prowadząc do kompromitacji systemu i uzyskania nieautoryzowanego dostępu.
- Naruszenia bezpieczeństwa danych: niewystarczająca walidacja umożliwia atakującym manipulowanie danymi wejściowymi, prowadząc do naruszeń bezpieczeństwa danych i nieautoryzowanego dostępu do informacji wrażliwych.
- Zakłócenia działania systemu: wykorzystanie podatności może powodować awarie aplikacji, niestabilność lub uszkodzenie danych, prowadząc do zakłóceń świadczenia usług i nieefektywności operacyjnej.
- Problemy z integralnością danych: niewystarczająca walidacja może prowadzić do uszkodzenia danych, nieprawidłowego przetwarzania lub niedokładnych danych wyjściowych, naruszając niezawodność i integralność systemu.

Z perspektywy biznesowej konsekwencje obejmują:
- Szkody wizerunkowe: skuteczne wykorzystanie podatności może prowadzić do naruszeń bezpieczeństwa danych, zakłóceń działania systemu oraz utraty zaufania klientów, szkodząc reputacji organizacji i wizerunkowi jej marki.
- Konsekwencje prawne i związane ze zgodnością: niezgodność z przepisami dotyczącymi ochrony danych wynikająca z niewystarczającej walidacji może prowadzić do odpowiedzialności prawnej, sankcji regulacyjnych oraz potencjalnych strat finansowych.
- Wpływ finansowy: naruszenia bezpieczeństwa danych lub zakłócenia działania systemu spowodowane podatnością mogą prowadzić do strat finansowych wynikających z reagowania na incydenty, kosztów działań naprawczych, kosztów obsługi prawnej oraz potencjalnej utraty przychodów.

# Czy moja aplikacja jest podatna na zagrożenie „Niewystarczająca walidacja danych wejściowych i wyjściowych”?

Aplikacja może być podatna na zagrożenia wynikające z niewystarczającej walidacji danych wejściowych i wyjściowych z następujących powodów:

- Brak walidacji danych wejściowych: nieprzeprowadzanie prawidłowej walidacji danych wejściowych użytkownika może narazić aplikację na ataki polegające na wstrzykiwaniu, takie jak wstrzyknięcie SQL, wstrzyknięcie poleceń lub XSS.
- Niewystarczająca sanityzacja danych wyjściowych: niewystarczająca sanityzacja danych wyjściowych może prowadzić do powstania podatności XSS, umożliwiających atakującym wstrzykiwanie i wykonywanie złośliwych skryptów.
- Zaniedbanie walidacji kontekstowej: nieuwzględnienie określonych wymagań dotyczących walidacji w zależności od kontekstu danych może prowadzić do powstania podatności umożliwiających ataki takie jak Path Traversal lub uzyskanie nieautoryzowanego dostępu do plików.
- Niewystarczające kontrole integralności danych: nieprzeprowadzanie prawidłowych kontroli integralności danych może prowadzić do uszkodzenia danych lub ich nieautoryzowanej modyfikacji, naruszając niezawodność i bezpieczeństwo.
- Niewystarczające stosowanie praktyk bezpiecznego tworzenia kodu: zaniedbywanie praktyk bezpiecznego tworzenia kodu, takich jak stosowanie zapytań parametryzowanych lub escapowanie i kodowanie danych, przyczynia się do powstawania podatności związanych z walidacją danych wejściowych i wyjściowych.

# Jak zapobiegać zagrożeniom wynikającym z niewystarczającej walidacji danych wejściowych i wyjściowych?

Aby zapobiegać podatnościom wynikającym z niewystarczającej walidacji danych wejściowych i wyjściowych:
- Walidacja danych wejściowych:
  - Waliduj i sanityzuj dane wejściowe użytkownika, stosując rygorystyczne techniki walidacji.
  - Wprowadzaj ograniczenia długości danych wejściowych i odrzucaj nieoczekiwane lub złośliwe dane.
- Sanityzacja danych wyjściowych:
  - Prawidłowo sanityzuj dane wyjściowe, aby zapobiegać atakom XSS.
  - Stosuj techniki kodowania danych wyjściowych podczas wyświetlania lub przesyłania danych.
- Walidacja kontekstowa:
  - Przeprowadzaj walidację dostosowaną do kontekstu danych (np. przesyłania plików, zapytań do baz danych), aby zapobiegać atakom takim jak Path Traversal lub atakom polegającym na wstrzykiwaniu.
- Kontrole integralności danych:
  - Wdrażaj kontrole integralności danych w celu wykrywania i zapobiegania uszkodzeniu danych lub ich nieautoryzowanym modyfikacjom.
- Praktyki bezpiecznego tworzenia kodu:
  - Stosuj praktyki bezpiecznego tworzenia kodu, takie jak wykorzystywanie zapytań parametryzowanych i instrukcji przygotowanych (prepared statements), aby zapobiegać wstrzyknięciu SQL.
- Regularne testowanie bezpieczeństwa:
  - Przeprowadzaj regularne oceny bezpieczeństwa, w tym testy penetracyjne i przeglądy kodu, w celu identyfikowania podatności i podejmowania działań naprawczych.

# Przykładowe scenariusze ataków

**Scenariusz nr 1** Zdalne wykonanie kodu za pomocą złośliwych danych wejściowych

Atakujący identyfikuje aplikację mobilną, w której brakuje prawidłowej walidacji i sanityzacji danych wejściowych. Przygotowując złośliwe dane wejściowe zawierające nieoczekiwane znaki, wykorzystuje zachowanie aplikacji. Ze względu na niewystarczającą walidację aplikacja nieprawidłowo obsługuje dane wejściowe, co prowadzi do powstania podatności. Atakujący skutecznie wykonuje dowolny kod, uzyskując nieautoryzowany dostęp do zasobów urządzenia i danych wrażliwych.

**Scenariusz nr 2** Ataki polegające na wstrzykiwaniu poprzez niewystarczającą walidację danych wyjściowych

Atakujący identyfikuje aplikację mobilną z niewystarczającą walidacją i sanityzacją danych wyjściowych. Wykorzystuje punkt wejścia, w którym przetwarzane są treści generowane przez użytkowników lub niezaufane dane. Przygotowując złośliwe dane wejściowe zawierające kod lub skrypty (np. HTML, JavaScript, SQL), atakujący wykorzystuje brak walidacji danych wyjściowych. Gdy przygotowane dane wejściowe zostają przesłane poprzez interakcję użytkownika z aplikacją, aplikacja nie przeprowadza ich prawidłowej walidacji ani sanityzacji, umożliwiając wykonanie wstrzykniętego kodu lub niezamierzonych operacji. Atakujący skutecznie przeprowadza ataki polegające na wstrzykiwaniu, takie jak XSS lub wstrzyknięcie SQL, naruszając integralność aplikacji i uzyskując dostęp do informacji wrażliwych.

**Scenariusz nr 3** Zdalne wykonanie kodu za pomocą nieprawidłowo sformowanych danych wyjściowych

Atakujący identyfikuje aplikację mobilną, która przetwarza dane dostarczane przez użytkownika i tworzy dynamicznie generowane dane wyjściowe. Atakujący przygotowuje specjalnie sformatowane dane, które pozwalają wykorzystać niewystarczającą walidację danych wyjściowych aplikacji. Atakujący przesyła nieprawidłowo sformowane dane do aplikacji poprzez bezpośrednią interakcję lub wykorzystanie udostępnionego API.
Aplikacja nie przeprowadza prawidłowej walidacji ani sanityzacji wygenerowanych danych wyjściowych, umożliwiając wykonanie kodu lub wywołanie niezamierzonych działań za pomocą danych przygotowanych przez atakującego.
Wykorzystując tę podatność, atakujący doprowadza do zdalnego wykonania kodu, uzyskując kontrolę nad urządzeniem mobilnym, jego zasobami lub danymi wrażliwymi.

# Źródła

- OWASP
  - [Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
  - [Nieprawidłowa walidacja danych](https://owasp.org/www-community/vulnerabilities/Improper_Data_Validation#:~:text=Omitting%20validation%20for%20even%20a,incomplete%20or%20absent%20input%20validation.)

- Zewnętrzne
  - [Źródła zewnętrzne](http://cwe.mitre.org/)
  - [Nieprawidłowa walidacja danych wejściowych](https://cwe.mitre.org/data/definitions/20.html)
