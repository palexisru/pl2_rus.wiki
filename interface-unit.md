### Секция интерфейса 

Секция [[интерфейса|pl2 interface]] **unit** описывает взаимосвязи между элементами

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

параметры секции могут иметь спецификаторы [[in|unit in]] и [[out|unit out]]

решение о дальнейшем использовании параметров принимают использующие компоненты
