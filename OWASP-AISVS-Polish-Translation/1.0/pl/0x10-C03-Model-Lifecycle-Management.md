
# C3 Zarządzanie cyklem życia modelu i kontrola zmian

## Cel zabezpieczeń

Niniejszy rozdział dotyczy kontroli zmian w modelach w celu zapobiegania wdrażaniu nieautoryzowanych lub niebezpiecznych modyfikacji w środowisku produkcyjnym.

---

## C3.1 Autoryzacja i integralność modelu

Do środowisk produkcyjnych powinny trafiać wyłącznie autoryzowane modele o zweryfikowanej integralności.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------------------------------- | :---: |
| **3.1.1** | **Zweryfikuj, że** rejestr modeli prowadzi inwentarz wszystkich wdrożonych artefaktów modeli oraz informacji o ich pochodzeniu. | 1 |
| **3.1.2** | **Zweryfikuj, że** wszystkie artefakty modeli (wagi, konfiguracje, tokenizatory, modele bazowe, modele po dostrojeniu, adaptery oraz modele bezpieczeństwa i zgodności z politykami) są podpisywane kryptograficznie przez uprawnione podmioty. | 2 |
| **3.1.3** | **Zweryfikuj, że** podpisy kryptograficzne modeli są weryfikowane podczas dopuszczania do wdrożenia oraz przy ich ładowaniu. | 2 |

---

## C3.2 Walidacja i testowanie modeli

Przed wdrożeniem modele muszą przejść określone procedury walidacji bezpieczeństwa i oceny bezpieczeństwa ich działania.

| # | Opis | Poziom |
| :--------: | --------------------------------------------------------------------------------------------------------------- | :---: |
| **3.2.1** | **Zweryfikuj, że** przed wdrożeniem modele przechodzą automatyczne testy walidacji danych wejściowych, testy oceny bezpieczeństwa działania oraz testy sanityzacji danych wyjściowych. | 1 |
| **3.2.2** | **Zweryfikuj, że** modele poddane kwantyzacji po zakończeniu trenowania są ponownie oceniane przed wdrożeniem przy użyciu tego samego zestawu testów bezpieczeństwa działania i zgodności z założeniami (alignment), przeprowadzanych na skompresowanym artefakcie modelu. | 2 |
| **3.2.3** | **Zweryfikuj, że** zmiany dostawcy modelu, jego wersji lub sposobu kierowania żądań do modelu powodują ponowną ocenę bezpieczeństwa przed dalszym użytkowaniem. | 3 |

---

## C3.3 Kontrolowane wdrażanie i wycofywanie zmian

Wdrożenia modeli muszą podlegać kontroli i monitorowaniu oraz umożliwiać cofnięcie zmian w celu zapewnienia właściwego zarządzania cyklem życia.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------------------------------- | :---: |
| **3.3.1** | **Zweryfikuj, że** wdrożenia produkcyjne wykorzystują mechanizmy stopniowego wdrażania zmian z automatycznymi wyzwalaczami przywracania poprzedniej wersji. | 2 |
| **3.3.2** | **Zweryfikuj, że** mechanizmy wycofywania zmian umożliwiają przywrócenie pełnego stanu modelu. | 2 |
| **3.3.3** | **Zweryfikuj, że** wersje modeli działające równolegle korzystają z odizolowanych stanów środowiska wykonawczego, tak aby zasoby współdzielone specyficzne dla AI nie były współdzielone pomiędzy wdrożeniami. | 2 |

---

## C3.4 Bezpieczne praktyki programistyczne

Środowiska opracowywania modeli muszą być oddzielone od środowisk produkcyjnych.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------------------------------- | :---: |
| **3.4.1** | **Zweryfikuj, że** komponenty środowiska wykonawczego specyficzne dla AI nie są współdzielone pomiędzy odrębnymi środowiskami (np. deweloperskim, przedprodukcyjnym i produkcyjnym). | 1 |
| **3.4.2** | **Zweryfikuj, że** środowiska trenowania i dostrajania modeli są odizolowane od środowisk produkcyjnych. | 2 |

---

## C3.5 Potoki dostrajania modeli

Potoki dostrajania modeli obejmują operacje o wysokim poziomie uprawnień, które mogą zmieniać zachowanie wdrożonych modeli na dużą skalę. Potoki wieloetapowe zwiększają to ryzyko, ponieważ naruszenie bezpieczeństwa na dowolnym etapie pośrednim może doprowadzić do powstania nieznacznie zmodyfikowanego artefaktu, który zostanie zaakceptowany przez kolejne etapy.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------------------------------- | :---: |
| **3.5.1** | **Zweryfikuj, że** modele wykorzystywane w dostrajaniu metodą RLHF są wersjonowane, a ich integralność jest weryfikowana przed wykorzystaniem w procesie trenowania. | 2 |
| **3.5.2** | **Zweryfikuj, że** etapy trenowania metodą RLHF obejmują automatyczne wykrywanie zjawisk reward hacking (manipulowanie mechanizmem nagrody) lub nadmiernej optymalizacji modelu nagrody. | 3 |
| **3.5.3** | **Zweryfikuj, że** w wieloetapowych potokach dostrajania integralność danych wyjściowych każdego etapu jest weryfikowana przed ich wykorzystaniem przez kolejny etap. | 3 |
| **3.5.4** | **Zweryfikuj, że** punkty kontrolne dostrajania są rejestrowane jako odrębne artefakty. | 3 |

---

## Źródła

* [MITRE ATLAS](https://atlas.mitre.org/)
* [OWASP AI Testing Guide](https://owasp.org/www-project-ai-testing-guide/)
* [NIST SP 800-218A: Secure Software Development Practices for Generative AI](https://csrc.nist.gov/pubs/sp/800/218/a/final)
* [ISO/IEC 42001:2023 Artificial Intelligence Management System](https://www.iso.org/standard/42001)
* [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
======
