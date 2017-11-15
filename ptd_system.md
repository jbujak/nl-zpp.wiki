# cross_type
Zwraca przecięcie (część wspólną) dwóch typów. Przecięcie typów to typ mogący przechowywać wartości obu typów, będący możliwie najmniejszy.

# check_assignment_info
Sprawdza czy można przypisać jeden typ na drugi.

# get_ref_in_type
Dodaje do argumentu refs wszystkie referencje do innych typów z definicji danego typu (dane przez @module::type).

# get_print_tct_type_name
Funkcja zwracająca nazwę typu w celu wypisania jej do celów debugowania.

# ptd_system::can_delete
jeśli mamy ciąg typów, z których każdy odwołuje się do następnego, to funkcja zwraca ostatni typ z tego ciągu. Np. jeśli mamy typ main::a => @main::b, typ main::b => @main::c oraz main::c => ptd::int(), to can_delete(a) zwróci ptd::int(), i doda do stanu informację o typach, jakie po drodze musiały być zdekonstruowane (dekonstruowanie typu nazywa się tu delete i oznacza po prostu rozłożenie typu na typy składowe).