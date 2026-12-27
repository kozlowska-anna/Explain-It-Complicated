# Explain It Complicated™ [Math Slop]

# 09 · O przekraczaniu własnych oczekiwań i dzieleniu przez zero

*Czyli o matematycznych konsekwencjach niedoceniania siebie.*

*Because explaining it simply didn't work.*

---

## 1. Inspiracja naukowa

Podczas oglądania filmu science fiction klasy B „Gwiezdne wrota: Arka prawdy” (2008) natrafiono na następujące twierdzenie:

> Nie wiesz, na co cię stać, póki nie spróbujesz.

Twierdzenie, choć pozbawione aparatu matematycznego, wydało się na tyle interesujące, że postanowiono poddać je analizie.

Okoliczności sprzyjały badaniom. Zbliżał się koniec roku, a wraz z nim tradycyjny okres porównywania własnych osiągnięć z wcześniejszymi oczekiwaniami.

W ramach wywiadu z badaną zadano następujące pytanie:

— Gdybyś rok temu miała oszacować swoje możliwości w zakresie tworzenia aplikacji, projektowania gier, pisania seriali science fiction i publikowania rozprawek matematyczno-filozoficznych, to jak bardzo niedoszacowałabyś wynik?

— Zero procent.

Odpowiedź uznano początkowo za przejaw wyjątkowo wysokiej samooceny.

Po przeprowadzeniu dodatkowego wywiadu ustalono, że badana miała na myśli coś dokładnie przeciwnego.

## 2. Dwa rodzaje zera

Rozważmy dwie wypowiedzi:

- Niedoszacowałam swoich możliwości o 0%.
- Swoje szanse oszacowałam na 0%.

Pierwsza świadczy o doskonałej trafności prognozy (przy założeniu, że nie doszło również do przeszacowania).

Druga sugeruje, że przeprowadzenie eksperymentu uznano za przedsięwzięcie pozbawione większych perspektyw.

W obu przypadkach uzyskano identyczną wartość liczbową.

Różnica polegała na tym, czego dotyczyła.

Zjawisko to może częściowo wyjaśniać trudności komunikacyjne występujące również pomiędzy osobnikami posługującymi się tym samym językiem.

## 3. Formalizacja problemu

Na potrzeby dalszych rozważań porzućmy rachunek prawdopodobieństwa i przyjmijmy, że przedmiotem prognozy jest liczba zrealizowanych przedsięwzięć.

Niech:

- $E$ — oczekiwany wynik,
- $R$ — rzeczywisty wynik.

Przyjmijmy dodatkowo, że badana nie spodziewała się zrealizować żadnego z tych przedsięwzięć.

```math
E=0
```

Tymczasem obserwacja rzeczywistości pozwala stwierdzić, że:

```math
R>0
```

Dokładna wartość $R$ pozostaje przedmiotem dyskusji, ponieważ w czasie sporządzania zestawienia badana zdążyła ukończyć kolejne przedsięwzięcia.

Na szczęście dla dalszych obliczeń nie ma to większego znaczenia.

## 4. O ile niedoszacowano wyniku?

Przyjmując za punkt odniesienia rzeczywisty wynik, obliczamy względne niedoszacowanie:

```math
N=\frac{R-E}{R}\cdot100\%
```

Po podstawieniu:

```math
N=\frac{R-0}{R}\cdot100\%
```

```math
\boxed{N=100\%}
```

Badana niedoszacowała swojego wyniku o 100%.

Wynik jest jednoznaczny, elegancki i niezależny od liczby ukończonych w międzyczasie projektów.

Zachęceni powodzeniem pierwszych obliczeń postanowiliśmy zadać kolejne, pozornie równoważne pytanie.

## 5. O ile przekroczono własne oczekiwania?

Tym razem punktem odniesienia są pierwotne oczekiwania.

```math
P=\frac{R-E}{E}\cdot100\%
```

Po podstawieniu otrzymujemy wyrażenie:

```math
\frac{R-0}{0}\cdot100\%
```

W tym miejscu matematyka odmawia dalszej współpracy.

A przecież mieliśmy tylko podsumować rok.

## 6. Próba ratowania sytuacji za pomocą analizy matematycznej

Ponieważ bezpośrednie obliczenie wartości wyrażenia okazało się niemożliwe, postanowiono zbliżyć się do problemu ostrożnie, od prawej strony.

Przyjmijmy dla wygody, że $R=1$.

| Oczekiwany wynik | Przekroczenie oczekiwań |
|---:|---:|
| 1 | 0% |
| 0,5 | 100% |
| 0,1 | 900% |
| 0,01 | 9 900% |
| 0,001 | 99 900% |
| 0,0001 | 999 900% |
| 0 | Nie określono |

Obserwujemy interesującą prawidłowość.

Bez jakiejkolwiek poprawy rzeczywistego wyniku udało się osiągnąć spektakularny wzrost procentowy.

Wystarczyło systematycznie obniżać oczekiwania.

Formalnie:

```math
\lim_{E\to0^+}\frac{R-E}{E}=+\infty
\qquad (R>0)
```

Należy w tym miejscu podkreślić, że granica wyrażenia nie jest jego wartością w punkcie $E=0$.

W szczególności nie upoważnia nas to do stwierdzenia, że badana przekroczyła własne oczekiwania o nieskończenie wiele procent.

Choć badana przyjęłaby taki wynik z pewnym zadowoleniem.

## 7. Implikacje dla rozwoju osobistego

Na podstawie uzyskanych wyników można wyróżnić dwie podstawowe strategie zwiększania procentowego przekroczenia własnych oczekiwań:

1. Zwiększanie rzeczywistych osiągnięć.
2. Obniżanie oczekiwań.

Druga strategia wydaje się znacznie mniej pracochłonna.

Obarczona jest jednak pewnym ryzykiem. Zbyt konsekwentne jej stosowanie prowadzi do opuszczenia dziedziny funkcji.

W przypadku jednoczesnego braku oczekiwań i osiągnięć otrzymujemy wyrażenie:

```math
\frac{0-0}{0}
```

Tym samym człowiek, który niczego od siebie nie oczekiwał i niczego nie zrobił, oraz człowiek, który niczego od siebie nie oczekiwał i dokonał rzeczy niezwykłych, mogą otrzymać w arkuszu kalkulacyjnym identyczny komunikat:

**#DIV/0!**

Z punktu widzenia arkusza kalkulacyjnego obaj znajdują się w sytuacji problematycznej.

Analiza matematyczna okazuje się jednak bardziej spostrzegawcza.

W pierwszym przypadku:

```math
\lim_{E\to0^+}\frac{0-E}{E}\cdot100\%=-100\%
```

W drugim:

```math
\lim_{E\to0^+}\frac{R-E}{E}\cdot100\%=+\infty
\qquad (R>0)
```

Różnica wydaje się dość istotna.

Arkusz kalkulacyjny jej nie dostrzega.

Zaleca się nie powierzać mu oceny rocznej.

## 8. O pewnej niekonsekwencji badanej

W toku badań ujawniono jednak okoliczność wymagającą dodatkowego wyjaśnienia.

Skoro badana oceniała swoje szanse na zero, dlaczego w ogóle podjęła próbę?

Można przypuszczać, że w procesie podejmowania decyzji uczestniczył jeszcze jeden czynnik, nieuwzględniony w pierwotnym modelu.

Czynnik ten nie wymagał wysokiego prawdopodobieństwa sukcesu, gwarancji ukończenia przedsięwzięcia ani nawet szczególnie przekonującego uzasadnienia jego celowości.

Wystarczyło pytanie:

*„A ciekawe, czy się da?”*

Czytelników [poprzedniego odcinka](../08-niedokonczonosc/README.md) zapewne nie zaskoczy fakt, że w tym miejscu ponownie pojawia się **ciekawość**.

Wśród pozostawionych wówczas otwartych problemów badawczych znalazł się bowiem następujący:

> Zbadać, czy ciekawość jest wystarczającą przyczyną ruchu.

Odnotowano pierwszy przypadek ruchu pomimo braku oczekiwań.

## 9. O rozdzielności ambicji i oczekiwań

W toku dalszych badań zauważono, że przedstawiona w punkcie 7 strategia systematycznego obniżania oczekiwań została potraktowana z nieuzasadnionym lekceważeniem.

Postanowiono zatem sprawdzić, czy jej zastosowanie musi prowadzić do ograniczenia rozwoju osobistego.

W tym celu wprowadzono dodatkową zmienną:

- $A$ — ambicje, czyli wynik, który chcielibyśmy osiągnąć.

Dotychczas milcząco zakładano, że:

```math
A=E
```

Nie znaleziono jednak przekonującego uzasadnienia dla tego założenia.

Można przecież chcieć zbudować całe miasto, spodziewając się, że uda się postawić piekarnię.

Można również z dużym zainteresowaniem przystąpić do budowy tej piekarni.

Otrzymujemy zatem następujący przypadek:

```math
A\gg E
```

Wysokie ambicje przy niskich oczekiwaniach.

Obniżenie oczekiwań nie wymaga obniżenia ambicji. Może natomiast ograniczyć rozmiary potencjalnego rozczarowania, zachowując imponujące rozmiary przedsięwzięcia.

Z punktu widzenia zarządzania ryzykiem rozwiązanie to wydaje się godne dalszej uwagi.

## 10. O warunkach sprzyjających zaskoczeniu

Rozważmy teraz sytuację, w której rzeczywisty wynik spełnia nierówność:

```math
E<R<A
```

Badana osiągnęła więcej, niż się spodziewała, ale mniej, niż chciała.

W zależności od przyjętego punktu odniesienia można zatem stwierdzić, że:

- nie osiągnęła zamierzonego celu,
- przekroczyła własne oczekiwania.

Oba stwierdzenia są prawdziwe.

W szczególności możliwe jest jednoczesne pozostawanie daleko od realizacji własnych ambicji i bycie szczerze zachwyconym dotychczasowymi osiągnięciami.

Nie ukończono miasta.

Do piekarni można już wejść.

Obok stoi kamienica, której nikt się nie spodziewał.

Z przeprowadzonych obserwacji wynika, że istnienie niespodziewanej kamienicy może dostarczyć wystarczającej motywacji do wybudowania kolejnej.

## 11. Nieoczekiwane związki ze sztuką

Na tym etapie badań przypomniano sobie sformułowaną wcześniej, w zupełnie innych okolicznościach, definicję sztuki:

> Sztuka zaczyna się tam, gdzie twórca zaskakuje sam siebie. Dopiero życie podejmuje próbę realizacji tego zaskoczenia.

W świetle powyższej definicji należy ponownie rozważyć znaczenie oczekiwań w procesie twórczym.

Jeżeli twórca dokładnie przewidział rezultat swojej pracy, a następnie zrealizował go zgodnie z przewidywaniami, możemy mieć do czynienia z doskonałym rzemiosłem.

Jeżeli jednak w trakcie pracy odkrył coś, czego sam nie przewidział, pojawia się pewna szczególna możliwość.

Twórca może stać się pierwszym zaskoczonym odbiorcą własnego dzieła.

Do wystąpienia tego zjawiska nie jest nawet konieczne ukończenie dzieła.

W chwili, w której twórca zaskoczył sam siebie, pojawiła się sztuka.

Konieczność wybudowania pozostałych kamienic jest już problemem życia.

W tym miejscu odnotowano niepokojącą zgodność uzyskanych wyników z wnioskami z poprzedniej publikacji dotyczącej wartości niedokończoności.

## 12. Wnioski

Powróćmy do twierdzenia stanowiącego inspirację niniejszej pracy.

> Nie wiesz, na co cię stać, póki nie spróbujesz.

Warto zauważyć, że autorzy twierdzenia nie zagwarantowali powodzenia eksperymentu. Nie zapewnili również, że jego wynik będzie dla eksperymentatora satysfakcjonujący.

Obiecali jedynie możliwość uzyskania wiedzy, której wcześniej nie posiadał.

Jest to, jak na kino klasy B, wyjątkowo uczciwa metodologicznie propozycja.

Pozostaje jednak pewien problem.

W trakcie podejmowania kolejnych prób człowiek nabywa umiejętności, których nie posiadał przed rozpoczęciem eksperymentu.

Tym samym przedmiot badania ulega zmianie w wyniku przeprowadzanego badania.

Być może więc nawet najdokładniejsza ocena naszych dzisiejszych możliwości nie pozwala określić możliwości człowieka, którym się staniemy, próbując.

Wobec powyższego proponuje się następujące zalecenia:

1. Zachować wysokie ambicje.
2. Zachować umiar w oczekiwaniach.
3. Nie ograniczać ciekawości.
4. Pozostawić sobie możliwość zaskoczenia samego siebie.

Nie ustalono optymalnych wartości poszczególnych parametrów.

Istnieje uzasadnione podejrzenie, że próba ich dokładnego ustalenia mogłaby utrudnić realizację punktu czwartego.

### Uwaga dotycząca stosowania zaleceń

W związku z przedstawionymi wynikami należy przestrzec przed nadmierną gorliwością w obniżaniu oczekiwań.

O ile systematyczne zmniejszanie mianownika może przynosić spektakularne rezultaty, o tyle sprowadzenie go do zera uniemożliwia ocenę skuteczności zastosowanej metody za pomocą omawianego wskaźnika.

Zaleca się zatem zachowanie dodatniego poziomu oczekiwań.

```math
E>0
```

Dolną granicę ustalono na poziomie zera.

Dopuszcza się dowolne zbliżanie się do niej. Osiągnięcie jej jest niewskazane.

---

## Epilog

Autorka przekroczyła własne oczekiwania w stopniu matematycznie nieokreślonym.

Wśród osiągnięć, których nie przewidziała, znalazło się również napisanie niniejszej pracy.

W pierwotnych założeniach miała to być krótka rozprawka o dzieleniu przez zero.

Nie przewidywano sformułowania strategii rozwoju osobistego, ponownego odkrycia roli ciekawości ani powiązania uzyskanych wyników z teorią sztuki.

**Autorka jest nieco zaskoczona.**

W świetle przyjętej w punkcie 11 definicji okoliczność ta może mieć daleko idące konsekwencje dla klasyfikacji niniejszej publikacji.

```math
R\leftarrow R+1
```

Nie wpłynie to na wynik obliczeń.
