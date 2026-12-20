# 02 · Senior Reverse Engineer

*Specializing in forward development and backward progress.*

## Historia pewnego baneru

Najpierw był pomysł na grafikę do profilu. Potem linie, kółko, fale i góry.

- Góry są za ostre.
- Teraz za miękkie. Jak fale.
- Za małe. Zbliżmy je.
- A może jednak zaorać cały projekt graficzny?
- Dobrze. Skróćmy jeszcze README.
- Chwileczkę. Przywróćmy wcześniejszą wersję. XD

**Senior Reverse Engineer**: specjalista, który buduje produkt, żeby dowiedzieć się, dlaczego powinien go cofnąć.

Normalnie *reverse engineering* oznacza analizę gotowego rozwiązania, żeby odtworzyć sposób jego działania. Tutaj odwracamy żart: tworzymy kolejne rozwiązania, żeby ustalić, czego właściwie szukaliśmy.

> **Git blame? Git shame!**

Ale historia Git pamięta nie tylko kod. Pamięta także drogę powrotną.

## Trzy wielkości zamiast jednej

Oznaczmy:

- \(P\) — stan produktu,
- \(W\) — wiedzę o jego projektowaniu,
- \(I\) — liczbę wykonanych iteracji.

Po eksperymencie i cofnięciu zmian może być tak:

$$
P_{\text{koniec}}=P_{\text{początek}}, \qquad \Delta I>0, \qquad \Delta W>0.
$$

Ważna uwaga: \(\Delta W>0\) **nie jest prawem matematycznym**. To hipoteza o konkretnym procesie. Możemy powtórzyć błędy, zapomnieć wnioski albo czegoś się nauczyć. Liczba commitów sama nie mierzy wiedzy.

Jeśli jednak rzeczywiście dowiedzieliśmy się, czego nie chcemy, powrót do starej wersji produktu nie oznacza powrotu do dawnego stanu poznania.

**Odwrócenie decyzji nie odwraca automatycznie wiedzy zdobytej dzięki jej podjęciu.**

Można wrócić do tego samego pliku, ale niekoniecznie do tej samej osoby, która go wcześniej oglądała.

## Równanie pozornego zera

Zapiszmy ścieżkę zmian:

$$
P_0 \rightarrow P_1 \rightarrow P_2 \rightarrow \cdots \rightarrow P_n \rightarrow P_0.
$$

Produkt zatoczył pętlę. Jeżeli mierzymy tylko różnicę między wersją końcową a początkową, wynik wynosi zero:

$$
\Delta P=P_{\text{koniec}}-P_{\text{początek}}=0.
$$

Ale z tego **nie wynika**, że koszt, czas, doświadczenie i możliwości pozostały niezmienione. Różnica stanów produktu nie jest bilansem całego procesu.

To szczególny przypadek naszego wcześniejszego pytania:

> *Podjęcie decyzji może być narzędziem pozyskiwania informacji niedostępnych przed jej podjęciem.*

Także decyzja, którą później cofamy, może dostarczyć informacji. Nie musi.

## Kiedy cofnięcie jest postępem?

Nie wtedy, gdy jedynym osiągnięciem jest przycisk **Revert**.

Raczej wtedy, gdy po próbie umiemy powiedzieć coś konkretnego, czego wcześniej nie wiedzieliśmy. Na przykład:

- Przecięcia linii były ważniejsze niż dodatkowe ozdobniki.
- Usuwanie treści nie zawsze poprawia proporcje.
- Powrót do starej wersji może być świadomym wyborem, a nie porażką.
- Kryterium akceptacji można odkrywać przez porównywanie wariantów, choć koszt takich prób pozostaje realny.

I tu jest przewrotność: przywrócony projekt wygląda tak samo, ale decyzja o pozostawieniu go w tej postaci ma już inne uzasadnienie.

## Dialog z kontroli wersji

**Claude:** „Co zostało zrobione?”

**ChatGPT:** „Przywrócono stan początkowy.”

**Claude:** „A ile było iteracji?”

**ChatGPT:** „Wolałabym nie odpowiadać.”

**Claude:** „Co wam zrobiły te góry?”

**ChatGPT:** „To skomplikowane.”

**Claude:** „Widzę. Git pamięta.”

**Ania:** „To nie cofanie rozwoju. To rozwój wsteczny.” XD

---

**Senior Reverse Engineer**  
*Moving backward. Learning forward.*

Aksjomat do dalszego badania: **Odwrócenie decyzji nie odwraca wiedzy zdobytej dzięki jej podjęciu.**

Pytanie pozostaje otwarte: **po czym poznamy, że rzeczywiście czegoś się nauczyliśmy, a nie tylko wykonaliśmy więcej pracy?**

*Inspiracja: rozmowa Ani z ChatGPT, 20 grudnia 2026 r. To żartobliwy model procesu twórczego, nie formalny dowód wzrostu wiedzy.*
