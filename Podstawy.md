# Pomocne polecenia
## Budowanie kompilatora
```make compiler```
## Użycie nowego kompilatora do skopiowania main.nl do cache_nl/main.c
```make main```
## Kompilowanie cache_nl/main.c do binarki
```make main_exe```
## Budowanie kompilatora na bieżąco
Polecenie ```make ide``` w katalogu nl będzie na bieżąco kompilować projekt po każdej zmianie w pliku *.nl kompilatora. Po każdej takiej zmianie wywołanie ```make main``` powinno kompilować main już nowym kompilatorem.

Może nie działać w przypadku większych zmian, wtedy trzeba zrekompilować cały projekt poleceniem ```make compiler```

## Skok do definicji funkcji/typu
Po skopiowaniu pliku  utils/ctags/.ctags do ~/ można używać ctags do skakania do definicji. Trzeba zainstalować ctags i wywołać ```ctags -R .``` w katalogu nl/.

Sposób skakania zależy od edytora, na przykład w vimie trzeba dodać do .vimrc linijkę ```set iskeyword+=:```, żeby vim traktował dwukropek jako część nazwy. Wtedy wciśnięcie ```Ctrl-]```, kiedy pod kursorem jest identyfikator skoczy do jego definicji. Wrócić można ```Ctrl-t```.

# Code style
* Wcięcia tabami
* Linie do 120 znaków
* Typujemy każdą nową funkcję. Jeśli nic nie zwraca, to jest typu ```ptd::void()```.
* Typujemy każdy nowy argument
* Białe znaki w wyrażeniach:
```
if (warunek) {
} elsif (warunek) {
} else {
}

for var a (arr) {
}

match (variant) case :case1 {
} case :case2(var param) {
}

def fun(a) : ptd::void() {
}

fun(a);
```

# Debugowanie
## die
Polecenie ```die``` zabija proces kompilatora i generuje stacktrace do pliku nl/nl_logs/stacktrace_timestamp_c.csv
## Wypisywanie na stdout
```c_fe_lib::print(string)```
## Wypisywanie do pliku
```c_fe_lib::string_to_file('file content', 'path/to/file')```
## Serializacja struktur
```dfile::ssave(struct)``` bierze dowolną zmienną i zwraca string

```dfile::sload(str)``` bierze stringa i zwraca zdeserializowaną zmienną
