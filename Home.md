Welcome to the PR2 wiki!
# База данных велоклуба
## Состоит из исполняемых файлов:
* Main.cpp - содержит основное меню, и через него происходит обращение к процедурам/функциям других модулей
* Members.cpp - содержит функции для работы с данными. (Записями)
* io.cpp - производит проверку ввода и обеспечивает ввод
## Заголовочные файлы:
* members.h - описание процедур из исполнительного файла members.cpp
* io.h - описание процедур из файла io.cpp
* structs.h - описание структур для базы данных. (Структура записи)
# Результаты тестирования
## Cppcheck
![Результаты cppcheck](https://github.com/CatLearned/PractII/blob/24c0341302811e0433198584327bc563b478d7f9/Pract2-cppcheck.PNG)
## Valgrind
### Cachegrind
![Cahcegrind](https://github.com/CatLearned/PractII/blob/master/Pract2-Valgrind.PNG)
### Callgrind
> ==2809==
> ==2809== Events    : Ir
> ==2809== Collected : 1796795
> ==2809==
> ==2809== I   refs:      1,796,795
> --------------------------------------------------------------------------------
> Profile data file './callgrind.out.2809' (creator: callgrind-3.10.1)
> --------------------------------------------------------------------------------
> I1 cache:
> D1 cache:
> LL cache:
> Timerange: Basic block 0 - 334612
> Trigger: Program termination
> Profiled target:  ./a.out (PID 2809, part 1)
> Events recorded:  Ir
> Events shown:     Ir
> Event sort order: Ir
> Thresholds:       99
> Include dirs:
> User annotated:
> Auto-annotation:  off
> --------------------------------------------------------------------------------
>        Ir 
> --------------------------------------------------------------------------------
> 1,796,795  PROGRAM TOTALS