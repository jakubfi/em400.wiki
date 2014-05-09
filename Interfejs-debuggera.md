Debugger
======================================

Interfejs debuggera jest funkcjonalnym odpowiednikiem połączenia pulpitu technicznego z MERĄ-400. Do interfejsu debuggera emulatora mogą być podłączone:

* graficzna reprezentacja [pulpitu technicznego](http://mera400.pl/index.php/Pulpit_techniczny)
* inne interfejsy użytkownika
* debuggery:
    * ncurses
    * readline
    * QT
    * jakiś minimalny dostępny przy wywołaniu emulatora ? (zastąpienie i rozszerzenie -k):
        * _ustaw rejestr KB na 0xff3a_
        * _ustaw IC na 0xf000_
        * _uruchom emulację w stanie STOP_
* system testów automatycznych (zastąpi -b[?] -x -t -e -p)

Założenia ogólne
----------------------------------------

* debugger mówi prawdę, całą prawdę i tylko prawdę, w szczególności nie kłamie z powodu:
    * nieopróżnionych gdzieś po drodze buforów
    * niezsynchronizowanych wątków, braku barier
* debugger nie wpływa negatywnie na wydajność emulacji
* debugger nie wpływa na interakcje między elementami systemu (CPU, pamięć, I/O)
* debugger jest debuggerem CPU, nie urządzeń I/O

Założenia techniczne
------------------------------------

* TCP ([zeromq?](http://zeromq.org/) [protobuf?](https://code.google.com/p/protobuf/))
    * TCP ponieważ:
        * środowisko dewelopera może być oddzielne od uruchomieniowego (np. headlessowy emulator na RPi czy minimalnej platformie)
        * można
* pozwala na podłączenie więcej niż jednego klienta
    * >1 klient ponieważ:
        * chcę np. jednocześnie odpalać test i go debugować,
        * mieć pulpit techniczny i debugger
        * w szczególności osobnymi klientami być może powinny być poszczególne widoki w debuggerze (np. kilka widoków pamięci, widok rejestrów, widok deassemblera)
* odbiera polecenia w osobnym wątku (wątkach)...
* ...ale wykonuje pracę w wątku CPU (nie chcemy barier na rejestrach, to byłaby przesada)
* jest źródłem zdarzeń asynchronicznych, jak przerwania, więc...
* ...do stwierdzenia obecności przyjętych zdarzeń wymagających obsługi korzysta z istniejącego mechanizmu przerwań (wymaga roz-/przebudowy)

Operacje
------------------------------------------------

* czytaj/pisz pamięć (klucze KB, przełącznik pozycyjny)
* czytaj/pisz rejestr (klucze KB, przełącznik pozycyjny)
* czytaj wskaźniki (RUN, WAIT, Q, IRQ, MC, P, ...)
* zmień stan maszyny (START/STOP)
* krok (CYCLE)
* włącz/wyłącz timer (CLOCK)
* reset (CLEAR)
* ustaw breakpoint

Implementacja
-------------------------------------------

### Najprostsza wersja

* request/response
* dialog zawsze rozpoczynany przez klienta
* wymaga pollingu do wyświetlania rzeczy "na bieżąco"
* "na bieżąco" tzn. ~10-20Hz (czyli bardzo rzadko: ~100tys. razy rzadziej niż prawdziwy cykl CPU, 6mln. razy rzadziej niż emulowany cykl CPU, 10x rzadziej niż timer maszyny)

### Rozbudowana wersja (trzeba? jest sens?)

* request/response j.w., dodatkowo:
* klient subscriberem zdarzeń:
    * trafiłem na breakpoint (ale to może być: "czy trafiłeś na brk?" - "tak, trafiłem na brk")
    * HLT
    * ... ?

Logowanie
======================================

Logi to tak naprawdę dwie różne rzeczy:

* logi emulatora (zasadniczo obecne `eprint()`)
* logi emulacji (obecne `LOG()`)
    * logi CPU
    * logi urządzeń zewnętrznych

Obecnie w logach mamy domeny (obszary emulacji) i poziomy logowania. Poziomy logowania są złe, bo czasami chcę zobaczyć tylko i wyłącznie to, co na poziomie 50, bez tego, co na poziomie 30. Więc rozwiązaniem praktyczniejszym są domeny i subdomeny (bitmaska?). Dodatkowo potrzebne jest logowanie warunkowe (loguj, ale tylko jeśli NB=2). Nie wiem, czy warunki są globalne, czy dla domeny, czy dla subdomeny.

Czy logi emulacji można/powinno się rozwiązać w kliencie-subskrybencie zdarzeń?

Zalegle TODO odnośnie debuggera
======================================

* operator precedence!
* simplify logging (how?)
* more shortcuts (c-w, c-d, c-k, home, end, ...)
* use status bar for panel leds (?)
* inteligent memory view? (auto-scroll)
* get rid of memory view?
* scrollable memory views?
