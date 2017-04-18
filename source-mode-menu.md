source mode="menu" name="&lt;имя раздела для обращения из программы&gt;"  

...

/source

Меню содержит [[описания меню|pl2 menu]],[[пункты меню|pl2 menu item]].

Раздел содержится в [[файле исходного текста|file source]] и выделяется ключевым словом [[source]]

пример меню:

    source mode="menu" name="example"
        menu actions{ 
            name "actions"; text "Действия"; tag "menu.actions";
            items{
               item execute{ name="execute"; text="Выполнить"; tag="menu.actions.execute";}
               item exit {name="exit"; text="Выйти"; tag="menu.actions.exit";}
            }
        }


    /source
