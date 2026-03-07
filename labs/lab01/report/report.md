---
## Front matter
title: "Лабораторная работа №1"
subtitle: "Отчёт"
author: "Акиуганов Руслан Дмитриевич"

## Generic otions
lang: ru-RU
toc-title: "Содержание"

## Bibliography
bibliography: bib/cite.bib
csl: pandoc/csl/gost-r-7-0-5-2008-numeric.csl

## Pdf output format
toc: true # Table of contents
toc-depth: 2
lof: true # List of figures
lot: true # List of tables
fontsize: 12pt
linestretch: 1.5
papersize: a4
documentclass: scrreprt
## I18n polyglossia
polyglossia-lang:
  name: russian
  options:
	- spelling=modern
	- babelshorthands=true
polyglossia-otherlangs:
  name: english
## I18n babel
babel-lang: russian
babel-otherlangs: english
## Fonts
mainfont: PT Serif
romanfont: PT Serif
sansfont: PT Sans
monofont: PT Mono
mainfontoptions: Ligatures=TeX
romanfontoptions: Ligatures=TeX
sansfontoptions: Ligatures=TeX,Scale=MatchLowercase
monofontoptions: Scale=MatchLowercase,Scale=0.9
## Biblatex
biblatex: true
biblio-style: "gost-numeric"
biblatexoptions:
  - parentracker=true
  - backend=biber
  - hyperref=auto
  - language=auto
  - autolang=other*
  - citestyle=gost-numeric
## Pandoc-crossref LaTeX customization
figureTitle: "Рис."
tableTitle: "Таблица"
listingTitle: "Листинг"
lofTitle: "Список иллюстраций"
lotTitle: "Список таблиц"
lolTitle: "Листинги"
## Misc options
indent: true
header-includes:
  - \usepackage{indentfirst}
  - \usepackage{float} # keep figures where there are in the text
  - \floatplacement{figure}{H} # keep figures where there are in the text
---

# Цель работы

Целью данной работы является приобретение практических навыков установки операционной системы на виртуальную машину, настройки минимально необходимых для дальнейшей работы сервисов

# Задание

Установка операционной системы  
Установка драйверов для VirtualBox  
Настройка раскладки клавиатуры  
Установка имени пользователя и названия хоста  
Подключение общей папки  
Установка программного обеспечения для создания документации  
Домашнее задание

# Выполнение лабораторной работы

Для начала создадим виртуальную машину. Укажем имя ВМ и адрес к загрузочному носителю (рис. [-@fig:001])

![Указание имени ВМ и адреса к загрузочному носителю](image/1.png){#fig:001 height=66%}

Далее выделим память (рис. [-@fig:002])

![Выделение памяти](image/2.png){#fig:002 height=66%}

Запустим виртуальную машину и устанавливаем федору (рис. [-@fig:003])

![установка федоры](image/3.png){#fig:003 height=66%}

создаем акаунт (рис. [-@fig:004])

![создаем акаунт](image/4.png){#fig:004 height=66%}

и ставим пароль (рис. [-@fig:005])

![Вставим пароль](image/5.png){#fig:005 height=66%}

перезагружаем и проверяем пароль (рис. [-@fig:006])

![проверка пароля](image/6.png){#fig:006 height=66%}

выдаем себе права супер пользователя (рис. [-@fig:007])

![выдача рут прав](image/7.png){#fig:007 height=66%}

обнавляем днф (рис. [-@fig:008])

![обнавление днф](image/8.png){#fig:008 height=66%}

изменяем значения в конфигах (рис. [-@fig:009])

![измененеие селилинукс](image/9.png){#fig:009 height=66%}

создаем папку для клавиш и попытка exec_always(рис. [-@fig:010])

![создание папок и попытка exec_always](image/10.png){#fig:010 height=66%}

выдача прав и установка pandoc (рис. [-@fig:011])

![установка ппандок](image/11.png){#fig:011 height=66%}

анализируем системнные загрузки (рис. [-@fig:012])

![системнные загрузки](image/12.png){#fig:012 height=66%}

# Домашнее задание

теперь с помоштю консоли и настроек смотрим информацию о системе(рис. [-@fig:013])

![Домашнее задание (1)](image/13.png){#fig:013 height=80%}

используем консоль и смотрим даные о системе(рис. [-@fig:014])

![Домашнее задание (2)](image/14.png){#fig:014 height=66%}

# Выводы

Были получены навыки работы в системе Fedora, была проведена установка системы, установлены необходимые для последующей работы пакеты и произведена базовая настройка системы

# Ответы на контрольные вопросы

1. Какую информацию содержит учётная запись пользователя?
 -Логин пользователя, пароль пользователя, его ID, ID его группы, дополнительная информация (настоящее имя, почта), домашний каталог пользователя  
2. Укажите команды терминала и приведите примеры:  
для получения справки по команде  
 -Используется команда man. Например: man cd – узнать, что делает команда cd  
для перемещения по файловой системе  
 -Используется команда cd. Например: cd ~ - переместиться в домашний каталог  
для просмотра содержимого каталога  
 -Используется команда ls. Например: ls / - посмотреть содержимое корневого каталога  
для определения объёма каталога   
3. Что такое файловая система? Приведите примеры с краткой характеристикой.  
 -Файловая система – это система организации файлов в операционной системе. Например:   
FAT – одна из старых файловых систем, представленных Microsoft, не поддерживала шифрование, права пользователей к файлам и не имела возможности журналирования  
EXT4 – Более современная файловая система, которая активно используется в linux, поддерживает журналирование, шифрование и права пользователей к файлам  
4. Как посмотреть, какие файловые системы подмонтированы в ОС?  
Можно посмотреть с помощью утилиты df  
5. Как удалить зависший процесс?  
с помощью команды kill, либо по имени с помощью команды killall


# Список литературы{.unnumbered}

::: {#refs}
:::
