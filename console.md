## Cursor movement  
C-l очистка экрана  
M-b one word left, back  
M-f one word rigth, forward  
C-b one char left, back  
C-f one char rigth, forward  
C-a start of the line  
C-e end of the line  

## Delete  
C-h delete one char before  
C-d delete one char after  
C-u cut from the line start  
C-k cut to the line end  
M-d cut word after, forward  
C-w cut word before, back  

## Edit  
C-y past  
M-y past the second  
C-M-y   past first arg prev cmd  
M-./_   past last arg prev cmd  
C-v вставить в командную строку следующий за ней символ, не воспринимая его как специальный  
C-x C-e – редактировать в $EDITOR

## History  
C-p prev cmd  
C-n next line  
C-s поиск  
C-r обратный поиск  
C-j закончить поиск  
C-g abort search  
M-r restore all changes made to line  


Tab auto-complete  
M-? list all possible completions  
M-* insert all possible completions  

C-m Enter (C-j)  
C-_ Откатить изменения M-r C-S-_  или Ctrl-x Ctrl-u  

Ctrl-x ~ – покажет список имен пользователей, начинающихся с набранных символов, а дополнить комбинацией Esc-~  
Ctrl-x @ – список имен машин (согласно /etc/hosts), начинающихся с набранных символов, а дополнить – Esc-@  
Ctrl-x $ – список имен переменных, заданных в этой сессии (можно их также посмотреть командой set), а дополнить – Esc-$  
Ctrl-x ! – список команд (согласно доступных: $PATH, alias, функций, встроенных команд), а дополнить – Esc-!  
Ctrl-x / – список имен файлов, а дополнить – Esc-/  