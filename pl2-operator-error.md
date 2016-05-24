## Операторы обработки ошибок

Последовательность [[операторов|pl2 operator]], содержащих обработку ошибок, заключается в единую транзакцию

transaction{    
&nbsp;&nbsp;finalize  
&nbsp;&nbsp;{  
&nbsp;&nbsp;}  
проверка на ошибку конкретного пользовательского класса  
&nbsp;&nbsp;catch (System.Error [[error_object|class mode structure]])  
&nbsp;&nbsp;{  
&nbsp;&nbsp;}  
получение системной ошибки  
&nbsp;&nbsp;catch (int32 [[error_value|class mode domain error]])  
&nbsp;&nbsp;{  
&nbsp;&nbsp;}  
&nbsp;&nbsp;{  
&nbsp;&nbsp;&nbsp;&nbsp;throw new error_object(); //  выполнить catch указанного класса и finalize  
&nbsp;&nbsp;&nbsp;&nbsp;revoke // отменить все изменения состояния программы, очистить очередь исходящих сигналов и выполнить код finalize  
&nbsp;&nbsp;}  
}  

Объект ошибки является наследником системного класс ошибки

в переменную error_value типа int32 помещается код ошибки  
коды 0-32767 содержат информацию о системной ошибке  
коды более 65536 позволяют извлечь или сбросить объект ошибки в системном буфере ошибок задачи  