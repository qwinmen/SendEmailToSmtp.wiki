Welcome to the SendEmailToSmtp wiki!<br>
Как работает система уведомлений (DSN).
![DsnIllustration](https://github.com/qwinmen/SendEmailToSmtp/blob/develop/WikiDocuments/mail1.PNG)
Веб приложение формирует сообщение, связывается с сервером отправки сообщений. Задача сервера принять что дали, отправить в сторону получателя. Сервер получателя проверит наличие указанного адреса и либо доставит сообщение адресату, либо сформирует 
 отчет с ошибкой, вложит письмо, отправит обратно на стартовый МТА ящик. Задача стартового сервера - принять отчет.
<br>
![mtaIllustration](https://github.com/qwinmen/SendEmailToSmtp/blob/develop/WikiDocuments/mail2.PNG)
<br>
Следующим этапом формируется задача веб приложения. Необходимо подключиться к МТА, забрать отчеты с Dsn ошибками отправки. 
Забрав единажды, переместить отчеты из входящих в удаленные.
<br>
![dataIllustration](https://github.com/qwinmen/SendEmailToSmtp/blob/develop/WikiDocuments/mail3.PNG)
<br>
Обработать отчет, сохранив данные в таблицу и/или обновив данные записей.