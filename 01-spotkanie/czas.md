# Co jest odwrotnością spotkania?

[← Historia spotkania](../README.md) · [Rachunek na dwóch krzesłach](rachunek.md)

W sali prób wiszą dwa zegary. Pierwszy zatrzymujemy, kiedy ktoś wychodzi. Drugi właśnie wtedy uruchamiamy.

Pierwszy pokazuje, ile czasu spędziliśmy razem. Drugi odmierza czas od rozstania. Kiedy na drugim minie dziesięć lat, pierwszy wciąż będzie pokazywał 47 minut.

## 1. Przed spotkaniem, w jego trakcie i po nim

Oznaczmy długość próby przez $\tau$, a chwilę rozstania przez $t=0$. Wtedy spotkanie zaczyna się w chwili $t=-\tau$.

| Kiedy | Co chcemy wiedzieć |
|---|---|
| Przed spotkaniem | Co każda osoba już umiała? Z czym przyszła? |
| Przez wspólne $\tau$ minut | Czego się od siebie nauczyliśmy? Co udało nam się stworzyć? |
| W chwili rozstania i później | Co potrafię zrobić sama od razu, a co dopiero po jakimś czasie? |

Wróćmy do [pierwszej próby](../README.md). W parze $(n,k)$ pierwsza liczba mówi, ile osób jest w sali. Druga mówi, ile melodii umiesz zagrać samodzielnie.

$$
(1,1)\xrightarrow{\text{wejście}}(2,1)
$$

$$
(2,1)\xrightarrow{\text{47 minut wspólnej gry}}(2,3)
$$

$$
(2,3)\xrightarrow{\text{wyjście}}(1,3)
$$

Na liście obecności wszystko się zgadza. Była jedna osoba i jest jedna. W repertuarze mamy $3>1$.

Gdybyście przez te same 47 minut w milczeniu czekali na stroiciela, mogłoby się skończyć na $(1,1)$. Zegar w obu przypadkach pokazałby dokładnie to samo.

## 2. Trzecia melodia po dziesięciu latach

Zmieńmy jeden szczegół historii. Na próbie nie udaje się skończyć trzeciej melodii.

Ktoś przed wyjściem mówi jeszcze „A gdyby zamienić te dwa takty miejscami?”. Próbujesz. Brzmi okropnie. Wracacie do poprzedniej wersji.

Dziesięć lat później otwierasz stary zeszyt. Przez te lata zmienił się sposób, w jaki grasz. Przychodzi Ci do głowy tamto zdanie. Zamieniasz takty.

Teraz pasują.

### Kiedy właściwie pojawiła się korzyść?

Policzmy, ile z tych trzech melodii potrafisz zagrać od początku do końca. Wyobraźmy sobie, że przy samodzielnej pracy też udałoby Ci się ukończyć dwie, a bez zapamiętanej podpowiedzi trzecia wciąż czekałaby w zeszycie.

| Pomiar | Po wspólnej próbie $K_1$ | Po próbie solo $K_0$ | Różnica $D$ |
|---|---:|---:|---:|
| Tuż po próbie | 2 | 2 | 0 |
| Dziesięć lat później | 3 | 2 | +1 |

$$
D(t)=K_1(t)-K_0(t)
$$

$$
D(0)=0,\qquad D(10\ \text{lat})=1>0.
$$

W dniu rozstania w obu wersjach umiesz zagrać tyle samo melodii. W jednej z nich pamiętasz jeszcze pewne zdanie. **Pierwszy pomiar nie wykrył tej różnicy, bo nikt nie pytał o zdania.**

To przykład możliwego przebiegu zdarzeń. Gdybyś sama wpadła później na ten sam pomysł, w ostatnim polu tabeli mogłoby pozostać zero. Samo wspomnienie czyjejś podpowiedzi nie rozstrzyga, jak potoczyłoby się życie bez niej.

## 3. Ile trzeba pamiętać, żeby cofnąć spotkanie?

Uprośćmy sprawę do jednej melodii $b$. Przed próbą Twój repertuar to zbiór $A$. Po próbie na pewno umiesz zagrać $b$. Pozostałe utwory pamiętasz jak wcześniej.

$$
F_b(A)=A\cup\{b\}.
$$

Spróbujmy odwrócić tę operację. Na końcu znasz melodie $a$ i $b$. Co umiałaś na początku?

$$
F_b(\{a\})=\{a,b\}
$$

$$
F_b(\{a,b\})=\{a,b\}
$$

Obie odpowiedzi pasują. Gdyby istniała funkcja odwrotna, musiałaby dla tego samego wyniku zwrócić dwa różne zbiory. To niemożliwe. Wykreślenie $b$ też zawodzi. W drugiej historii pozbawiłoby Cię melodii, którą znałaś, zanim ta osoba weszła do sali.

W tym małym modelu wystarczy dopisać do wyniku **jeden bit pamięci**. Zapisujemy w nim odpowiedź na pytanie, czy znałaś melodię $b$ przed spotkaniem.

| Odpowiedź | Jak odzyskać początkowy repertuar |
|---|---|
| Tak | Zostaw końcowy zbiór bez zmian. |
| Nie | Usuń z niego $b$. |

Jeśli wiemy, której melodii dotyczyła próba, dla każdego możliwego wyniku istnieją dokładnie dwa repertuary początkowe. Bez dodatkowej informacji są nie do odróżnienia. Dlatego w tym modelu jeden bit to dokładnie tyle, ile trzeba.

To pozwala odtworzyć dawną listę utworów. Do odtworzenia tamtego popołudnia lista jest trochę za krótka.

---

Ktoś wchodzi. Ktoś wychodzi. Po dziesięciu latach, przy dwóch taktach, wciąż jeszcze gracie razem.
