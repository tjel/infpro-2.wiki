# Scade

## Działanie
Program Scade pozwala na wyznaczanie wszystkich możliwych kaskadowych rozpadów cząstek elementarnych na podstawie danych zawartych w pliku _snowmass2.spc_ (plik ten znajduje się w repozytorium). Plik ten zawiera informację o masach cząstek i ich rozpadach w jednym z możliwych scenariuszy rozszerzenia Modelu Standardowego.

## Obsługa programu
Program pobiera dane wejściowe bezpośrednio podczas wywołania poprzez parametry:
./scade --PDG=_pdg_cząstki_ --BR=_prawdopodob_rozpadu_ --input=snowmass2.txt --output=_nazwa_pliku_z_wynikami_

## Uwagi
* Program korzysta z biblioteki graficznej cairo
* Bibliotekę można pobrać pod tym linkiem http://cairographics.org/download/
* Program należy kompilować z następującymi parametrami dodatkowymi
` -I /usr/include/cairo -L /usr/lib -lcairo`
* Moduł tworzący reprezentację graficzną na chwilę obecną nie działa

## Przykadowa reprezentacja graficzna
![](http://pokazywarka.pl/brr5ur/)

## Autorzy
* Mateusz Mazur
* Konrad Kapczuk

