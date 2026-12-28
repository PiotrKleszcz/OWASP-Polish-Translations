---

layout: col-sidebar
title: "M7: Niewystarczające zabezpieczenia kodu binarnego"
---

# Źródła zagrożeń

**Zależne od aplikacji**

Atakujący, którzy obierają za cel pliki binarne aplikacji, kierują się różnymi motywami.

Plik binarny może zawierać wartościowe sekrety, takie jak klucze API usług komercyjnych lub sekrety kryptograficzne zapisane na stałe w kodzie, które atakujący może niewłaściwie wykorzystać. Ponadto sam kod zawarty w pliku binarnym może mieć znaczną wartość, na przykład dlatego, że zawiera krytyczną logikę biznesową lub wstępnie wytrenowane modele AI. Niektórzy atakujący mogą również nie obierać za cel samej aplikacji, lecz wykorzystywać ją do rozpoznawania potencjalnych słabych punktów powiązanego z nią backendu w celu przygotowania ataku.

Oprócz gromadzenia informacji atakujący mogą również manipulować plikami binarnymi aplikacji w celu uzyskania bezpłatnego dostępu do płatnych funkcji lub obejścia innych mechanizmów kontroli bezpieczeństwa. W najgorszym przypadku popularne aplikacje mogą zostać zmodyfikowane w taki sposób, aby zawierały złośliwy kod, a następnie dystrybuowane za pośrednictwem sklepów z aplikacjami prowadzonych przez podmioty trzecie lub pod nową nazwą w celu wykorzystania niczego niepodejrzewających użytkowników. Jednym z typowych przykładów ataku jest zmiana konfiguracji identyfikatorów płatności w aplikacji, jej ponowne zapakowanie i dystrybucja za pośrednictwem sklepów z aplikacjami. Gdy użytkownicy pobierają taką nieautoryzowaną kopię ze sklepu z aplikacjami, płatności otrzymuje atakujący zamiast pierwotnego dostawcy aplikacji.

# Wektory ataku

**Możliwość wykorzystania: ŁATWA**

Pliki binarne aplikacji zazwyczaj można pobrać ze sklepów z aplikacjami lub skopiować z urządzeń mobilnych, dlatego przygotowanie ataków na kod binarny jest łatwe.

Plik binarny aplikacji może być przedmiotem dwóch rodzajów ataków:

- Inżynieria wsteczna (reverse engineering): plik binarny aplikacji jest dekompilowany i analizowany w poszukiwaniu wartościowych informacji, takich jak tajne klucze, algorytmy lub podatności.
- Manipulacja kodem (code tampering): plik binarny aplikacji jest modyfikowany, np. w celu usunięcia mechanizmów kontroli licencji, obejścia barier płatnego dostępu (paywalls) lub uzyskania innych korzyści przez użytkownika. Alternatywnie aplikacja może zostać zmodyfikowana w taki sposób, aby zawierała złośliwy kod.

# Słaby punkt bezpieczeństwa

**Powszechność: CZĘSTA**

**Wykrywalność: ŁATWA**

Wszystkie aplikacje są podatne na ataki na kod binarny, a wiele z nich w pewnym momencie stanie się przedmiotem jakiejś formy ataku. Aplikacje, które *mają* dane wrażliwe lub algorytmy zapisane na stałe w kodzie binarnym, są szczególnie podatne na tego rodzaju ataki. Aplikacje te powinny stosować środki przeciwdziałania, które będą powstrzymywać potencjalnych atakujących wystarczająco długo, aby zrezygnowali oni z ataku, ponieważ koszt skutecznego przełamania zabezpieczeń przewyższałby korzyści wynikające z jego powodzenia. Często, np. w przypadku zabezpieczeń przed kopiowaniem, wystarczy wydłużyć proces łamania zabezpieczeń do momentu osiągnięcia docelowych przychodów ze sprzedaży aplikacji.

Ogólnie rzecz biorąc, w pełni skompilowane aplikacje, takie jak aplikacje iOS, są mniej podatne na inżynierię wsteczną i manipulację kodem niż kod bajtowy wyższego poziomu występujący w aplikacjach Android (należy zauważyć, że może to nie dotyczyć aplikacji opracowanych z wykorzystaniem technologii wieloplatformowych, takich jak PWA lub Flutter).

Szczególnie popularne aplikacje są narażone na manipulację i ponowną dystrybucję za pośrednictwem sklepów z aplikacjami. Wykrywanie i usuwanie takich zmodyfikowanych kopii jest usługą oferowaną przez wyspecjalizowane przedsiębiorstwa, ale jest również możliwe dzięki określonym mechanizmom wykrywania i raportowania zaimplementowanym w samych aplikacjach.

Należy pamiętać, że nie istnieją całkowicie niezawodne mechanizmy zapobiegania atakom na kod binarny. Ochrona przed nimi stanowi wyścig zbrojeń pomiędzy programistami inwestującymi w środki przeciwdziałania a atakującymi, którzy przełamują te zabezpieczenia. W przypadku każdej aplikacji należy zatem odpowiedzieć na pytanie: ile wysiłku należy włożyć w środki ochrony przed atakami na kod binarny?

# Wpływ techniczny

**Wpływ: UMIARKOWANY**

Jak wspomniano wcześniej, atak na kod binarny może przyjąć formę inżynierii wstecznej prowadzącej do wycieku informacji z pliku binarnego aplikacji lub manipulacji kodem zmieniającej sposób działania aplikacji.

Jeżeli dojdzie do wycieku sekretów, muszą one zostać szybko zastąpione w całym systemie, co jest trudne, jeżeli zostały zapisane na stałe w kodzie aplikacji. Wyciek informacji z pliku binarnego może również ujawnić podatności bezpieczeństwa backendu.

Manipulacja kodem ma jednak jeszcze większy wpływ na poprawność techniczną systemu. Poprzez manipulowanie plikami binarnymi atakujący mogą dowolnie zmieniać sposób działania aplikacji, na przykład w celu osiągnięcia własnych korzyści lub zakłócenia działania backendów, jeżeli nie zostały one wystarczająco utwardzone pod kątem ochrony przed takimi złośliwymi żądaniami.

# Wpływ biznesowy

**Wpływ: UMIARKOWANY**

Wyciek kluczy API usług komercyjnych lub podobnych sekretów może generować znaczne koszty, jeżeli zostaną one niewłaściwie wykorzystane na dużą skalę. To samo dotyczy aplikacji, którymi manipulowano w celu usunięcia mechanizmów kontroli licencji lub udostępnienia ich funkcjonalności w konkurencyjnej aplikacji. W obu przypadkach pojedyncze osoby łamiące zabezpieczenia aplikacji lub kradnące klucz API na własny użytek prawdopodobnie pozostaną niezauważone. Jednak w przypadku działań prowadzonych na dużą skalę, na przykład gdy klucze API lub nawet funkcjonalność są systematycznie wykorzystywane w innych aplikacjach, konkurenci działający w złej wierze mogą uzyskać znaczną przewagę ze względu na ponoszenie znacznie niższych kosztów.

Model biznesowy twórców aplikacji może być jeszcze bardziej zagrożony, jeżeli własność intelektualna, taka jak algorytmy lub modele AI, których opracowanie wymagało znacznego nakładu pracy, zostanie upubliczniona lub skradziona przez konkurenta działającego w złej wierze.

Znaczne szkody wizerunkowe mogą powstać szczególnie w przypadku popularnych aplikacji, które są ponownie dystrybuowane ze złośliwym kodem. Chociaż dostawca aplikacji ma ograniczone możliwości zapobiegania ponownej dystrybucji zmodyfikowanej kopii swojej aplikacji, negatywny rozgłos medialny prawdopodobnie dotknie pierwotnego dostawcę. Dlatego ponowna dystrybucja nieautoryzowanych kopii powinna być możliwie najbardziej utrudniona dla atakującego, aby zmniejszyć prawdopodobieństwo wystąpienia tego ryzyka.

# Czy moja aplikacja jest podatna na zagrożenie „Niewystarczające zabezpieczenia kodu binarnego”?

Wszystkie aplikacje są podatne na ataki na kod binarny. Ataki te mogą być szczególnie szkodliwe, jeżeli aplikacja zawiera dane wrażliwe lub algorytmy zapisane na stałe w kodzie binarnym bądź jest bardzo popularna. Jeżeli zastosowano dodatkowe środki ochrony, takie jak zaciemnianie kodu (obfuskacja), kodowanie sekretów w kodzie natywnym (w przypadku systemu Android) lub podobne rozwiązania, skuteczne przeprowadzenie ataku staje się trudniejsze, ale nigdy niemożliwe.

To, czy aplikacja jest wystarczająco zabezpieczona, zależy od wpływu biznesowego, jaki mogą mieć różne rodzaje ataków na kod binarny. Im większą motywację mają atakujący i im większy może być wpływ ataku, tym więcej wysiłku należy włożyć w ochronę aplikacji. Dlatego „podatność” na ataki na kod binarny jest w znacznym stopniu zależna od konkretnej aplikacji.

W celu przeprowadzenia szybkiej kontroli programiści mogą analizować pliki binarne własnych aplikacji przy użyciu narzędzi podobnych do tych, które wykorzystaliby atakujący. Istnieje wiele bezpłatnych lub przystępnych cenowo narzędzi, takich jak MobSF, otool, apktool i Ghidra, które są również stosunkowo łatwe w użyciu i dobrze udokumentowane.

# Jak zapobiegać zagrożeniom wynikającym z niewystarczających zabezpieczeń kodu binarnego?

W przypadku każdej aplikacji należy ocenić, czy jej plik binarny zawiera jakiekolwiek krytyczne treści lub czy jej popularność wymaga zastosowania zabezpieczeń kodu binarnego. Jeżeli tak, analiza oparta na modelowaniu zagrożeń pomaga zidentyfikować największe zagrożenia oraz ich przewidywany wpływ finansowy w przypadku ich wystąpienia. W odniesieniu do najbardziej istotnych zagrożeń należy zastosować środki przeciwdziałania.

Aplikacje zawsze działają w niezaufanych środowiskach wykonawczych i powinny otrzymywać wyłącznie minimalną ilość informacji niezbędnych do ich działania, ponieważ informacje te są zawsze narażone na wyciek lub manipulację. Zakładając jednak, że określone sekrety, algorytmy, mechanizmy kontroli bezpieczeństwa i podobne elementy muszą znajdować się w pliku binarnym aplikacji, różnym rodzajom ataków można przeciwdziałać za pomocą różnych środków:

**Inżynieria wsteczna:** aby zapobiegać inżynierii wstecznej, należy uczynić kod binarny aplikacji niezrozumiałym. Wspiera to wiele bezpłatnych i komercyjnych narzędzi do zaciemniania kodu. Kompilowanie części aplikacji do kodu natywnego (iOS i Android) lub wykorzystywanie interpreterów bądź zagnieżdżonych maszyn wirtualnych jeszcze bardziej utrudnia inżynierię wsteczną, ponieważ wiele narzędzi do dekompilacji obsługuje tylko jeden język i format binarny. Tego rodzaju zaciemnianie kodu stanowi kompromis pomiędzy złożonością kodu a odpornością na inżynierię wsteczną, ponieważ wiele bibliotek zależnych od określonych ciągów znaków lub symboli w kodzie nie będzie działać w przypadku pełnego zaciemnienia kodu. Programiści mogą sprawdzać jakość zastosowanego zaciemniania kodu przy użyciu narzędzi wymienionych w poprzedniej sekcji.

**Przełamywanie mechanizmów bezpieczeństwa:** zaciemnianie kodu pomaga również chronić przed manipulacją, ponieważ atakujący musi zrozumieć przepływ sterowania, aby pominąć mechanizmy kontroli bezpieczeństwa i podobne zabezpieczenia. Ponadto lokalne mechanizmy kontroli bezpieczeństwa powinny być również egzekwowane przez backend. Przykładowo zasoby wymagane przez funkcję objętą zabezpieczeniami powinny być pobierane wyłącznie wtedy, gdy kontrola zakończy się powodzeniem zarówno lokalnie, jak i w backendzie. Kontrole integralności mogą również wykrywać manipulację kodem i uniemożliwiać korzystanie z zainstalowanej aplikacji, np. poprzez usunięcie niektórych zasobów. Jednak taki mechanizm kontroli integralności również może zostać odnaleziony i dezaktywowany, podobnie jak każdy inny lokalny mechanizm kontroli bezpieczeństwa.

**Ponowna dystrybucja** (ze złośliwym kodem): kontrole integralności, np. przeprowadzane podczas uruchamiania aplikacji, mogą również wykrywać ponowną dystrybucję i modyfikację plików binarnych aplikacji. Naruszenia te mogą być automatycznie raportowane w celu odnalezienia i usunięcia nieautoryzowanych kopii aplikacji ze sklepów z aplikacjami, zanim zostaną szeroko rozpowszechnione. Istnieją również wyspecjalizowane przedsiębiorstwa oferujące wsparcie w tym zakresie.

# Przykładowe scenariusze ataków

**Scenariusz nr 1** Klucze API zapisane na stałe w kodzie: załóżmy, że aplikacja korzysta z komercyjnego API, za którego każde wywołanie musi uiszczać niewielką opłatę. Koszty tych wywołań mogłyby być z łatwością pokrywane z opłaty abonamentowej uiszczanej przez użytkowników aplikacji. Jednak klucz API wykorzystywany do uzyskiwania dostępu i rozliczania opłat jest zapisany na stałe w niezabezpieczonym kodzie binarnym aplikacji. Atakujący, który chce uzyskać dostęp, może przeprowadzić inżynierię wsteczną aplikacji przy użyciu bezpłatnych narzędzi i uzyskać dostęp do tajnego ciągu znaków. Ponieważ dostęp do API jest zabezpieczony wyłącznie kluczem API, bez dodatkowego uwierzytelniania użytkowników, atakujący może swobodnie korzystać z API lub nawet sprzedać klucz API. W najgorszym przypadku klucze API mogą być niewłaściwie wykorzystywane na dużą skalę, powodując znaczne szkody finansowe dla dostawcy aplikacji lub przynajmniej uniemożliwiając korzystanie z aplikacji uprawnionym użytkownikom, jeżeli dostęp do API podlega ograniczeniom częstotliwości żądań.

**Scenariusz nr 2** Wyłączanie mechanizmów kontroli płatności i licencji: twórca gry mobilnej może udostępnić aplikację oraz jej pierwsze poziomy bezpłatnie. Jeżeli gra spodoba się użytkownikom, płacą oni za uzyskanie pełnego dostępu. Wszystkie zasoby wymagane przez kolejne poziomy są dostarczane wraz z aplikacją. Są one chronione wyłącznie przez mechanizm kontroli licencji, przy czym licencja jest pobierana po dokonaniu płatności przez użytkownika. Atakujący może przeprowadzić inżynierię wsteczną aplikacji i podjąć próbę zrozumienia sposobu weryfikacji płatności. Jeżeli kod binarny aplikacji nie jest wystarczająco zabezpieczony, łatwo jest zlokalizować mechanizm kontroli licencji i zastąpić go instrukcją bezwarunkowo zwracającą wynik pozytywny. Atakujący może następnie ponownie skompilować aplikację i korzystać z gry bezpłatnie lub nawet sprzedawać ją pod inną nazwą w sklepach z aplikacjami.

**Scenariusz nr 3** Modele AI zapisane na stałe w kodzie: załóżmy, że aplikacja medyczna wykorzystuje AI do odpowiadania na zapytania użytkowników przekazywane w formie wypowiedzi głosowych lub danych wejściowych w postaci swobodnego tekstu. Aplikacja zawiera w swoim kodzie źródłowym wyspecjalizowany model AI, którego jakość została zweryfikowana, aby umożliwić korzystanie z niego w trybie offline i uniknąć konieczności utrzymywania własnych serwerów służących do pobierania danych. Model AI jest najcenniejszym zasobem tej aplikacji, a jego opracowanie wymagało wielu osobolat pracy. Atakujący może podjąć próbę wydobycia tego modelu z kodu źródłowego i sprzedania go konkurentom. Jeżeli kod binarny aplikacji jest niewystarczająco zabezpieczony, atakujący może nie tylko uzyskać dostęp do modelu AI, lecz również dowiedzieć się, w jaki sposób jest on wykorzystywany, i sprzedać te informacje wraz z parametrami trenowania modeli AI.

# Źródła

- OWASP
  - [Tampering and Reverse Engineering (MASTG)](https://mas.owasp.org/MASTG/General/0x04c-Tampering-and-Reverse-Engineering/)
  - [Tampering and Reverse Engineering iOS (MASTG)](https://mas.owasp.org/MASTG/iOS/0x06c-Reverse-Engineering-and-Tampering/)
  - [Tampering and Reverse Engineering Android (MASTG)](https://mas.owasp.org/MASTG/Android/0x05c-Reverse-Engineering-and-Tampering/)
  - [OWASP Reverse Engineering and Code Modification Prevention Project](https://wiki.owasp.org/index.php/OWASP_Reverse_Engineering_and_Code_Modification_Prevention_Project)
  - [OWASP Top 10 for Large Language Models: LLM10: Model Theft](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

- Zewnętrzne
  - [Źródła zewnętrzne](http://cwe.mitre.org/)
