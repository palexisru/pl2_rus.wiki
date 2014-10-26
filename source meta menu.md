meta source="menu" name="&lt;имя раздела для обращения из программы&gt;"  

...

/meta

Меню содержит [[описания меню|pl2 menu]],[[пункты меню|pl2 menu item]].

Раздел содержится в [[файле исходного текста|pl2 file source]] и выделяется ключевым словом [[meta|source meta]]

пример меню:

    meta source="menu" name="example"
        menu actions{ 
            name "actions"; text "Действия"; tag "menu.actions";
            items{
               item execute{ name="execute"; text="Выполнить"; tag="menu.actions.execute";}
               item exit {name="exit"; text="Выйти"; tag="menu.actions.exit";}
            }
        }


    /meta
