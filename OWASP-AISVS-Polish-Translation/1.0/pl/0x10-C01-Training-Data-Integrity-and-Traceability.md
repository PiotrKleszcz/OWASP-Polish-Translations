
# C1 Integralność i identyfikowalność danych treningowych

## Cel zabezpieczeń

Niniejszy rozdział dotyczy ochrony integralności i identyfikowalności danych treningowych podczas ich pozyskiwania, przetwarzania i utrzymywania.

---

## C1.1 Pochodzenie i bezpieczeństwo danych treningowych

Pochodzenie i bezpieczeństwo danych treningowych mają kluczowe znaczenie dla wiarygodności każdego systemu AI. Zbiory danych muszą pochodzić z możliwych do zweryfikowania źródeł, podlegać śledzeniu przez cały cykl życia oraz być chronione przed nieuprawnionymi zmianami, uszkodzeniem i zatruwaniem danych, aby możliwe było wykrycie nieautoryzowanych modyfikacji.

| # | Opis | Poziom |
| :--------: | --------------------------------------------------------------------------------------------------------------------- | :---: |
| **1.1.1** | **Zweryfikuj, że** dane treningowe zawierają wyłącznie cechy, atrybuty i pola niezbędne do realizacji deklarowanego celu modelu. | 1 |
| **1.1.2** | **Zweryfikuj, że** prowadzony jest aktualny inwentarz wszystkich źródeł danych treningowych, obejmujący ich pochodzenie, podmiot odpowiedzialny, licencję, metodę pozyskiwania, ograniczenia dotyczące zamierzonego wykorzystania oraz historię przetwarzania. | 2 |
| **1.1.3** | **Zweryfikuj, że** integralność danych treningowych jest zapewniona podczas ich przechowywania i przesyłania. | 2 |
| **1.1.4** | **Zweryfikuj, że** stosowane jest monitorowanie integralności w celu ochrony danych treningowych przed nieautoryzowanymi modyfikacjami lub uszkodzeniem. | 2 |
| **1.1.5** | **Zweryfikuj, że** zbiory danych są oznaczane znakami wodnymi umożliwiającymi przypisanie ich wykorzystania do określonego podmiotu oraz wykrywanie nieautoryzowanego użycia. | 3 |

---

## C1.2 Bezpieczeństwo etykietowania i anotacji danych

Procesy etykietowania i anotacji muszą być chronione przed nieautoryzowanymi modyfikacjami, wyciekiem danych i naruszeniem integralności. Platformy anotacyjne powinny egzekwować kontrolę dostępu, zapewniać możliwość audytu oraz chronić artefakty etykietowania i wrażliwe treści etykiet w całym potoku treningowym.

| # | Opis | Poziom |
| :--------: | --------------------------------------------------------------------------------------------------------------------- | :---: |
| **1.2.1** | **Zweryfikuj, że** platformy etykietowania egzekwują mechanizmy kontroli dostępu ograniczające możliwość tworzenia, modyfikowania lub zatwierdzania anotacji do uprawnionych podmiotów. | 1 |
| **1.2.2** | **Zweryfikuj, że** artefakty etykietowania są zabezpieczone kryptograficznymi mechanizmami zapewniania integralności. | 2 |
| **1.2.3** | **Zweryfikuj, że** informacje wrażliwe zawarte w etykietach są redagowane w celu usunięcia takich informacji, anonimizowane lub szyfrowane przed wykorzystaniem w jakimkolwiek artefakcie etykietowania. | 2 |

---

## C1.3 Zapewnianie jakości i bezpieczeństwa danych treningowych

Mechanizmy zapewniania jakości i bezpieczeństwa pomagają wykrywać uszkodzenia danych, zatruwanie danych, błędy etykietowania oraz możliwe do wykorzystania wzorce w zbiorach danych, zanim wpłyną one na zachowanie modelu. Potoki przetwarzania powinny łączyć automatyczną walidację, wykrywanie zatruwania danych, kontrolę jakości etykiet oraz analizę zniekształceń w danych.

| # | Opis | Poziom |
| :--------: | --------------------------------------------------------------------------------------------------------------------- | :---: |
| **1.3.1** | **Zweryfikuj, że** potoki trenowania i dostrajania modeli wykorzystują techniki wykrywania zatruwania danych w celu identyfikowania potencjalnych ataków polegających na zatruwaniu danych lub niezamierzonych uszkodzeń danych treningowych. | 2 |
| **1.3.2** | **Zweryfikuj, że** automatycznie generowane etykiety podlegają progom pewności i kontrolom spójności w celu wykrywania etykiet wprowadzających w błąd lub charakteryzujących się niskim poziomem pewności. | 2 |
| **1.3.3** | **Zweryfikuj, że** modele wykorzystywane do podejmowania decyzji istotnych dla bezpieczeństwa są oceniane pod kątem wzorców stronniczości. | 2 |
| **1.3.4** | **Zweryfikuj, że** niedozwolone treści są wykrywane i usuwane przed rozpoczęciem trenowania. | 2 |
| **1.3.5** | **Zweryfikuj, że** wdrożono mechanizmy obronne przed atakami typu clean-label poisoning. | 3 |

---

## Źródła

* [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
* [EU AI Act: Article 10: Data & Data Governance](https://artificialintelligenceact.eu/article/10/)
* [CISA Advisory: Securing Data for AI Systems](https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-142a)
* [MITRE ATLAS: Poison Training Data (AML.T0020)](https://atlas.mitre.org/techniques/AML.T0020)
* [ISO/IEC 42001:2023 Artificial Intelligence Management System](https://www.iso.org/standard/42001)
