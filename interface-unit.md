### Секция интерфейса 

Секция интерфейса **unit** описывает взаимосвязи между элементами

Синтаксис:
 
    context context_name
    {@
        interface interface_name
        {*
            unit unit_name(parameter_list)
            parameter1_description - описание первого параметра
            parameter2_description - описание второго параметра
            parameter3_description - описание третьего параметра
            ...
            {&
                описание взаимосвязей между терминами
            &}
        *}
    @}
