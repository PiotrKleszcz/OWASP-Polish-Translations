
# C4 Bezpieczeństwo infrastruktury, konfiguracji i wdrażania

## Cel zabezpieczeń

Niniejszy rozdział dotyczy wzmacniania zabezpieczeń komponentów infrastruktury specyficznych dla AI przed kradzieżą modeli, wyciekiem danych oraz niepożądanym przenikaniem danych między dzierżawcami.

---

## C4.1 Izolacja i walidacja obciążeń AI w środowiskach sandbox

Niezaufane modele AI muszą być izolowane w bezpiecznych środowiskach sandbox, a wrażliwe obciążenia AI chronione za pomocą zaufanych środowisk wykonawczych (Trusted Execution Environments, TEE) oraz technologii przetwarzania poufnego (confidential computing).

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------ | :---: |
| **4.1.1** | **Zweryfikuj, że** modele AI są uruchamiane w odizolowanych środowiskach sandbox. | 1 |
| **4.1.2** | **Zweryfikuj, że** podczas ładowania artefaktów modeli egzekwowana jest jawna lista dozwolonych formatów serializacji, które nie umożliwiają wykonywania dowolnego kodu podczas deserializacji. | 1 |
| **4.1.3** | **Zweryfikuj, że** przed załadowaniem modelu przeprowadzana jest atestacja obciążenia, zapewniająca dowód, że środowisko wykonawcze nie zostało poddane nieautoryzowanym modyfikacjom. | 3 |
| **4.1.4** | **Zweryfikuj, że** usługi poufnego wnioskowania (confidential inference) chronią wagi modelu podczas działania za pomocą odizolowanych środowisk wykonawczych. | 3 |

---

## C4.2 Bezpieczeństwo sprzętu AI

Komponenty sprzętowe specyficzne dla AI, w tym procesory graficzne (GPU), jednostki przetwarzania tensorowego (TPU) oraz wyspecjalizowane akceleratory AI, muszą być odpowiednio zabezpieczone.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------ | :---: |
| **4.2.1** | **Zweryfikuj, że** oprogramowanie układowe akceleratorów AI (GPU) ma przypisaną określoną wersję, jest podpisane kryptograficznie, a jego atestacja jest przeprowadzana podczas uruchamiania systemu. | 2 |
| **4.2.2** | **Zweryfikuj, że** wykonywanie operacji w zaufanym środowisku wykonawczym (TEE) zapewnia izolację wymuszaną sprzętowo, szyfrowanie pamięci oraz ochronę integralności. | 3 |
| **4.2.3** | **Zweryfikuj, że** integralność akceleratorów AI (GPU) jest sprawdzana za pomocą sprzętowych mechanizmów atestacji przed wykonaniem każdego obciążenia. | 3 |
| **4.2.4** | **Zweryfikuj, że** pamięć akceleratorów (GPU) jest izolowana pomiędzy obciążeniami za pomocą mechanizmów partycjonowania, a pomiędzy zadaniami przeprowadzana jest sanityzacja pamięci. | 3 |
| **4.2.5** | **Zweryfikuj, że** połączenia między akceleratorami są ograniczone do zatwierdzonych topologii i uwierzytelnionych punktów końcowych. | 3 |

---

## C4.3 Bezpieczeństwo brzegowych i rozproszonych systemów AI

Rozproszone wdrożenia AI, obejmujące przetwarzanie brzegowe (edge computing), uczenie federacyjne (federated learning) oraz architektury wielolokalizacyjne, muszą być odpowiednio zabezpieczone.

| # | Opis | Poziom |
| :--------: | ------------------------------------------------------------------------------------------ | :---: |
| **4.3.1** | **Zweryfikuj, że** brzegowe urządzenia AI uwierzytelniają się w centralnej infrastrukturze za pomocą silnych mechanizmów uwierzytelniania. | 1 |
| **4.3.2** | **Zweryfikuj, że** modele wdrażane na urządzeniach brzegowych lub mobilnych są podpisywane kryptograficznie podczas pakowania, a środowisko wykonawcze urządzenia weryfikuje te podpisy lub sumy kontrolne przed załadowaniem modelu lub rozpoczęciem wnioskowania. | 2 |
| **4.3.3** | **Zweryfikuj, że** środowiska wykonawcze wnioskowania egzekwują izolację procesów, pamięci i dostępu do plików. | 3 |
| **4.3.4** | **Zweryfikuj, że** wagi modeli oraz wrażliwe parametry przechowywane lokalnie są szyfrowane z wykorzystaniem sprzętowo zabezpieczonych magazynów kluczy lub bezpiecznych enklaw. | 3 |
| **4.3.5** | **Zweryfikuj, że** modele dołączone do aplikacji mobilnych, IoT lub wbudowanych są szyfrowane podczas przechowywania i odszyfrowywane wyłącznie w zaufanym środowisku wykonawczym lub bezpiecznej enklawie, co uniemożliwia ich bezpośrednie wyodrębnienie z pakietu aplikacji lub systemu plików. | 3 |

---

## Źródła

* [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
* [NIST SP 800-190: Application Container Security Guide](https://csrc.nist.gov/pubs/sp/800/190/final)
* [NSA/CISA Kubernetes Hardening Guidance](https://www.cisa.gov/news-events/alerts/2022/03/15/updated-kubernetes-hardening-guide)
* [Confidential Computing Consortium](https://confidentialcomputing.io/)
