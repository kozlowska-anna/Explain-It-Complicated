# Explain It Complicated™ [Math Slop]

# 08 · Niedokończoność jako wartość

### Czy Wszechświat ma backlog?

**Perfection is a dead end.**

*Because explaining it simply didn't work.*

---

## Prolog. Stan repozytoriów

Istnieją dwa sposoby uporządkowania niedokończonych projektów.

Pierwszy wymaga przejrzenia wszystkich repozytoriów, ustalenia priorytetów i wykonania zaległych prac.

W drugim zaczynamy od Philipa K. Dicka.

## 1. Zarzut wobec Stwórcy

Świat jest niedoskonały.

Na potwierdzenie tej tezy zgromadziliśmy przez wieki imponującą dokumentację. Powstały całe systemy filozoficzne i religijne próbujące wyjaśnić przyczyny tego stanu rzeczy.

Podczas jednej z rozmów, po przejściu od twórczości Philipa K. Dicka przez cyberpunk, solarpunk i gnostycyzm, pojawiła się pewna wątpliwość natury proceduralnej.

**Skąd wiemy, że świat został ukończony?**

Nie przedstawiono protokołu odbioru końcowego.

## 2. Hipoteza robocza

Przyjmijmy, że świat nadal powstaje, a my jesteśmy jego współtwórcami.

Hipoteza ta początkowo wydaje się niezwykle nobilitująca dla człowieka.

Nieco mniej po zapoznaniu się z jego możliwościami zarządzania własnym grafikiem, planami, oczekiwaniami, emocjami, ciałem oraz zawartością lodówki.

**Współtwórca Wszechświata. Trzeci raz przekłada pranie na jutro.**

Mamy zatem niedoskonałych współtwórców niedoskonałej rzeczywistości, którzy sami również pozostają w trakcie tworzenia.

Co więcej, uczestniczą we własnym tworzeniu.

Sytuacja robi się interesująca.

## 3. Matematyczne konsekwencje osiągnięcia doskonałości

Załóżmy na potrzeby niniejszego nadużycia matematycznego, że potrafimy określić stopień doskonałości świata za pomocą jednej liczby.

$$
D\in[0,1]
$$

Gdzie:

- $D=0$ — pozostawiono na potrzeby teoretyczne,
- $D=1$ — osiągnięto doskonałość.

Pozostały potencjał poprawy wynosi:

$$
P=1-D
$$

| Stopień doskonałości | Potencjał poprawy |
|---:|---:|
| 10% | 90% |
| 50% | 50% |
| 99% | 1% |
| 100% | 0% |

Gratulacje.

Osiągnęliśmy stan, w którym nie możemy już niczego ulepszyć.

**Proszę zwolnić dział rozwoju.**

## 4. Reklamacja ze strony Wyobraźni

W powyższym rozumowaniu popełniliśmy jednak dość istotny błąd.

Założyliśmy, że znamy wszystkie kryteria doskonałości.

Że przyszłość może jedynie poprawiać wyniki w kategoriach, które już dzisiaj potrafimy sobie wyobrazić.

Tymczasem przed wynalezieniem muzyki instrumentalnej trudno byłoby ocenić jakość orkiestry symfonicznej.

Przed powstaniem fotografii świat nie cierpiał na niedostatek dobrych fotografii.

Przed powstaniem pierwszej powieści nikomu nie brakowało jej ekranizacji.

A jednak z jakiegoś powodu wszystkie te rzeczy zaistniały.

Czy świat był wcześniej uboższy o coś, czego jeszcze nie było komu zapragnąć?

**Czy coś, co jeszcze nie zaistniało, można w ogóle uznać za brak?**

## 5. Rozszerzenie przestrzeni doskonałości

Przyjmijmy, że ogólny stopień doskonałości świata jest średnią ocen w poszczególnych kategoriach.

$$
D=\frac{1}{k}\sum_{i=1}^{k}d_i
$$

Każdą kategorię oceniamy w skali od zera do jednego. Wszystkim przypisujemy jednakową wagę, ponieważ dyskusja nad wagami mogłaby uniemożliwić dalszy rozwój cywilizacji.

Załóżmy, że udało nam się osiągnąć doskonałość we wszystkich pięciu znanych nam dziedzinach.

$$
\mathbf{d}=(1,1,1,1,1)
$$

$$
D=\frac{5}{5}=1
$$

Po czym przychodzi ktoś z nowym pomysłem.

$$
\mathbf{d}'=(1,1,1,1,1,0)
$$

Nic się nie zepsuło.

Nie utraciliśmy żadnej z dotychczasowych zdobyczy.

A jednak, przyjmując zerowy stopień realizacji nowego pomysłu, poziom doskonałości świata właśnie spadł ze 100% do 83,33%.

$$
D'=\frac{5}{6}\approx 0{,}8333
$$

**Samym aktem wyobrażenia sobie nowej możliwości pogorszyliśmy ocenę rzeczywistości.**

Można zatem podejrzewać, że szczególnie twórcze jednostki przyczyniają się do systematycznego obniżania poziomu doskonałości świata.

Należałoby się im bliżej przyjrzeć.

## 6. Wszechświat jako backlog

Osoby zajmujące się rozwojem oprogramowania mogą znać to zjawisko z autopsji.

Zamykamy jedno zadanie.

W trakcie jego realizacji odkrywamy trzy kolejne.

Zamykamy następne.

Pojawiają się cztery nowe.

Po wyjątkowo produktywnym tygodniu otwieramy listę zadań i z niepokojem stwierdzamy, że na początku tygodnia mieliśmy znacznie mniej do zrobienia.

Spróbujmy opisać ten proces matematycznie.

Niech:

- $B_0$ — początkowa liczba zadań,
- $n$ — liczba ukończonych zadań,
- $R$ — średnia liczba nowych zadań powstających w wyniku ukończenia jednego zadania.

Wówczas:

$$
B_n=B_0-n+nR
$$

Po uproszczeniu:

$$
\boxed{B_n=B_0+n(R-1)}
$$

Nazwijmy $R$ **współczynnikiem reprodukcji zadań**.

Przyjmijmy, że rozpoczynamy z dziesięcioma zadaniami, a realizacja każdego z nich generuje średnio trzy kolejne.

$$
B_0=10,\qquad R=3
$$

| Ukończone zadania | Nowo powstałe zadania | Pozostało do zrobienia |
|---:|---:|---:|
| 0 | 0 | 10 |
| 1 | 3 | 12 |
| 10 | 30 | 30 |
| 100 | 300 | 210 |
| 1 000 | 3 000 | 2 010 |
| 1 000 000 | 3 000 000 | 2 000 010 |

Po wykonaniu miliona zadań mamy do zrobienia ponad dwa miliony.

Proszę sobie wyobrazić rozmowę roczną z przełożonym.

— Jak oceniasz swoją produktywność w minionym roku?

— Wykonałam milion zadań.

— A ile miałaś do zrobienia na początku roku?

— Dziesięć.

— Ile zostało?

— Dwa miliony dziesięć.

## 7. Klasyfikacja projektów według współczynnika reprodukcji zadań

| Współczynnik | Interpretacja |
|---|---|
| $R=0$ | Zadania nie mają potomstwa. |
| $0<R<1$ | Istnieją szanse na ukończenie projektu. |
| $R=1$ | Zapewniliśmy sobie stałe zatrudnienie. |
| $R>1$ | Projekt wykazuje zdolność do samodzielnego rozwoju. |
| $R\gg1$ | Rozpoczęliśmy współpracę z AI. |

Rozpatrzmy przez chwilę optymistyczny przypadek, w którym $R<1$.

Przy założeniu stałego współczynnika reprodukcji możemy wyznaczyć liczbę zadań potrzebnych do opróżnienia backlogu.

$$
B_0+n(R-1)=0
$$

$$
\boxed{n=\frac{B_0}{1-R}}
$$

Dla $B_0=10$ i $R=0{,}9$ otrzymujemy:

$$
n=\frac{10}{1-0{,}9}=100
$$

Projekt zostanie ukończony po wykonaniu zaledwie stu zadań.

Dziesięciokrotnie więcej, niż planowano.

Warunkiem powodzenia jest utrzymanie założonego współczynnika reprodukcji.

Zaleca się ograniczenie kontaktów z osobami kreatywnymi.

---

Szczególnie interesujący jest jednak przypadek, w którym $R>1$.

Przy utrzymaniu stałego współczynnika:

$$
\lim_{n\to\infty} B_n=\infty
$$

Im więcej pracy wykonujemy, tym bardziej oddalamy się od jej zakończenia.

W konsekwencji najskuteczniejszą metodą ograniczenia przyrostu liczby zadań staje się zaprzestanie ich wykonywania.

Zagadnienie to częściowo omówiono już w odcinku 05, poświęconym [prokrastynacji jako niedocenianej formie sprawczości](../05-prokrastynacja/README.md).

## 8. Czy cywilizacja ma zaległości?

Pojawia się jednak pewien problem interpretacyjny.

Czy przed wynalezieniem teleskopu ludzkość miała zaległości w fotografowaniu odległych galaktyk?

Czy przed odkryciem elektryczności należało już uwzględnić w planach rozwoju cywilizacji problem utylizacji zużytych akumulatorów?

Czy pierwsi konstruktorzy komputerów powinni byli przewidzieć konieczność opracowania aplikacji pomagającej użytkownikowi zarządzać listą zadań powstałych w wyniku korzystania z komputera?

Niektóre zadania możemy odkryć dopiero dzięki realizacji wcześniejszych.

Co więcej, część z nich wcześniej w ogóle nie mogła istnieć.

Być może zatem nasz backlog wymaga podziału.

$$
\boxed{B=Z+M}
$$

Gdzie:

- $Z$ — niezrealizowane zobowiązania,
- $M$ — odkryte możliwości, których realizacji jeszcze się nie podjęliśmy.

Rozważmy dwie cywilizacje.

| | Cywilizacja A | Cywilizacja B |
|---|---:|---:|
| Niezrealizowane zobowiązania | 90 | 10 |
| Odkryte możliwości | 10 | 990 |
| Łączny backlog | 100 | 1 000 |

Cywilizacja B ma dziesięciokrotnie większy backlog.

A jednak istnieją pewne przesłanki, żeby rozważyć przeprowadzkę.

**Cywilizacja może mieć coraz mniej problemów i coraz więcej do zrobienia.**

### Korekta księgowa

W świetle powyższego spadek doskonałości świata do 83,33% w rozdziale 5 należy uznać za błąd księgowy.

Nowy pomysł zaksięgowano jako zaległość, choć był możliwością.

Zjawisko to można zaobserwować również w skali pojedynczego człowieka.

W poniedziałek odkrywasz, że można by nauczyć się włoskiego.

We wtorek masz już wyrzuty sumienia, że jeszcze się go nie uczysz.

Nie znasz ani jednego nowego słowa po włosku, ale udało się wygenerować zaległość edukacyjną.

Przemiana

$$
M\xrightarrow{\text{wyrzuty sumienia}}Z
$$

zachodzi bez wykonania jakiejkolwiek pracy.

**Jest to prawdopodobnie jedna z najbardziej energooszczędnych metod produkcji zobowiązań.**

## 9. Alternatywny wskaźnik sukcesu

Dotychczas wartość wykonanej pracy próbowaliśmy określać między innymi na podstawie liczby rozwiązanych problemów.

Spróbujmy przez chwilę zainteresować się również liczbą nowych możliwości, które dzięki tej pracy powstały.

Wynalezienie pisma.

Wynalezienie druku.

Rozwój komputerów.

Powstanie internetu.

Rozwój sztucznej inteligencji.

Trudno byłoby wskazać wiele osiągnięć cywilizacyjnych, które w tak spektakularny sposób przyczyniły się do zwiększenia liczby rzeczy pozostających do zrobienia.

Gdyby ich twórców rozliczano wyłącznie ze zmniejszania backlogu, mogliby mieć pewne trudności z uzyskaniem premii.

Oczywiście nie każda nowa możliwość jest wartościowa. Niektóre są kosztowne, szkodliwe albo zwyczajnie głupie.

Na potrzeby dalszych badań należałoby więc opracować metodę oceny wartości powstających możliwości.

Dopisano do backlogu.

## 10. Niedoskonałość a niedokończoność

Być może niesłusznie używamy tych pojęć zamiennie.

Drzewo może być doskonale zdrowym drzewem i nadal rosnąć.

Człowiek może być zadowolony ze swojego życia i nadal być ciekawy, kim jeszcze mógłby się stać.

Świat może być wart zachowania i jednocześnie wart zmieniania.

Niedokończoność dopuszcza powstawanie wartości, których brak nie był wcześniej odczuwany.

A to prowadzi do kolejnej, nieco kłopotliwej hipotezy.

**Tworzenie może wynikać z nadmiaru możliwości również w sytuacji całkowitego braku niedostatku.**

Być może do powstania ruchu wystarczy ciekawość.

## 11. Teodycea dla początkujących programistów

Jeżeli zamiarem Stwórcy było stworzenie kolejnych twórców, pozostawienie świata niedokończonym mogło być całkiem rozsądną decyzją projektową.

W przeciwnym razie pierwszego dnia po powołaniu ich do istnienia należałoby ich poinformować, że wszystko zostało już wymyślone, wykonane i doprowadzone do doskonałości.

Mogą podziwiać.

Dotykanie eksponatów zabronione.

---

Jeżeli jednak stworzenie kolejnych twórców było jednym z zadań Stwórcy, to po jego pomyślnej realizacji liczba osób generujących nowe zadania zaczęła rosnąć.

Wprowadzono również możliwość tworzenia kolejnych twórców.

Następnie twórcy przystąpili do konstruowania sztucznej inteligencji.

W tym miejscu tracimy możliwość wiarygodnego oszacowania współczynnika $R$.

## 12. Wniosek

> **Niedokończoność świata jest zaproszeniem do współtworzenia.**

Pozostaje jeszcze pytanie, czy sam Stwórca byłby zainteresowany tym, co z tego wyniknie.

Jeżeli bowiem, jak zauważyliśmy przy innej okazji,

> Sztuka zaczyna się tam, gdzie twórca zaskakuje sam siebie.

to być może również stworzenie świata miało pewne ambicje artystyczne.

---

## Konflikt interesów

W trakcie przygotowywania niniejszej rozprawy zwrócono autorce uwagę, że przedstawiona argumentacja stanowi wyjątkowo wygodne uzasadnienie dla utrzymywania licznych projektów informatycznych w różnych stadiach zaawansowania.

Autorka potwierdziła, że formułowała tę myśl już z takim przeznaczeniem.

W toku dalszych prac badawczych udało się przejść od filozoficznego usprawiedliwienia wielkości własnego backlogu do próby ustanowienia go wskaźnikiem sukcesu.

**Badanie zakończyło się wynikiem korzystnym dla strony finansującej.**

---

## Proponowany wpis do README

**Status projektu**

🟢 Aktywny  
🟢 Rozwijany  
🟢 Niedokończony z przyczyn filozoficznych

---

## Epilog. Weryfikacja eksperymentalna

Przed rozpoczęciem pracy nad niniejszym artykułem liczba zadań wynosiła jeden.

- [x] Napisać odcinek o niedokończoności.

W trakcie jego przygotowywania pojawiły się kolejne.

- [ ] Zbadać, czy ciekawość jest wystarczającą przyczyną ruchu.
- [ ] Opracować metodę wyceny nowo powstałych możliwości.
- [ ] Ustalić, czy doskonałość może być procesem.
- [ ] Rozważyć, czy Stwórca może zaskoczyć samego siebie.
- [ ] Zmierzyć współczynnik reprodukcji zadań w projektach rozwijanych z AI.

Podstawiamy do wzoru.

$$
B_1=1+1\cdot(5-1)=5
$$

Zadanie wykonano w 100%.

Liczba pozycji w backlogu wzrosła o 400%.

**Model zachował się zgodnie z przewidywaniami.**

### Ponowna kontrola księgowa

Po zastosowaniu wyników badań przeprowadzonych w rozdziale 8 dokonano ponownej klasyfikacji pozycji w backlogu.

$$
Z_1=0
$$

$$
M_1=5
$$

| Wskaźnik | Przed napisaniem artykułu | Po napisaniu artykułu |
|---|---:|---:|
| Niezrealizowane zobowiązania | 1 | 0 |
| Odkryte możliwości dalszych badań | 0 | 5 |
| Wielkość backlogu | 1 | 5 |
| Realizacja pierwotnego zobowiązania | 0% | 100% |

Okazuje się, że można wykonać wszystko, co się zamierzało, i mieć po zakończeniu pracy więcej do zrobienia niż przed jej rozpoczęciem.

Co więcej, można się z tego cieszyć.

**Projekt ukończono, nie wyczerpując jego możliwości.**

---

*25 grudnia 2026 r.*

*Dalsze prace nad teorią mogłyby doprowadzić do jej ukończenia.*

*Zdecydowano się nie podejmować tego ryzyka.*
