source mode="table" name="&lt;имя раздела для обращения из программы&gt;"  

...

/source

Таблица содержит данные для инициализации объектов указанной структуры в форме с указанием имени или в порядке указанных столбцов.

Раздел содержится в [[файле исходного текста|file source]] и выделяется ключевым словом [[source]]

примеры таблиц:

    source mode="table" name="example1"
        <class> columns(column_1, column_2, column_3){ 
            {value_11, value_12, value_13},
            {value_21, value_22, value_23} 
        }
    /source

или

    source mode="table" name="example2"
        <class> { 
            {column_1 = value_11, column_2 = value_12, column_3 = value_13},
            {column_1 = value_21, column_2 = value_22, column_3 = value_23} 
        }
    /source
