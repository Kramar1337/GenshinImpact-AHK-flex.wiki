# Genshi AHK Flex v4.4

AHK script for Genshin Impact

![hippo](https://media.giphy.com/media/xArjRR54nHdxJn8EG8/giphy.gif)

__What is functional: __

- Fishing
- Bind to an interactive map
- Overlay with different info
- Auto walking
- Fastloot
- Dialogue skip
- Swimming
- Bunnyhop
- CGI castscene switch
- Macros for archers + dragon strikes

__Possibilities:__

- GUI with settings
- ReShade
- Working with the registry
- Automatic play on the "Lear of the Winds" (everything is difficult ... but easier than others)
- Selecting the input simulation mode SendInput, SendPlay, WinApi (the standard is SendInput)
- Manual reset if the script does not run "data \ default.ahk"
- Security tab: Name changer, Hash changer, WindowNameChanger, Random 15-40ms (NoMacro)

__Requirements for the correct operation of the script: __

- 60 FPS in the game
- Correct installation of Autohotkey
- Run as Administrator

:memo:__Indications for use:__:memo:

1. Download and install [Autohotkey.com](https://www.autohotkey.com/download/ahk-install.exe)

  "Custom installation" => "Unicode 64" => All checkboxes => "Install"
![hippo](https://media.giphy.com/media/LerrohpjasApOHH9G1/giphy.gif)

2. Download repository (Code > [Download Zip👌](https://github.com/Kramar1337/GenshinImpact-AHK-flex/archive/main.zip))

3. Run "Genshi AHK Flex.ahk"

🎵 __How to cut the lyre of the winds:__ 🎵

1. Download and install [Python](https://www.python.org/downloads/) 🐍

2. Run the batch file in the folder with the script "data \ pip instal.bat", the batch file will install the missing Python libraries

3. We are vacuuming the pub in search of interesting melodies in the .mid format using the following links 
- [Midistock](https://midistock.ru/) (топчик но не работает поиск по сайту)
- [Onlinesequencer](https://onlinesequencer.net/sequences) (норм поиск, но плохое качество)
- [Bitmidi](https://bitmidi.com/) (не пользовался, хз)

4. We drop the tunes we like into the folder with the script where the file "Genshi AHK Flex.ahk" is located, later the files will be distributed by themselves

5. Launch "Genshi AHK Flex.ahk", open the GUI settings tab

6. Delete the previous melodies, the "Clear" button, Load new melodies, the "Parse" button, Run the Python script, the "Run" button

7. Hotkeys of the Python script:

- Tab + ~ (tilt or Ё) - Update the list of melodies

- Tab + 1 2 3 4 5 6 7 8 9 0 - Play a melody on the lyre of the winds

- Tab + Space - Stop playback

🌈 __ReShade:__ 🌈

The reshade uses the file substitution method, the script rewrites the reshade every 0.5 seconds and renames it after 15 seconds, a 4-line bypass is stupid and no injectors are needed.

Obviously, these manipulations are not safe and can lead to blocking.
1. Open the GUI and select the ReShade tab
2. Press the "Instal" button and the files from the script folder will be copied to the game folder, the path to the game folder is specified in the "Settings"
3. Press the "Run" button and within 15 seconds you need to start the game
- Home - Open ReShade menu
- Insert - Enable / Disable ReShade

🐠 __Fishing:__ 🎯

How to use:

Press "X" 2 times, throw the fishing rod, get the fish and the script itself plays this brown mini-game with stripes. Once we have fished, we press "X" 1 time and the car fishing will stop.

P.S. Tested on 1080p and 1440p monitors at ultras and minimums, + - robs norms ... Currently calibrated for weak - medium fish, in "genConfig.ini" there is a delay "OptimizationFis = 1" for maximum speed you can set "0" but strongly strangles percent (3%) or put "50" but will work slower.

:musical_keyboard:__Hotkeys:__:musical_keyboard:
```
AHK
F1 - Map
F2 - Overlay
F3 - Auto Walk
F - Fastloot
Z - Dialogue skip
X - Auto fishing (double click on, single click off)
N - Swimming
Space - Banihop
Left - Scroll overlay
Right - Scroll overlay
End - End the script
Page Up - * Suspend-Resume the script
V - Macro Key
Numpad 0 - Enable / Disable Banihop
Numpad 1 - Shoot Amber on Legit but need to be in motion + W
Numpad 2 - Shooting Fischl on Legit but you need to be in motion + W
Numpad 3 - Xiangling DragonStrike?
Numpad 4 - Fischl and Amber Rage + W
Numpad 5 - Venti Ganyu Yoimiya MachineGun
Numpad 6 - Klee Сombo
Numpad 7 - Diluc + Beidou DragonStrike
Numpad 8 - Noelle DragonStrike
Numpad 9 - Eula DragonStrike
Numpad + - Klee

Python
Tab + ~ (tilt or Ё) - Refresh the list of melodies
Tab + 1 2 3 4 5 6 7 8 9 0 - Play a melody on the lyre of the winds
Tab + Space - Stop playback

ReShade
Home - Open ReShade menu
Insert - Enable / Disable ReShade

Windows Shortcut
CTRL-ALT-Numpad0 - Launch GenshAHK.lnk shortcut
```


<details>
<summary>==Список изменений==</summary>

Изменения: 09.09.2021
 - Скрыть надпись в тултипе рыбалочки

Изменения: 08.09.2021
 - Оверлей 4 стр, добавлен Тома
 - Оверлей 5 стр
 - Фикс скипа диалогов(они там что за моими скриптами следят? год все работало и вдруг отвал)
 - Еще 1 фикс рыбалки(3й по счету)
  
Изменения: 03.09.2021
 
 - Челы полоску с рыбалкой передвинули чи шо
 - Оверлей с рыбой-наживкой-спотами 8стр

Изменения: 01.09.2021

 - Уид хайдер не работал
 - Удалено ведьмачье чутье
 - Вместо него теперь рыбал'очка
 - Оверлей 5стр

Изменения: 30.08.2021
 - В фикс чат добавлен фастлут(фастлут не будет работать когда открыт игровой чат)
 - Подправил "Info" в трей меню
 - Рандомизатор рандомит 15-40мс(фастлут, бхоп, )
 - Другая иконка

Изменения: 29.08.2021
 - В трей добавлена кнопка создать ярлык игры с параметром запуска (-popupwindow) для игры в оконном без рамки(если не работает нужно Alt+Enter и перезайти)
 - Исправлены некоторые проблемы с интерактивной картой(и добавлены новые... проблемы)

Изменения: 28.08.2021
 - Возможность выставить в genConfig.ini дефолтный макрос DefaultJopaTrue=0
 - Добавлен Импорт настроек, старый genConfig.ini кидаем прям в окно скрипта и тот считает все настройки и перезапишет новый файл
 - Переделать оверлей 6стр(деревья)
 - На все хоткеи повесил "*" чтобы потоки не залипали(не забыть снять если чтото пойдет не так)
 - Подготовиться к рыбалке (скачать Рататуй?(механика рыбаловства 2004 года))

Изменения: 27.08.2021
 - Поправить оверлей 4стр(герои)

Изменения: 17.08.2021
 - Скип диалогов задержка срабатывания +70мс, сумарно 270мс

Изменения: 17.08.2021
 - Бинд на карту поддерживает многомониторную конфигурацию ПК, тестить некому так что хз как оно работает, в оконный без рамок идеально работает с ярлыком (-popupwindow) и реестр "Screenmanager Is Fullscreen mode = 0"

 - На SendInput режиме не работал макрос на стрельбу из лука на эмбер

 - Скрипт запускает сам себя от имени администратора если режим SendInput или WinApi

Изменения: 16.08.2021
 - Задержка срабатывания бхопа +15мс по дефолту
 - Добавлена возможность настроить задержку срабатывания "Бхопа"
 - Вернул старый оверлей стр 7

Изменения: 15.08.2021
 - Макросы мешают писать в чат, GUI"FIX Macro + chat" исправлено для "Плавание" и "Macro Key" DllCall"GetCursorInfo" Result1337 <> 0
 - Вернул джамп кансел на Klee "Numpad +"

Изменения: 14.08.2021
 - Кнопка приостанавливающая работу скрипта KEY"Page Up" шо это за кнопка? расположена рядом с кнопкой "Home"
 - Чекбокс "Максимальная скорость", если при работе скрипта игра лагает то снять галку и скрипт перейдет в медленный режим

Изменения: 12.08.2021
 - Изменено содержимое оверлея, стр 4 оружие и герои

Изменения: 10.08.2021
 
- Не работает автопуть с реестра, на релизе путь в одном месте в реестре, через год в другом, автопуть взял тут "UninstallString"
 
- Оверлей на ноутах с задушеным масштабированием? разрешением? плотностью пикселей? работает правильно, FIX Overlay Scale

Изменения: 04.08.2021
- Изменил темп сао опенинга в .mid(главное изменение этого патча) в FL Studio 20

Изменения: 02.08.2021
- RCS WinApi Bow, Двигать камеру вместе с макросом на нампад 4 и 5
- Переключение бхопа, бхоп мешает плавать на лодочке и кнопка "нампад 0" переключает бхоп вкл-выкл
- Исправил переключатель на карте, F1 стал умнее
- В трее добавил кнопку "Создать ярлык" которая биндит CTRL-ALT-Numpad0 для запуска ярлыка, хз почему но ярлык работает даже с неймченжером
- Мелкие исправления, шифт блочил работу кнопок, исправлено 2 кнопки

Изменения: 31.07.2021
- Добавлен драг анд дропс(перетаскивание) в GUI для песен лиры ветров

Изменения: 29.07.2021
- Фикс автоходьбы
- Изменил логику оверлея, кликабельные кнопки "листать оверлей" в гуи
- Почистил решейд
- Сделал дефолт ВинАпи режим ввода
- Переделал Гуи
- Не скрывать меню Гуи

Изменения: 05.2021
- Большая обнова изменено все
- Решейд
 
Изменения: 11.2020
- Фастлут
- Скип диалогов

==Конец списка==

</details>
🙏 The use of scripts may lead to account blocking, use at your own peril and risk.

🙈 Завтра VAC 🙉


Ps. Когда нибуть я научусь работать с [патернами](https://www.unknowncheats.me/forum/programming-for-beginners/171994-understanding-pattern-scanning-concept.html) и сделаю FPS Unlocker... когда это будет...
