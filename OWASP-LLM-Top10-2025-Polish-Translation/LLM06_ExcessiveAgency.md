**LLM06:2025 Nadmierna sprawczość**

**Opis**

System oparty na LLM często otrzymuje od swojego twórcy pewien zakres
sprawczości: możliwość wywoływania funkcji lub współdziałania z innymi
systemami za pośrednictwem rozszerzeń (przez różnych dostawców
nazywanych również narzędziami, umiejętnościami lub wtyczkami) w celu
podejmowania działań w odpowiedzi na polecenie. Decyzja o tym, które
rozszerzenie wywołać, może również zostać przekazana „agentowi” LLM,
który ustala ją dynamicznie na podstawie polecenia wejściowego lub
wyniku LLM. Systemy oparte na agentach zazwyczaj wielokrotnie wywołują
LLM, wykorzystując wyniki poprzednich wywołań do ugruntowania i
ukierunkowania kolejnych.

Nadmierna sprawczość to podatność umożliwiająca wykonanie szkodliwych
działań w odpowiedzi na nieoczekiwane, niejednoznaczne lub zmanipulowane
wyniki LLM, niezależnie od tego, co powoduje nieprawidłowe działanie
LLM. Typowe czynniki wyzwalające to:

-   halucynacja/konfabulacja spowodowana źle skonstruowanymi,
    niezłośliwymi poleceniami lub po prostu słabo działającym modelem,

-   bezpośrednie/pośrednie wstrzyknięcie polecenia przez złośliwego
    użytkownika, wcześniejsze wywołanie złośliwego/przejętego
    rozszerzenia lub (w systemach wieloagentowych/współpracujących)
    złośliwego/przejętego agenta współpracującego.

Pierwotną przyczyną Nadmiernej sprawczości jest zazwyczaj co najmniej
jeden z poniższych czynników:

-   nadmierna funkcjonalność,

-   nadmierne uprawnienia,

-   nadmierna autonomia.

Nadmierna sprawczość może prowadzić do szerokiego zakresu skutków w
obszarze poufności, integralności i dostępności, a ich rodzaj zależy od
tego, z jakimi systemami może współdziałać aplikacja oparta na LLM.

Uwaga: Nadmierna sprawczość różni się od Niebezpiecznego przetwarzania
wyników (Insecure Output Handling), które dotyczy niewystarczającej
weryfikacji wyników LLM.

**Typowe przykłady ryzyka**

**1. Nadmierna funkcjonalność**

Agent LLM ma dostęp do rozszerzeń zawierających funkcje, które nie są
potrzebne do zamierzonego działania systemu. Przykładowo programista
musi przyznać agentowi LLM możliwość odczytywania dokumentów z
repozytorium, ale wybrane przez niego rozszerzenie strony trzeciej
umożliwia również modyfikowanie i usuwanie dokumentów.

**2. Nadmierna funkcjonalność**

Rozszerzenie mogło zostać przetestowane na etapie rozwoju i zastąpione
lepszą alternatywą, ale pierwotna wtyczka nadal pozostaje dostępna dla
agenta LLM.

**3. Nadmierna funkcjonalność**

Wtyczka LLM o otwartej funkcjonalności nie filtruje prawidłowo
instrukcji wejściowych pod kątem poleceń wykraczających poza to, co jest
niezbędne do zamierzonego działania aplikacji. Na przykład rozszerzenie
do uruchamiania jednego określonego polecenia powłoki nie zapobiega
skutecznie wykonywaniu innych poleceń powłoki.

**4. Nadmierne uprawnienia**

Rozszerzenie LLM ma w systemach w dalszych etapach przetwarzania
uprawnienia, które nie są potrzebne do zamierzonego działania aplikacji.
Na przykład rozszerzenie przeznaczone do odczytu danych łączy się z
serwerem bazy danych przy użyciu tożsamości, która ma nie tylko
uprawnienia SELECT, ale również UPDATE, INSERT i DELETE.

**5. Nadmierne uprawnienia**

Rozszerzenie LLM zaprojektowane do wykonywania operacji w kontekście
pojedynczego użytkownika uzyskuje dostęp do systemów w dalszych etapach
przetwarzania przy użyciu ogólnej tożsamości o wysokich uprawnieniach.
Na przykład rozszerzenie do odczytu magazynu dokumentów bieżącego
użytkownika łączy się z repozytorium dokumentów za pomocą
uprzywilejowanego konta, które ma dostęp do plików wszystkich
użytkowników.

**6. Nadmierna autonomia**

Aplikacja lub rozszerzenie oparte na LLM nie weryfikuje i nie zatwierdza
niezależnie działań o dużym wpływie. Na przykład rozszerzenie
umożliwiające usuwanie dokumentów użytkownika usuwa je bez
jakiegokolwiek potwierdzenia ze strony użytkownika.

**Strategie zapobiegania i ograniczania skutków**

Następujące działania mogą zapobiec Nadmiernej sprawczości:

**1. Minimalizuj liczbę rozszerzeń**

Ogranicz rozszerzenia, które agenci LLM mogą wywoływać, do niezbędnego
minimum. Na przykład, jeśli system oparty na LLM nie wymaga możliwości
pobierania zawartości adresu URL, takie rozszerzenie nie powinno być
udostępniane agentowi LLM.

**2. Minimalizuj funkcjonalność rozszerzeń**

Ogranicz funkcje zaimplementowane w rozszerzeniach LLM do niezbędnego
minimum. Na przykład rozszerzenie uzyskujące dostęp do skrzynki
pocztowej użytkownika w celu podsumowywania wiadomości e-mail może
wymagać jedynie możliwości ich odczytu, dlatego nie powinno zawierać
innych funkcji, takich jak usuwanie lub wysyłanie wiadomości.

**3. Unikaj rozszerzeń o otwartej funkcjonalności**

W miarę możliwości unikaj rozszerzeń o otwartej funkcjonalności (np.
uruchamiających polecenie powłoki, pobierających zawartość adresu URL
itp.) i stosuj rozszerzenia o bardziej szczegółowo określonej
funkcjonalności. Na przykład aplikacja oparta na LLM może potrzebować
zapisać pewne wyniki w pliku. Gdyby zaimplementowano to za pomocą
rozszerzenia uruchamiającego funkcję powłoki, zakres niepożądanych
działań byłby bardzo duży (można by wykonać dowolne inne polecenie
powłoki). Bezpieczniejszą alternatywą byłoby zbudowanie dedykowanego
rozszerzenia do zapisu plików, które implementuje wyłącznie tę konkretną
funkcjonalność.

**4. Minimalizuj uprawnienia rozszerzeń**

Ogranicz uprawnienia przyznawane rozszerzeniom LLM w innych systemach do
niezbędnego minimum, aby zawęzić zakres niepożądanych działań. Na
przykład agent LLM, który korzysta z bazy danych produktów w celu
przedstawiania klientowi rekomendacji zakupowych, może potrzebować
jedynie dostępu do odczytu tabeli „products”. Nie powinien mieć dostępu
do innych tabel ani możliwości wstawiania, aktualizowania lub usuwania
rekordów. Należy to egzekwować, nadając odpowiednie uprawnienia
bazodanowe tożsamości, której rozszerzenie LLM używa do łączenia się z
bazą danych.

**5. Wykonuj rozszerzenia w kontekście użytkownika**

Śledź autoryzację i zakres bezpieczeństwa użytkownika, aby zapewnić, że
działania podejmowane w jego imieniu są wykonywane w systemach w
dalszych etapach przetwarzania w kontekście tego konkretnego użytkownika
i z minimalnymi niezbędnymi uprawnieniami. Na przykład rozszerzenie LLM
odczytujące repozytorium kodu użytkownika powinno wymagać
uwierzytelnienia użytkownika za pośrednictwem OAuth z minimalnym
wymaganym zakresem.

**6. Wymagaj zatwierdzenia przez użytkownika**

Stosuj kontrolę z udziałem człowieka (human-in-the-loop), aby działania
o dużym wpływie wymagały zatwierdzenia przez człowieka przed ich
wykonaniem. Można ją zaimplementować w systemie w dalszym etapie
przetwarzania (poza zakresem aplikacji LLM) lub w samym rozszerzeniu
LLM. Na przykład aplikacja oparta na LLM, która tworzy i publikuje
treści w mediach społecznościowych w imieniu użytkownika, powinna
zawierać procedurę zatwierdzania przez użytkownika w rozszerzeniu
realizującym operację „publikuj”.

**7. Pełne pośrednictwo**

Implementuj autoryzację w systemach w dalszych etapach przetwarzania,
zamiast polegać na tym, że LLM zdecyduje, czy dane działanie jest
dozwolone. Egzekwuj zasadę pełnego pośrednictwa (complete mediation),
tak aby wszystkie żądania kierowane do systemów w dalszych etapach
przetwarzania za pośrednictwem rozszerzeń były weryfikowane pod kątem
zgodności z politykami bezpieczeństwa.

**8. Sanityzuj dane wejściowe i wyniki LLM**

Postępuj zgodnie z najlepszymi praktykami bezpiecznego programowania,
np. stosując rekomendacje OWASP zawarte w ASVS (Application Security
Verification Standard), ze szczególnym uwzględnieniem sanityzacji danych
wejściowych. W potokach rozwoju oprogramowania stosuj statyczne testy
bezpieczeństwa aplikacji (SAST) oraz dynamiczne i interaktywne testy
aplikacji (DAST, IAST).

Poniższe opcje nie zapobiegną Nadmiernej sprawczości, ale mogą
ograniczyć rozmiar wyrządzonych szkód:

-   Rejestruj i monitoruj aktywność rozszerzeń LLM oraz systemów w
    dalszych etapach przetwarzania, aby wykrywać miejsca, w których
    zachodzą niepożądane działania, i odpowiednio na nie reagować.

-   Wprowadź ograniczanie częstotliwości żądań, aby zmniejszyć liczbę
    niepożądanych działań, które mogą zostać wykonane w danym okresie,
    co zwiększa szansę na wykrycie niepożądanych działań dzięki
    monitorowaniu, zanim dojdzie do poważnych szkód.

**Przykładowe scenariusze ataków**

Aplikacja osobistego asystenta oparta na LLM otrzymuje za pośrednictwem
rozszerzenia dostęp do skrzynki pocztowej danej osoby w celu
podsumowywania treści przychodzących wiadomości e-mail. Do realizacji
tej funkcji rozszerzenie potrzebuje możliwości odczytu wiadomości, ale
wtyczka wybrana przez twórcę systemu zawiera również funkcje wysyłania
wiadomości. Aplikacja jest ponadto podatna na atak pośredniego
wstrzyknięcia polecenia, w którym złośliwie spreparowana przychodząca
wiadomość e-mail nakłania LLM do wydania agentowi polecenia przeszukania
skrzynki odbiorczej użytkownika pod kątem informacji poufnych i
przekazania ich na adres e-mail atakującego. Można by tego uniknąć
poprzez:

-   wyeliminowanie nadmiernej funkcjonalności przez użycie rozszerzenia,
    które implementuje wyłącznie możliwość odczytu poczty,

-   wyeliminowanie nadmiernych uprawnień przez uwierzytelnianie w
    usłudze poczty e-mail użytkownika za pośrednictwem sesji OAuth z
    zakresem tylko do odczytu i/lub

-   wyeliminowanie nadmiernej autonomii przez wymaganie, aby użytkownik
    ręcznie przejrzał każdą wiadomość przygotowaną przez rozszerzenie
    LLM i sam kliknął „wyślij”.

Alternatywnie rozmiar wyrządzonych szkód można by ograniczyć,
wprowadzając ograniczanie częstotliwości żądań w interfejsie wysyłania
poczty.

**Linki referencyjne**

1.  [Slack AI data exfil from private
    channels](https://promptarmor.substack.com/p/slack-ai-data-exfiltration-from-private):
    **PromptArmor**

2.  [Rogue Agents: Stop AI From Misusing Your
    APIs](https://www.twilio.com/en-us/blog/rogue-ai-agents-secure-your-apis):
    **Twilio**

3.  [Embrace the Red: Confused Deputy
    Problem](https://embracethered.com/blog/posts/2023/chatgpt-cross-plugin-request-forgery-and-prompt-injection./):
    **Embrace The Red**

4.  [NeMo-Guardrails: Interface
    guidelines](https://github.com/NVIDIA/NeMo-Guardrails/blob/main/docs/security/guidelines.md):
    **NVIDIA Github**

5.  [Simon Willison: Dual LLM
    Pattern](https://simonwillison.net/2023/Apr/25/dual-llm-pattern/):
    **Simon Willison**

6.  [Sandboxing Agentic AI Workflows with
    WebAssembly](https://developer.nvidia.com/blog/sandboxing-agentic-ai-workflows-with-webassembly/)
    **NVIDIA, Joe Lucas**
