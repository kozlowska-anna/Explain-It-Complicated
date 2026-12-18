# Rachunek na dwóch krzesłach

[← Historia spotkania](../README.md) · [Kto już o tym pisał i po co?](lektury.md)

## 1. Które działanie odwraca spotkanie?

Ustalmy, co opisuje stan sali. Wystarczą nam dwie informacje, liczba obecnych osób $n$ i zbiór melodii $A$, które umiesz zagrać samodzielnie.

Jeśli ktoś tylko wejdzie i zaraz wyjdzie, stan wróci do punktu wyjścia. Jeśli w międzyczasie nauczy Cię melodii $b$, przebieg wygląda tak.

$$
(1,A)\longrightarrow (2,A)\longrightarrow
(2,A\cup\{b\})\longrightarrow (1,A\cup\{b\}).
$$

Wejście i wyjście znoszą się w pierwszej współrzędnej. W drugiej zachodzi ścisła nierówność

$$
|A| < |A\cup\{b\}| \quad\Longleftrightarrow\quad b\notin A.
$$

Oto najprostsza sprawdzalna wersja wyjściowego pomysłu. Zakładamy skończony repertuar i zachowanie wszystkich wcześniej znanych utworów. Gdy już znasz melodię $b$, dostajesz równość.

## 2. Skąd bierze się dwójka?

Niech $A$ i $B$ oznaczają początkowe repertuary dwóch osób. Zbiór $C$ zawiera utwory stworzone wspólnie, których wcześniej nie było w żadnym z tych repertuarów. Dla tej próby zakładamy, że obie osoby opanowały cały materiał i każda potrafi go wykonać samodzielnie.

$$
A'=B'=A\cup B\cup C,\qquad C\cap(A\cup B)=\varnothing.
$$

W repertuarze pierwszej osoby przybyły utwory znane wcześniej tylko drugiej oraz wszystkie nowe. Analogicznie liczymy przyrost drugiej osoby.

$$
\Delta_A=|A'|-|A|=|B\setminus A|+|C|
$$

$$
\Delta_B=|B'|-|B|=|A\setminus B|+|C|
$$

Po dodaniu stron dostajemy

$$
\boxed{\Delta_A+\Delta_B=|A\triangle B|+2|C|}.
$$

Różnica symetryczna $A\triangle B$ zbiera utwory, które na początku znała dokładnie jedna osoba. Każdy z nich zyskuje jednego nowego wykonawcę. Każdy wspólnie stworzony utwór od razu zyskuje dwoje. Stąd współczynnik 2.

W opowieści z sali prób $A=\{a\}$, $B=\{b\}$, $C=\{c\}$. Prawa strona daje $2+2\cdot1=4$. Lewa strona daje $(3-1)+(3-1)=4$. Liczymy pary „osoba potrafi zagrać utwór”. Liczba różnych utworów zwiększyła się tylko o $|C|=1$.

### Kiedy oboje odchodzą bogatsi?

Z dwóch wzorów wynika dokładny warunek. Wystarczy choć jeden nowy, wspólnie opanowany utwór. Jeśli niczego nie stworzyli, każde musi znać na początku przynajmniej jeden utwór nieznany drugiemu.

Sprawdźmy przypadek $A=\{a\}$, $B=\{a,b\}$, $C=\varnothing$. Pierwsza osoba zyskuje jeden utwór. Druga wychodzi z takim samym repertuarem. Dodatnia suma korzyści nie gwarantuje wzajemności.

### Co z duetem, którego żadna osoba nie potrafi zagrać sama?

Przyjmijmy, że obie osoby znają już te same melodie i podczas próby tworzą utwór wymagający dwóch wykonawców. Na scenie przybyła jedna możliwość. W repertuarach solowych przybyło zero. Właśnie dlatego w dowodzie potrzebne było założenie o samodzielnym wykonaniu.

Gdy uwzględnimy zapominanie i częściową naukę, nadal możemy policzyć wynik. Dla dowolnego końcowego repertuaru $A'$ zachodzi

$$
|A'|-|A|=|A'\setminus A|-|A\setminus A'|.
$$

Prawa strona to liczba utworów, które doszły, pomniejszona o liczbę utraconych. Wynik może mieć dowolny znak.

## 3. Bogatsza niż kiedy?

Porównanie z własną przeszłością mierzy zmianę. Jeśli pytamy o wpływ spotkania, potrzebujemy dwóch wyników z tej samej chwili $t$.

$$
D(t)=K_{\text{po spotkaniu}}(t)-K_{\text{bez spotkania}}(t).
$$

Każdy wynik mierzymy w pojedynkę, w tych samych jednostkach. Dla jednej osoby obserwujemy tylko jeden z dwóch możliwych przebiegów. W eksperymencie z losowym przydziałem można oszacować średni efekt, porównując wyniki grup. [Laughlin opisuje taki pomysł na pomiar transferu](lektury.md#2-co-zostaje-po-pracy-w-grupie).

## 4. Czy korzyść może dalej rosnąć?

Wybierzmy chwilę rozstania jako $t=0$. Mierzymy teraz dodatni, ciągły wskaźnik sprawności. Wprowadzamy pomocniczy model, w którym wartość początkową bez spotkania ustalamy na 1.

$$
K_0(t)=e^{rt},\qquad K_1(t)=(1+g)e^{(r+\delta)t}.
$$

Współczynnik $g>-1$ opisuje względną różnicę w chwili rozstania. Parametr $r$ określa tempo wzrostu bez spotkania, a $\delta$ zmianę tego tempa. Dzielimy wyniki stronami.

$$
R(t)=\frac{K_1(t)}{K_0(t)}=(1+g)e^{\delta t}.
$$

| Parametry | W chwili rozstania | Po 10 jednostkach czasu |
|---|---:|---:|
| $g=0{,}2$, $\delta=0$ | 1,20 | 1,20 |
| $g=0$, $\delta=0{,}02$ | 1,00 | 1,22 |
| $g=0{,}2$, $\delta=-0{,}02$ | 1,20 | 0,98 |

Tabela pokazuje iloraz $R$. W pierwszym wierszu przewaga względna wynosi stale 20%. W drugim pomiar tuż po rozstaniu zupełnie przeoczyłby późniejszą korzyść. W trzecim początkowa przewaga znika po około $\ln(1{,}2)/0{,}02\approx9{,}12$ jednostki czasu.

W tym modelu dwa dokładne pomiary ilorazu w różnych chwilach pozwalają wyznaczyć zmianę tempa.

$$
\delta=\frac{\ln R(t_2)-\ln R(t_1)}{t_2-t_1},\qquad t_2>t_1.
$$

W prawdziwym badaniu trzeba jeszcze uwzględnić niepewność pomiaru, sprawdzić założenie o stałych tempach i uzasadnić wybór grupy porównawczej. Liczby w tabeli są wymyślone. Model ilustruje hipotezę. Nie wiemy, czy rozwój konkretnej osoby przebiega wykładniczo.

## 5. Co właściwie udało się udowodnić?

Przy podanych założeniach umiemy policzyć przyrost repertuarów i dokładnie wskazać warunki obopólnej korzyści. Słowo „zazwyczaj” z pierwotnego pytania wymagałoby już danych o częstości takich spotkań. Jeszcze osobną decyzją byłoby uznanie, że liczba utworów dobrze opisuje wartość relacji.

Czasem po całej próbie potrafisz zagrać dokładnie tyle samo utworów co przedtem. Tyle że po raz pierwszy masz ochotę zagrać je komuś.
