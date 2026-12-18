# Rachunek na dwóch krzesłach

[← Historia spotkania](../README.md) · [Kto już o tym pisał i po co?](lektury.md)

## 1. Które działanie odwraca spotkanie?

Zapiszmy stan jako parę $(n,A)$. Liczba $n$ mówi, ile osób jest w sali, a zbiór $A$ zawiera melodie, które umiesz zagrać samodzielnie.

Jeśli ktoś tylko wejdzie i zaraz wyjdzie, stan wróci do punktu wyjścia. Załóżmy teraz, że pomiędzy wejściem a wyjściem uczy Cię melodii $b$.

$$
(1,A)\longrightarrow (2,A)\longrightarrow
(2,A\cup\{b\})\longrightarrow (1,A\cup\{b\}).
$$

Wejście i wyjście znoszą się w pierwszej współrzędnej. Repertuar zwiększa się dokładnie wtedy, gdy melodia była dla Ciebie nowa.

$$
|A\cup\{b\}| > |A| \quad\Longleftrightarrow\quad b\notin A.
$$

Oto najprostsza sprawdzalna wersja wyjściowego pomysłu. Zakładamy skończony repertuar i zachowanie wszystkich wcześniej znanych utworów. Gdy już znasz melodię $b$, dostajesz równość.

Czy po samym zbiorze końcowym da się odtworzyć Twój repertuar sprzed próby? [W rozdziale o czasie sprawdzamy, czy ta operacja ma odwrotność](czas.md).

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

Oznaczmy przez $k$ liczbę melodii przed próbą. Po 47 minutach mogłabyś uzyskać wynik $K_1$ po próbie z drugą osobą albo $K_0$ po ćwiczeniu w pojedynkę. W obu przypadkach sprawdzamy, co umiesz zagrać sama.

Dodajmy i odejmijmy ten sam wynik $K_0$.

$$
\underbrace{K_1-k}_{\text{przyrost}} = \underbrace{K_0-k}_{\text{przyrost solo}} + \underbrace{K_1-K_0}_{\text{wpływ spotkania}}.
$$

W środkowym wierszu tabeli z opowieści mamy $k=1$ oraz $K_1=K_0=3$. Dostajemy $2=2+0$. Gdyby w pojedynkę udało Ci się dojść do czterech melodii, dostalibyśmy $2=3+(-1)$. W obu przypadkach Twój repertuar powiększył się o dwa utwory.

**Czy zero oznacza, że nic by się nie zmieniło?** Porównaj dwa możliwe repertuary po próbie. Po spotkaniu grasz utwory ze zbioru $S_1=\{a,b,c\}$, a po samotnym ćwiczeniu ze zbioru $S_0=\{a,d,e\}$. W obu zostaje pierwsza melodia $a$.

$$
|S_1|-|S_0|=0,\qquad |S_1\setminus S_0|=2.
$$

Liczba melodii jest taka sama. Dwie z nich potrafisz jednak zagrać tylko w tej wersji świata, w której doszło do spotkania.

Ustalmy czas trwania próby $\tau$ na 47 minut. Od chwili rozstania odmierzamy czas $t$. Możemy porównać obie wersje historii tuż po próbie ($t=0$) lub w dowolnej późniejszej chwili. Wpływ spotkania na mierzoną umiejętność oznaczmy przez $D(t)$.

$$
D(t)=K_1(t)-K_0(t).
$$

Oba wyniki muszą dotyczyć tej samej umiejętności i mieć te same jednostki. Dla jednej osoby obserwujemy tylko jeden z dwóch możliwych przebiegów. W eksperymencie z losowym przydziałem można oszacować średni efekt, porównując wyniki grup. [Laughlin opisuje taki pomysł na pomiar transferu](lektury.md#2-co-zostaje-po-pracy-w-grupie).

## 4. Czy korzyść może dalej rosnąć?

Zachowujemy ten sam początek pomiaru czasu. Mierzymy teraz dodatni, ciągły wskaźnik sprawności. Wprowadzamy pomocniczy model, w którym wartość początkową bez spotkania ustalamy na 1.

$$
K_0(t)=e^{rt},\qquad K_1(t)=(1+g)e^{(r+\delta)t}.
$$

Współczynnik $g>-1$ opisuje względną różnicę w chwili rozstania. Parametr $r$ określa względne tempo wzrostu bez spotkania, a $\delta$ zmianę tego tempa. Podzielmy wynik po spotkaniu przez odpowiadający mu wynik bez spotkania.

$$
R(t)=\frac{K_1(t)}{K_0(t)}=(1+g)e^{\delta t}.
$$

| Parametry | W chwili rozstania | Po 10 jednostkach czasu |
|---|---:|---:|
| $g=0{,}2$, $\delta=0$ | 1,20 | 1,20 |
| $g=0$, $\delta=0{,}02$ | 1,00 | 1,22 |
| $g=0{,}2$, $\delta=-0{,}02$ | 1,20 | 0,98 |

Tabela pokazuje iloraz $R$. W pierwszym wierszu przewaga względna wynosi stale 20%. W drugim pomiar tuż po rozstaniu zupełnie przeoczyłby późniejszą korzyść. W trzecim początkowa przewaga znika po około $\ln(1{,}2)/0{,}02\approx9{,}12$ jednostki czasu.

**Czy przewaga może rosnąć, choć względne tempo rozwoju się nie zmieniło?** Tak. Gdy $\delta=0$, iloraz $R(t)=1+g$ jest stały, a różnica $D(t)=g e^{rt}$ dla $g>0$ i $r>0$ rośnie. Załóżmy, że w pewnej chwili oba wyniki wynoszą 12 i 10. Po ich podwojeniu mamy 24 i 20. Różnica wzrosła z 2 do 4, a przewaga względna nadal wynosi 20%.

W tym modelu dwie dokładne wartości ilorazu w różnych chwilach pozwalają wyznaczyć zmianę względnego tempa wzrostu.

$$
\delta=\frac{\ln R(t_2)-\ln R(t_1)}{t_2-t_1},\qquad t_2>t_1.
$$

W prawdziwym badaniu trzeba jeszcze uwzględnić niepewność pomiaru, sprawdzić założenie o stałych tempach i uzasadnić wybór grupy porównawczej. Liczby w tabeli są wymyślone. Model ilustruje hipotezę. Nie wiemy, czy rozwój konkretnej osoby przebiega wykładniczo.

## 5. Co właściwie udało się udowodnić?

Przy podanych założeniach umiemy policzyć przyrost repertuarów i dokładnie wskazać warunki obopólnej korzyści. Słowo „zazwyczaj” z pierwotnego pytania wymagałoby już danych o częstości takich spotkań. Jeszcze osobną decyzją byłoby uznanie, że liczba utworów dobrze opisuje wartość relacji.

Czasem po całej próbie potrafisz zagrać dokładnie tyle samo utworów co przedtem. Tyle że po raz pierwszy masz ochotę zagrać je komuś.
