# Tworzenie nowoczesnego programu bezpieczeństwa aplikacji

Listy OWASP Top Ten są dokumentami podnoszącymi świadomość bezpieczeństwa, których celem jest zwrócenie uwagi na najbardziej krytyczne ryzyka w obszarach, których dotyczą. Nie mają stanowić wyczerpujących zestawień, lecz jedynie punkt wyjścia. W poprzednich wydaniach tej listy zalecaliśmy wdrożenie programu bezpieczeństwa aplikacji jako najlepszego sposobu uniknięcia tych oraz innych ryzyk. W niniejszej sekcji omówimy, jak rozpocząć tworzenie i rozwijać nowoczesny program bezpieczeństwa aplikacji.



Jeżeli w Twojej organizacji funkcjonuje już program bezpieczeństwa aplikacji, rozważ przeprowadzenie oceny jego dojrzałości z wykorzystaniem [OWASP SAMM (Software Assurance Maturity Model)](https://owasp.org/www-project-samm/) lub DSOMM (DevSecOps Maturity Model). Te kompleksowe i wyczerpujące modele dojrzałości mogą pomóc w określeniu obszarów, na których najlepiej skoncentrować działania związane z rozszerzaniem programu i zwiększaniem jego dojrzałości. Należy pamiętać, że skuteczna realizacja programu nie wymaga wdrożenia wszystkich elementów OWASP SAMM lub DSOMM. Modele te mają dostarczać wskazówek i oferować wiele możliwości. Ich celem nie jest wyznaczanie nieosiągalnych standardów ani opisywanie programów, na których realizację organizacji nie stać. Ich szeroki zakres ma zapewnić dostęp do wielu pomysłów i możliwości.



Jeżeli tworzysz program od podstaw lub uważasz, że OWASP SAMM albo DSOMM są obecnie zbyt rozbudowane dla Twojego zespołu, zapoznaj się z poniższymi zaleceniami.


### 1. Opracuj podejście do portfela aplikacji oparte na ryzyku:

* Określ potrzeby w zakresie ochrony portfela aplikacji z perspektywy biznesowej. Powinny one częściowo wynikać z przepisów dotyczących ochrony prywatności oraz innych regulacji mających zastosowanie do chronionych zasobów danych.

* Opracuj [wspólny model oceny ryzyka](https://owasp.org/www-community/OWASP_Risk_Rating_Methodology), wykorzystujący spójny zestaw czynników prawdopodobieństwa i wpływu, odzwierciedlających tolerancję Twojej organizacji na ryzyko.


* Na tej podstawie oceń wszystkie aplikacje i API oraz ustal ich priorytety. Dodaj wyniki do [bazy danych zarządzania konfiguracją (CMDB)](https://de.wikipedia.org/wiki/Configuration_Management_Database).

* Opracuj wytyczne dotyczące weryfikacji bezpieczeństwa, aby odpowiednio określić jej wymagany zakres i stopień rygorystyczności.


### 2. Zbuduj solidne podstawy programu:

* Opracuj zestaw ukierunkowanych polityk i standardów określających podstawowy poziom bezpieczeństwa aplikacji, którego muszą przestrzegać wszystkie zespoły programistyczne.

* Zdefiniuj wspólny zestaw mechanizmów bezpieczeństwa wielokrotnego użytku, które uzupełniają te polityki i standardy, oraz opracuj wytyczne dotyczące ich stosowania podczas projektowania i tworzenia oprogramowania.

* Opracuj obowiązkowy program szkoleń z zakresu bezpieczeństwa aplikacji, dostosowany do różnych ról w zespołach programistycznych i obszarów tematycznych.


### 3. Zintegruj bezpieczeństwo z istniejącymi procesami:

* Zdefiniuj działania związane z bezpieczną implementacją i weryfikacją oraz zintegruj je z istniejącymi procesami tworzenia i eksploatacji oprogramowania.

* Działania te obejmują modelowanie zagrożeń, bezpieczne projektowanie i przegląd projektu, bezpieczne tworzenie kodu i jego przegląd, testy penetracyjne oraz usuwanie podatności.

* Zapewnij zespołom programistycznym i projektowym dostęp do ekspertów dziedzinowych oraz usług wsparcia, aby umożliwić im skuteczną realizację zadań.

* Przeanalizuj obecny cykl życia tworzenia systemów oraz wszystkie działania, narzędzia, polityki i procesy związane z bezpieczeństwem oprogramowania, a następnie je udokumentuj.

* W przypadku nowego oprogramowania dodaj co najmniej jedno działanie związane z bezpieczeństwem do każdej fazy cyklu życia tworzenia systemów (SDLC). Poniżej przedstawiamy wiele propozycji takich działań. Zadbaj o ich realizację w każdym nowym projekcie lub przedsięwzięciu związanym z tworzeniem oprogramowania. Dzięki temu będziesz mieć pewność, że każde nowe oprogramowanie zostanie dostarczone z poziomem bezpieczeństwa akceptowalnym dla Twojej organizacji.

* Dobierz działania w taki sposób, aby poziom ryzyka związanego z produktem końcowym był akceptowalny dla Twojej organizacji.

* W przypadku istniejącego oprogramowania (czasami określanego jako oprogramowanie starszej generacji) należy opracować formalny plan utrzymania. W sekcji „Eksploatacja i zarządzanie zmianami” przedstawiono wskazówki dotyczące utrzymywania bezpieczeństwa aplikacji.


### 4. Edukacja w zakresie bezpieczeństwa aplikacji:

* Rozważ uruchomienie programu ambasadorów bezpieczeństwa (Security Champions) lub ogólnego programu edukacyjnego dla programistów w zakresie bezpieczeństwa (czasami określanego jako program promowania bezpieczeństwa lub podnoszenia świadomości bezpieczeństwa), aby przekazać im całą wiedzę, którą powinni posiadać. Pozwoli im to aktualizować wiedzę, wykonywać swoją pracę w sposób bezpieczny oraz rozwijać pozytywną kulturę bezpieczeństwa w miejscu pracy. Często przyczynia się to również do zwiększenia zaufania między zespołami i poprawy relacji zawodowych. OWASP wspiera takie działania za pośrednictwem [OWASP Security Champions Guide](https://securitychampions.owasp.org/), który jest stopniowo rozwijany.

* OWASP Education Project udostępnia materiały szkoleniowe wspierające edukację programistów w zakresie bezpieczeństwa aplikacji webowych. Aby zdobyć praktyczną wiedzę na temat podatności, skorzystaj z [OWASP Juice Shop Project](https://owasp.org/www-project-juice-shop/) lub [OWASP WebGoat](https://owasp.org/www-project-webgoat/). Aby być na bieżąco, uczestnicz w [konferencjach OWASP AppSec](https://owasp.org/events/), [szkoleniach organizowanych podczas konferencji OWASP](https://owasp.org/events/) lub spotkaniach lokalnych [oddziałów OWASP](https://owasp.org/chapters/).


### 5. Zapewnij kadrze zarządzającej wgląd w działania związane z bezpieczeństwem:

* Zarządzaj na podstawie mierników. Podejmuj decyzje dotyczące usprawnień i finansowania na podstawie zgromadzonych mierników i danych analitycznych. Mierniki obejmują między innymi przestrzeganie praktyk bezpieczeństwa i realizację związanych z nimi działań, liczbę wprowadzonych podatności, liczbę podatności, których ryzyko ograniczono, zakres aplikacji objętych działaniami w zakresie bezpieczeństwa, gęstość defektów według ich rodzaju oraz liczbę ich wystąpień.

* Analizuj dane pochodzące z działań związanych z implementacją i weryfikacją, aby identyfikować przyczyny źródłowe i powtarzające się wzorce podatności oraz wprowadzać strategiczne i systemowe usprawnienia w całym przedsiębiorstwie. Wyciągaj wnioski z błędów i stosuj pozytywne zachęty wspierające doskonalenie.



## Opracuj i stosuj powtarzalne procesy bezpieczeństwa oraz standardowe mechanizmy bezpieczeństwa

### Faza zarządzania wymaganiami i zasobami:

* Zbierz i uzgodnij z przedstawicielami biznesu wymagania biznesowe dotyczące aplikacji, w tym wymagania dotyczące ochrony poufności, autentyczności, integralności i dostępności wszystkich zasobów danych oraz oczekiwanej logiki biznesowej.

* Opracuj zestaw wymagań technicznych, obejmujący funkcjonalne i niefunkcjonalne wymagania bezpieczeństwa. OWASP zaleca stosowanie [OWASP Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/) jako przewodnika przy określaniu wymagań bezpieczeństwa aplikacji.

* Zaplanuj i uzgodnij budżet obejmujący wszystkie aspekty projektowania, budowania, testowania i eksploatacji oprogramowania, w tym działania związane z bezpieczeństwem.

* Uwzględnij działania związane z bezpieczeństwem w harmonogramie projektu.

* Podczas spotkania inaugurującego projekt przedstaw się jako osoba odpowiedzialna za kwestie bezpieczeństwa, aby uczestnicy wiedzieli, do kogo mogą się zwrócić.


### Zapytanie ofertowe (RFP) i zawieranie umów:

* Uzgodnij wymagania z wewnętrznymi lub zewnętrznymi programistami, w tym wytyczne i wymagania bezpieczeństwa wynikające z Twojego programu bezpieczeństwa, np. dotyczące SDLC i najlepszych praktyk.

*  Oceń stopień spełnienia wszystkich wymagań technicznych, uwzględniając fazę planowania i projektowania.

*  Uzgodnij wszystkie wymagania techniczne, w tym dotyczące projektowania, bezpieczeństwa i umów o gwarantowanym poziomie świadczenia usług (SLA).

*  Stosuj szablony i listy kontrolne, takie jak [OWASP Secure Software Contract Annex](https://owasp.org/www-community/OWASP_Secure_Software_Contract_Annex).<br>**Uwaga:** *Aneks został opracowany z uwzględnieniem amerykańskiego prawa umów, dlatego przed skorzystaniem z tego wzoru należy zasięgnąć porady wykwalifikowanego prawnika.*


### Faza planowania i projektowania:

*  Uzgodnij planowanie i projektowanie z programistami oraz wewnętrznymi interesariuszami, np. specjalistami ds. bezpieczeństwa.

* Zdefiniuj architekturę bezpieczeństwa, mechanizmy bezpieczeństwa, środki przeciwdziałania zagrożeniom oraz przeglądy projektu, odpowiednie do potrzeb w zakresie ochrony i przewidywanego poziomu zagrożenia. Działania te powinny być wspierane przez specjalistów ds. bezpieczeństwa.

* Zamiast dodawać zabezpieczenia do istniejących aplikacji i API na późniejszym etapie, znacznie efektywniejsze pod względem kosztów jest uwzględnienie bezpieczeństwa już od początku projektowania. OWASP zaleca [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/index.html) oraz [OWASP Proactive Controls](https://top10proactive.owasp.org/) jako dobry punkt wyjścia do zapoznania się z wytycznymi dotyczącymi uwzględniania bezpieczeństwa od początku projektowania.

*  Przeprowadź modelowanie zagrożeń, zob. [OWASP Cheat Sheet: Threat Modeling](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html).

*  Zapoznaj architektów oprogramowania z koncepcjami i wzorcami bezpiecznego projektowania oraz poproś ich o uwzględnianie tych rozwiązań w projektach wszędzie tam, gdzie jest to możliwe.

*  Przeanalizuj przepływy danych wspólnie z programistami.

*  Uwzględnij historyjki użytkownika dotyczące bezpieczeństwa obok wszystkich pozostałych historyjek użytkownika.


### Cykl życia bezpiecznego tworzenia oprogramowania:


* W celu usprawnienia procesu tworzenia aplikacji i API w organizacji OWASP zaleca stosowanie [OWASP Software Assurance Maturity Model (SAMM)](https://owasp.org/www-project-samm/). Model ten pomaga organizacjom opracować i wdrożyć strategię bezpieczeństwa oprogramowania dostosowaną do specyficznych ryzyk, z którymi się mierzą.

*  Zapewnij programistom szkolenia z zakresu bezpiecznego tworzenia kodu oraz wszelkie inne szkolenia, które mogą pomóc im tworzyć bardziej odporne i bezpieczne aplikacje.

*  Przeprowadzaj przeglądy kodu, zob. [OWASP Cheat Sheet: Secure Code Review](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html).

*  Udostępnij programistom narzędzia bezpieczeństwa, a następnie naucz ich korzystania z tych narzędzi, w szczególności ze skanerów do analizy statycznej, analizy składu oprogramowania, wykrywania sekretów oraz skanowania [infrastruktury jako kodu (IaC)](https://cheatsheetseries.owasp.org/cheatsheets/Infrastructure_as_Code_Security_Cheat_Sheet.html).

*  W miarę możliwości zapewnij programistom mechanizmy ochronne (guardrails), czyli zabezpieczenia techniczne ukierunkowujące ich na wybór bezpieczniejszych rozwiązań.

*   Tworzenie skutecznych i łatwych w użyciu mechanizmów bezpieczeństwa jest trudne. Wszędzie tam, gdzie jest to możliwe, zapewnij bezpieczne ustawienia domyślne oraz twórz „utorowane ścieżki” (paved roads), czyli rozwiązania, w których najłatwiejszy sposób wykonania danego zadania jest jednocześnie najbezpieczniejszy i stanowi oczywisty, preferowany wybór. [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/index.html) stanowią dobry punkt wyjścia dla programistów, a wiele nowoczesnych frameworków oferuje obecnie standardowe i skuteczne mechanizmy bezpieczeństwa dotyczące autoryzacji, walidacji, zapobiegania atakom CSRF itp.

*  Udostępnij programistom wtyczki do zintegrowanych środowisk programistycznych (IDE) związane z bezpieczeństwem i zachęcaj ich do korzystania z nich.

*  Zapewnij im narzędzie do zarządzania sekretami, licencje oraz dokumentację dotyczącą jego obsługi.

*  Udostępnij im prywatne rozwiązanie AI, najlepiej skonfigurowane z serwerem RAG zawierającym przydatną dokumentację dotyczącą bezpieczeństwa, poleceniami opracowanymi przez Twój zespół w celu uzyskiwania lepszych wyników oraz serwerem MCP wywołującym narzędzia bezpieczeństwa wybrane przez Twoją organizację. Naucz programistów bezpiecznego korzystania z AI, ponieważ będą z niej korzystać niezależnie od tego, czy Ci się to podoba, czy nie.


### Wprowadzenie ciągłego testowania bezpieczeństwa aplikacji:

*  Testuj funkcje techniczne i integrację z architekturą IT oraz koordynuj testy biznesowe.

* Opracuj przypadki testowe dotyczące „użycia” i „nadużycia” aplikacji, uwzględniając perspektywę techniczną i biznesową.

* Zarządzaj testami bezpieczeństwa zgodnie z wewnętrznymi procesami, potrzebami w zakresie ochrony oraz zakładanym poziomem zagrożenia dla danej aplikacji.

* Zapewnij narzędzia do testowania bezpieczeństwa (fuzzery, DAST itp.), bezpieczne środowisko testowe i szkolenia z obsługi tych narzędzi LUB samodzielnie przeprowadzaj testy za programistów, LUB zatrudnij testera.

*  Jeżeli wymagany jest wysoki poziom pewności co do bezpieczeństwa, rozważ przeprowadzenie formalnych testów penetracyjnych, a także testów przeciążeniowych i wydajnościowych.

*  Współpracuj z programistami, pomagając im określić, które błędy wskazane w raportach wymagają naprawy, oraz zadbaj o to, aby ich przełożeni zapewnili im czas na wprowadzenie poprawek.


### Wdrożenie:

* Uruchom aplikację w środowisku operacyjnym i w razie potrzeby przeprowadź migrację z dotychczas wykorzystywanych aplikacji.

* Uzupełnij całą dokumentację, w tym bazę danych zarządzania konfiguracją (CMDB) oraz dokumentację architektury bezpieczeństwa.


### Eksploatacja i zarządzanie zmianami:

*  Eksploatacja musi obejmować wytyczne dotyczące zarządzania bezpieczeństwem aplikacji (np. zarządzania poprawkami).

*  Podnoś świadomość bezpieczeństwa użytkowników i rozwiązuj konflikty pomiędzy użytecznością a bezpieczeństwem.

*  Planuj zmiany i zarządzaj nimi, np. przeprowadzaj migrację do nowych wersji aplikacji lub innych komponentów, takich jak systemy operacyjne (OS), oprogramowanie pośredniczące (middleware) i biblioteki.

*  Upewnij się, że wszystkie aplikacje znajdują się w inwentarzu, a wszystkie istotne informacje na ich temat zostały udokumentowane. Aktualizuj całą dokumentację, w tym informacje zawarte w CMDB oraz dokumentację architektury bezpieczeństwa, mechanizmów bezpieczeństwa i środków przeciwdziałania zagrożeniom, a także wszelkie instrukcje operacyjne (runbooks) i dokumentację projektową.

*  Rejestruj zdarzenia, monitoruj i generuj alerty dla wszystkich aplikacji. Wprowadź te mechanizmy tam, gdzie ich brakuje.

*  Opracuj procesy umożliwiające skuteczne i sprawne aktualizowanie oprogramowania oraz instalowanie poprawek.

*  Opracuj harmonogramy regularnego skanowania (najlepiej obejmujące analizę dynamiczną, analizę statyczną, wykrywanie sekretów, skanowanie IaC oraz analizę składu oprogramowania).

*  Ustal umowy o gwarantowanym poziomie świadczenia usług (SLA) dotyczące usuwania błędów bezpieczeństwa.

*  Zapewnij pracownikom (a najlepiej również klientom) możliwość zgłaszania błędów.

*  Utwórz przeszkolony zespół reagowania na incydenty, który potrafi rozpoznawać ataki na oprogramowanie i zna narzędzia zapewniające obserwowalność (observability).

*  Stosuj narzędzia blokujące lub ochronne w celu powstrzymywania zautomatyzowanych ataków.

*  Przeprowadzaj utwardzanie konfiguracji co najmniej raz w roku.

*  Przeprowadzaj testy penetracyjne co najmniej raz w roku (w zależności od wymaganego poziomu pewności co do bezpieczeństwa aplikacji).

*  Opracuj procesy i zapewnij narzędzia służące utwardzaniu i ochronie łańcucha dostaw oprogramowania.

*  Opracuj i aktualizuj plany zapewnienia ciągłości działania oraz odtwarzania po awarii, uwzględniające najważniejsze aplikacje i narzędzia wykorzystywane do ich utrzymania.


### Wycofywanie systemów z eksploatacji:

* Wszystkie dane, których zachowanie jest wymagane, powinny zostać zarchiwizowane. Pozostałe dane powinny zostać bezpiecznie i nieodwracalnie usunięte.

* Bezpiecznie wycofaj aplikację z eksploatacji, uwzględniając usunięcie nieużywanych kont, ról i uprawnień.

* Zmień status aplikacji w CMDB na „wycofana z eksploatacji”.


## Stosowanie OWASP Top 10 jako standardu

OWASP Top 10 jest przede wszystkim dokumentem podnoszącym świadomość bezpieczeństwa. Nie przeszkodziło to jednak organizacjom w wykorzystywaniu go jako faktycznego standardu branżowego w zakresie bezpieczeństwa aplikacji (AppSec) od momentu jego powstania w 2003 roku. Jeżeli zamierzasz stosować OWASP Top 10 jako standard tworzenia kodu lub testowania, pamiętaj, że stanowi on absolutne minimum i jest jedynie punktem wyjścia.

Jedna z trudności związanych ze stosowaniem OWASP Top 10 jako standardu wynika z faktu, że dokumentujemy ryzyka związane z bezpieczeństwem aplikacji, a niekoniecznie problemy, które można łatwo zweryfikować za pomocą testów. Przykładowo [A06:2025 - Niebezpieczny projekt](A06_2025-Insecure_Design.md) wykracza poza zakres większości form testowania. Innym przykładem jest sprawdzanie, czy mechanizmy rejestrowania zdarzeń i monitorowania zostały wdrożone, są wykorzystywane i działają skutecznie. Można to zweryfikować jedynie poprzez rozmowy z odpowiednimi osobami oraz uzyskanie reprezentatywnych przykładów skutecznego reagowania na incydenty. Narzędzie do statycznej analizy kodu może wykryć brak rejestrowania zdarzeń, jednak ustalenie, czy mechanizmy logiki biznesowej lub kontroli dostępu rejestrują krytyczne naruszenia bezpieczeństwa, może być niemożliwe. Osoby przeprowadzające testy penetracyjne mogą być w stanie jedynie ustalić, czy zainicjowały proces reagowania na incydenty w środowisku testowym, które rzadko jest monitorowane w taki sam sposób jak środowisko produkcyjne.

Poniżej przedstawiamy nasze zalecenia dotyczące przypadków, w których stosowanie OWASP Top 10 jest właściwe:


<table>
  <tr>
   <td><strong>Przypadek użycia</strong>
   </td>
   <td><strong>OWASP Top 10 2025</strong>
   </td>
   <td><strong>OWASP Application Security Verification Standard</strong>
   </td>
  </tr>
  <tr>
   <td>Podnoszenie świadomości
   </td>
   <td>Tak
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Szkolenia
   </td>
   <td>Poziom podstawowy
   </td>
   <td>Kompleksowe
   </td>
  </tr>
  <tr>
   <td>Projektowanie i architektura
   </td>
   <td>Sporadycznie
   </td>
   <td>Tak
   </td>
  </tr>
  <tr>
   <td>Standard tworzenia kodu
   </td>
   <td>Absolutne minimum
   </td>
   <td>Tak
   </td>
  </tr>
  <tr>
   <td>Przegląd kodu pod kątem bezpieczeństwa
   </td>
   <td>Absolutne minimum
   </td>
   <td>Tak
   </td>
  </tr>
  <tr>
   <td>Lista kontrolna wzajemnego przeglądu
   </td>
   <td>Absolutne minimum
   </td>
   <td>Tak
   </td>
  </tr>
  <tr>
   <td>Testy jednostkowe
   </td>
   <td>Sporadycznie
   </td>
   <td>Tak
   </td>
  </tr>
  <tr>
   <td>Testy integracyjne
   </td>
   <td>Sporadycznie
   </td>
   <td>Tak
   </td>
  </tr>
  <tr>
   <td>Testy penetracyjne
   </td>
   <td>Absolutne minimum
   </td>
   <td>Tak
   </td>
  </tr>
  <tr>
   <td>Wsparcie narzędziowe
   </td>
   <td>Absolutne minimum
   </td>
   <td>Tak
   </td>
  </tr>
  <tr>
   <td>Bezpieczny łańcuch dostaw
   </td>
   <td>Sporadycznie
   </td>
   <td>Tak
   </td>
  </tr>
</table>


Zachęcamy wszystkich, którzy zamierzają wdrożyć standard bezpieczeństwa aplikacji, do stosowania [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) (ASVS), ponieważ został on opracowany z myślą o możliwości weryfikacji i testowania oraz może być stosowany na wszystkich etapach cyklu życia bezpiecznego tworzenia oprogramowania.

ASVS jest jedynym akceptowalnym wyborem dla dostawców narzędzi. Ze względu na charakter niektórych ryzyk opisanych w OWASP Top 10 narzędzia nie są w stanie zapewnić kompleksowego wykrywania, testowania ani ochrony przed nimi, czego przykładem jest [A06:2025 - Niebezpieczny projekt](A06_2025-Insecure_Design.md). OWASP odradza deklarowanie pełnego pokrycia OWASP Top 10, ponieważ takie deklaracje są po prostu niezgodne z prawdą.
