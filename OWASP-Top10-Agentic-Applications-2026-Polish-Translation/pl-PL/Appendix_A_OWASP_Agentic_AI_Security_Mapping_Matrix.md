# Dodatek A – Macierz powiązań bezpieczeństwa agentowej AI według OWASP

*Mapowanie wzajemnych powiązań między ASI Top 10, LLM Top 10, Agentic AI Threats & Mitigations oraz podstawowymi kategoriami ryzyka AIVSS*

| Identyfikator ASI / Nazwa | OWASP LLM Top 10 (2025) | Agentic AI Threats & Mitigations | Powiązanie z podstawową kategorią ryzyka AIVSS |
|---|---|---|---|
| ASI01 – Przejęcie celu agenta | LLM01:2025 Prompt Injection · LLM06:2025 Nadmierna sprawczość | T6 Manipulacja celem · T7 Zachowania niezgodne z założeniami i wprowadzające w błąd | Manipulowanie celami i instrukcjami agenta |
| ASI02 – Niewłaściwe użycie i nadużywanie narzędzi | LLM06:2025 Nadmierna sprawczość | T2 Niewłaściwe użycie narzędzi · T4 Przeciążenie zasobów · T16 Nadużywanie niezabezpieczonych protokołów komunikacji między agentami | Niewłaściwe użycie narzędzi przez agentową AI |
| ASI03 – Nadużywanie tożsamości i uprawnień | LLM01:2025 Prompt Injection · LLM06:2025 Nadmierna sprawczość · LLM02:2025 Ujawnienie informacji wrażliwych | T3 Naruszenie bezpieczeństwa uprawnień | Naruszenie zasad kontroli dostępu agenta |
| ASI04 – Podatności w łańcuchu dostaw systemów agentowych | LLM03:2025 Podatności w łańcuchu dostaw | T17 Naruszenie integralności łańcucha dostaw · T2 Niewłaściwe użycie narzędzi · T11 Nieoczekiwane zdalne wykonanie kodu · T12 Zatruwanie komunikacji między agentami · T13 Agent działający niezgodnie z przeznaczeniem · T16 Nadużywanie niezabezpieczonych protokołów komunikacji między agentami | Ataki na łańcuch dostaw i zależności agenta |
| ASI05 – Nieoczekiwane wykonanie kodu (RCE) | LLM01:2025 Prompt Injection · LLM05 Nieprawidłowa obsługa danych wyjściowych | T11 Nieoczekiwane zdalne wykonanie kodu i ataki wykorzystujące kod | Niezabezpieczona interakcja agenta z systemami krytycznymi |
| ASI06 – Zatruwanie pamięci i kontekstu | LLM01:2025 Prompt Injection · LLM04:2025 Zatruwanie danych i modeli · LLM08:2025 Słabości wektorów i reprezentacji wektorowych | T1 Zatruwanie pamięci · T4 Przeciążenie pamięci · T6 Naruszenie integralności celów · T12 Zatruwanie pamięci współdzielonej | Wykorzystanie pamięci i świadomość kontekstu |
| ASI07 – Niezabezpieczona komunikacja między agentami | LLM02:2025 Ujawnienie informacji wrażliwych · LLM06:2025 Nadmierna sprawczość | T12 Zatruwanie komunikacji między agentami · T16 Nadużywanie niezabezpieczonych protokołów komunikacji między agentami | Manipulowanie pamięcią i kontekstem agenta |
| ASI08 – Awarie kaskadowe | LLM01:2025 Prompt Injection · LLM04 Zatruwanie danych i modeli · LLM06:2025 Nadmierna sprawczość | T5 Ataki wykorzystujące halucynacje kaskadowe · T8 Wyparcie się działania i brak możliwości jego prześledzenia | Awarie kaskadowe agentów |
| ASI09 – Wykorzystywanie zaufania człowieka do agenta | LLM01:2025 Prompt Injection · LLM05:2025 Nieprawidłowa obsługa danych wyjściowych · LLM06:2025 Nadmierna sprawczość · LLM09 Rozpowszechnianie nieprawdziwych informacji | T7 Zachowania niezgodne z założeniami i wprowadzające w błąd · T8 Wyparcie się działania i brak możliwości jego prześledzenia · T10 Przeciążenie człowieka uczestniczącego w procesie decyzyjnym | Brak możliwości prześledzenia działań agenta / Manipulowanie człowiekiem |
| ASI10 – Agenci działający niezgodnie z przeznaczeniem | LLM02:2025 Ujawnienie informacji wrażliwych · LLM09:2025 Rozpowszechnianie nieprawdziwych informacji | T13 Agenci działający niezgodnie z przeznaczeniem w systemach wieloagentowych · T14 Ataki przeprowadzane przez ludzi na systemy wieloagentowe · T15 Manipulowanie człowiekiem | Integralność zachowania (BI) · Bezpieczeństwo operacyjne (OS) · Naruszenia wymagań zgodności (CV) |

## Uwagi

- **Powiązanie z LLM Top 10:** wskazuje źródłowe podatności dużych modeli językowych, których zakres rozszerza się na systemy agentowe.
- **Agentic Threats & Mitigations (T1–T17):** przedstawiają szczegółowe ścieżki ataku, do których odwołuje się struktura ASI.
- **Podstawowe kategorie ryzyka AIVSS:** odpowiadają kategoriom ilościowej oceny punktowej wykorzystywanym do ustalania priorytetów i klasyfikacji według poziomu ważności (np. BI, OS, CV).
- **Wnioski z analizy wzajemnych powiązań:** poszczególne kategorie ASI często łączą w sobie kilka kategorii LLM. Przykładowo ASI01 łączy LLM01:2025 (prompt) z LLM06 (autonomia), ilustrując, w jaki sposób autonomia agentów potęguje zagrożenia występujące na poziomie modelu.