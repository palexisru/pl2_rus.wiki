Оператор начала блока исходного файла.

Программа вставляется в текст [[исходного файла|структура файла исходного текста]] с помощью оператора **meta**, имеющего параметры

* [[source|meta option source]]="<название вида кода>" 
* [[name|meta option name]]="<уникальное имя в файле>"
* [[version|meta option version]]="<версия[.подверсия[.реализация[.сборка] ] ]>"
* [[enabled|meta option enabled]]="true|false"

Виды кода:

* [[pl2 - код PL/2|file meta pl2]], 
* [[ text - многострочный текст |file meta text]], 
* [[form - описание формы|file meta form]], 
* [[menu - описание меню|file meta menu]], 
* [[game|file meta game]] - [алгоритмы игр](https://github.com/palexisru/xna_noosphere_rus/wiki/pl2-script) - * [[pl2 script]], 
* [[table|file meta table]] - таблицы - перечисление однообразных данных, 
* [[tree|file meta tree]] - иерархические деревья - иерархические данные однородной структуры, 
* [[sql|file meta sql]], 
* [[html|file meta html]].

Пример:

    Данный пример демонстрирует использование текста из нескольких строк
    в качестве неизменного содержимого, заносимого в строку.
    Текст доступен только в рамках данного модуля по имени, включенному как атрибут **name**.

    При необходимости использования текста за пределами исходного файла необходимо занесение в свойство класса.
    При необходимости использования цепочки символов /meta ее необходимо включать в виде строчной переменной в файле исходного кода.

    пример занесения текста в переменную класса source

    meta source="text" name="example_3_text"
    Здравствуй, мир!
    /meta
 
    meta source="pl2" name="example3"
        using user.OS.IO;
        namespace start
        {
            class Example3 \ пример Hallo, world \
            {
                String example_text := source["example_3_text"].text; // получаем строку исходников в переменную

                static void main \ основная функция исполнения \
                   ( string aruments \ одномерный массив строк после имени исполняемого файла при запуске программы \
                               []
                   )
                {
                    Console.write_line(example_text);
                }
            }
        }

    /meta
