meta source="table" name="&lt;имя раздела для обращения из программы&gt;"  

...

/meta

Таблица содержит данные для инициализации объектов указанной структуры в форме с указанием имени или в порядке указанных столбцов.

Раздел содержится в [[файле исходного текста|структура файла исходного текста]] и выделяется ключевым словом [[meta|file meta]]

примеры таблиц:

    meta source="table" name="example1"
        &lt;class&gt; columns(column_1, column_2, column_3){ 
            {value_11, value_12, value_13},
            {value_21, value_22, value_23} 
        }
    /meta

или

    meta source="table" name="example2"
        &lt;class&gt; { 
            {column_1 = value_11, column_2 = value_12, column_3 = value_13},
            {column_1 = value_21, column_2 = value_22, column_3 = value_23} 
        }
    /meta
