# Czym jest ryzyko związane z bezpieczeństwem aplikacji?
Atakujący mogą potencjalnie wykorzystać wiele różnych ścieżek w aplikacji, aby wyrządzić szkody przedsiębiorstwu lub organizacji. Każda z tych ścieżek stwarza potencjalne ryzyko, które należy zbadać.

![Schemat obliczeń](../assets/2025-algorithm-diagram.png)

<table>
  <tr>
   <td>
    <strong>Podmioty stanowiące zagrożenie</strong>
   </td>
   <td>
    <strong>Wektory \
ataku</strong>
   </td>
   <td>
    <strong>Możliwość wykorzystania</strong>
   </td>
   <td>
    <strong>Prawdopodobieństwo braku mechanizmów</strong>
<p style="text-align: center">

    <strong>bezpieczeństwa</strong>
   </td>
   <td>
    <strong>Wpływ</strong>
<p style="text-align: center">

    <strong>techniczny</strong>
   </td>
   <td>
    <strong>Wpływ</strong>
<p style="text-align: center">

    <strong>biznesowy</strong>
   </td>
  </tr>
  <tr>
   <td>
    <strong>Zależnie od środowiska, \
dynamicznie w zależności od kontekstu sytuacyjnego</strong>
   </td>
   <td>
    <strong>Zależnie od ekspozycji aplikacji (w danym środowisku)</strong>
   </td>
   <td>
    <strong>Średnia ważona ocena możliwości wykorzystania</strong>
   </td>
   <td>
    <strong>Brakujące mechanizmy bezpieczeństwa \
według średniego wskaźnika występowania \
ważonego pokryciem testami</strong>
   </td>
   <td>
    <strong>Średnia ważona ocena wpływu</strong>
   </td>
   <td>
    <strong>Zależnie od działalności biznesowej</strong>
   </td>
  </tr>
</table>


W naszej ocenie ryzyka uwzględniliśmy uniwersalne parametry: możliwość wykorzystania słabości, średnie prawdopodobieństwo braku mechanizmów bezpieczeństwa odnoszących się do danej słabości oraz jej wpływ techniczny.

Każda organizacja jest wyjątkowa, podobnie jak atakujący stanowiący dla niej zagrożenie, ich cele oraz skutki ewentualnego naruszenia. Jeżeli organizacja działająca w interesie publicznym wykorzystuje system zarządzania treścią (CMS) do udostępniania informacji publicznych, a podmiot opieki zdrowotnej wykorzystuje dokładnie ten sam CMS do przechowywania wrażliwej dokumentacji medycznej, atakujący i wpływ biznesowy mogą być bardzo różni w przypadku tego samego oprogramowania. Kluczowe znaczenie ma zrozumienie ryzyka dla organizacji na podstawie ekspozycji aplikacji, podmiotów stanowiących zagrożenie w danym kontekście sytuacyjnym (w przypadku ataków ukierunkowanych i nieukierunkowanych, z uwzględnieniem rodzaju działalności i lokalizacji) oraz indywidualnego wpływu biznesowego.


## Jak wykorzystywane są dane do wyboru kategorii i ustalania ich pozycji w rankingu

W 2017 roku wybieraliśmy kategorie na podstawie wskaźnika występowania w celu określenia prawdopodobieństwa, a następnie ustalaliśmy ich pozycje w rankingu w drodze dyskusji zespołu, wykorzystując wieloletnie doświadczenie w zakresie możliwości wykorzystania, wykrywalności (również prawdopodobieństwa) oraz wpływu technicznego. W 2021 roku wykorzystaliśmy dane dotyczące możliwości wykorzystania i wpływu (technicznego) pochodzące z ocen CVSSv2 i CVSSv3 w National Vulnerability Database (NVD). W 2025 roku kontynuowaliśmy stosowanie tej samej metodologii, którą opracowaliśmy w 2021 roku.

Pobraliśmy OWASP Dependency Check i wyodrębniliśmy oceny możliwości wykorzystania oraz wpływu według CVSS, pogrupowane według powiązanych CWE. Wymagało to znacznego nakładu pracy i badań, ponieważ wszystkie CVE mają oceny CVSSv2, jednak CVSSv2 zawiera błędy, które CVSSv3 powinien eliminować. Od pewnego momentu wszystkim CVE przypisywana jest również ocena CVSSv3. Ponadto pomiędzy CVSSv2 a CVSSv3 zmieniono zakresy punktacji oraz wzory obliczeniowe.

W CVSSv2 zarówno możliwość wykorzystania, jak i wpływ (techniczny) mogły osiągnąć wartość 10,0, jednak zastosowany wzór ograniczał ich udział odpowiednio do 60% w przypadku możliwości wykorzystania i 40% w przypadku wpływu. W CVSSv3 teoretyczna wartość maksymalna została ograniczona do 6,0 dla możliwości wykorzystania i 4,0 dla wpływu. Po uwzględnieniu wag ocena wpływu w CVSSv3 wzrosła średnio o niemal półtora punktu, natomiast ocena możliwości wykorzystania spadła średnio o niemal pół punktu, jak wykazała analiza przeprowadzona na potrzeby Top Ten 2021.

W National Vulnerability Database (NVD) znajduje się około 175 000 rekordów CVE powiązanych z CWE (wzrost ze 125 000 w 2021 roku), wyodrębnionych za pomocą OWASP Dependency Check. Ponadto istnieją 643 unikalne CWE powiązane z CVE (wzrost z 241 w 2021 roku). Spośród niemal 220 000 wyodrębnionych CVE 160 000 miało oceny CVSS v2, 156 000 miało oceny CVSS v3, a 6 000 miało oceny CVSS v4. Wiele CVE ma więcej niż jedną ocenę, dlatego ich łączna liczba przekracza 220 000.

Na potrzeby Top Ten 2025 obliczyliśmy średnie oceny możliwości wykorzystania i wpływu w następujący sposób. Pogrupowaliśmy wszystkie CVE posiadające oceny CVSS według CWE, a następnie obliczyliśmy średnią ważoną ocen możliwości wykorzystania i wpływu, uwzględniając procent populacji posiadającej oceny CVSSv3 oraz pozostałą część populacji posiadającą oceny CVSSv2, aby uzyskać średnią ogólną. Przypisaliśmy te średnie do odpowiednich CWE w zbiorze danych, aby wykorzystać je jako oceny możliwości wykorzystania i wpływu (technicznego), stanowiące drugą połowę równania ryzyka.

Można zapytać, dlaczego nie wykorzystaliśmy CVSS v4.0. Wynika to z faktu, że algorytm punktacji został zasadniczo zmieniony i nie dostarcza już w prosty sposób ocen *Możliwości wykorzystania* ani *Wpływu*, tak jak ma to miejsce w CVSSv2 i CVSSv3. W przyszłych wydaniach Top Ten podejmiemy próbę opracowania sposobu wykorzystania punktacji CVSS v4.0, jednak nie udało nam się znaleźć odpowiedniego rozwiązania w terminie umożliwiającym jego zastosowanie w edycji z 2025 roku.

Na potrzeby określenia wskaźnika występowania obliczyliśmy procent aplikacji, w których stwierdzono podatności odpowiadające poszczególnym CWE, w populacji przetestowanej przez daną organizację w określonym przedziale czasu. Przypominamy, że nie uwzględniamy częstotliwości występowania (czyli liczby wystąpień danego problemu w aplikacji). Interesuje nas procent populacji aplikacji, w których wykryto podatności odpowiadające poszczególnym CWE.

W przypadku pokrycia testami analizujemy procent aplikacji przetestowanych przez wszystkie organizacje pod kątem danej słabości CWE. Im wyższe obliczone pokrycie testami, tym większa pewność co do dokładności wskaźnika występowania, ponieważ próba jest bardziej reprezentatywna dla populacji.

Wzór zastosowany w tej edycji jest podobny do wzoru z 2021 roku, z pewnymi zmianami wag:
(Maks. wskaźnik występowania % * 1000) + (Maks. pokrycie testami % * 100) + (Śr. możliwość wykorzystania * 10) + (Śr. wpływ * 20) + (Suma wystąpień / 10000) = Punktacja ryzyka

Obliczone wartości punktacji mieściły się w zakresie od 621,60 dla kategorii Niewłaściwa kontrola dostępu do 271,08 dla kategorii Błędy zarządzania pamięcią.

Nie jest to system doskonały, jednak jest przydatny do ustalania pozycji kategorii ryzyka w rankingu.

Dodatkowym, narastającym wyzwaniem jest definicja „aplikacji”. W miarę przechodzenia branży na inne architektury, składające się z mikrousług i innych implementacji mniejszych niż tradycyjna aplikacja, dokonywanie obliczeń staje się trudniejsze. Przykładowo, jeżeli organizacja testuje repozytoria kodu, co uznaje za aplikację? Podobnie jak w przypadku coraz szerszego stosowania CVSSv4, w kolejnym wydaniu Top Ten może być konieczne dostosowanie analizy i punktacji w celu uwzględnienia nieustannie zmieniającej się branży.

## Parametry analizy danych

Dla każdej kategorii Top Ten wymieniono parametry analizy danych. Poniżej wyjaśniono ich znaczenie:

**Powiązane CWE:** Liczba CWE przypisanych do danej kategorii przez zespół Top Ten.

**Wskaźnik występowania:** Procent aplikacji, w których wykryto podatności odpowiadające danemu CWE, w populacji przetestowanej przez daną organizację w danym roku.

**Ważona ocena możliwości wykorzystania:** Składowa oceny możliwości wykorzystania pochodząca z ocen CVSSv2 i CVSSv3 przypisanych do CVE powiązanych z CWE, znormalizowana i przedstawiona w skali 10-punktowej.

**Ważona ocena wpływu:** Składowa oceny wpływu pochodząca z ocen CVSSv2 i CVSSv3 przypisanych do CVE powiązanych z CWE, znormalizowana i przedstawiona w skali 10-punktowej.

**Pokrycie (testami):** Procent aplikacji przetestowanych przez wszystkie organizacje pod kątem podatności odpowiadających danemu CWE.

**Łączna liczba wystąpień:** Łączna liczba aplikacji, w których wykryto podatności odpowiadające CWE przypisanym do danej kategorii.

**Łączna liczba CVE:** Łączna liczba CVE w bazie danych NVD powiązanych z CWE przypisanymi do danej kategorii.

**Wzór:** (Maks. wskaźnik występowania % * 1000) + (Maks. pokrycie testami % * 100) + (Śr. możliwość wykorzystania * 10) + (Śr. wpływ * 20) + (Suma wystąpień / 10000) = Punktacja ryzyka
