# Информация о проекте

# О проекте
## Работа приложения

* после выбора города происходит разделение магазинов на "находятся в вашем городе" и " находятся за пределами города";
* после авторизации приложение запрашивает название товара/категории товара/название марки товара для поиска;
* далее происходит выгрузка информации о товаре из бд разных магазинов в городе;
* товары сравниваются по цене (сортировка выбирается пользователем "по возрастанию" и "по убыванию") и выводятся на экран (сначала из магазинов "находятся в вашем городе").

## Авторизация

При запуске приложения "BestPrice" пользователю будет предложено авторизоваться(или зарегистрироваться) и выбрать из списка город проживания. Авторизация пользователя происходит с помощью введения логина и пароля, удовлетворяющим требованиям безопасности надежного пароля.

## Регистрация

Пользователь должен придумать себе "Логин" и "Пароль" для входа под свой будущий аккаунт. "Ник" - это своеобразная самопрезентация себя интернет-сообществу с целью правильной идентификации в сети. Так же указывается номер телефона/эл.почта (что-то одно обязательно)на который придет код подтверждения, и статус пользователя (индивидуальный предприниматель(ИП)/  представитель сетевого магазина/покупатель) (в дальнейшем статус можно будет изменить).

## Интерфейс

![](https://sun9-4.userapi.com/impg/N1lUJSzenGrBODFnO3aoplfAD9jYVN17di5wtg/dojACVorQkw.jpg?size=417x656&quality=96&sign=3d8056dac2e8d2f91a51424eddf5a5cc&type=album)
![](https://sun9-32.userapi.com/impg/lZakJEnUzeeBhsuhRPVrRiUm3RTenk7pH5a7WA/d6o8X_ztX3o.jpg?size=417x656&quality=96&sign=e45948115b30ff87c818df6a18f374b9&type=album)
![](https://sun9-30.userapi.com/impg/sTw0cUt5MLKxh9NQYIDtR-Xq0hmZa9ifvBySYg/V3PmeOlhXPM.jpg?size=724x461&quality=96&sign=36d9b5d004b42299394b194239762940&type=album)


## Команда проекта:

1. [Логачева Анна](https://github.com/NataliaDemyanova/Best-prices/wiki/Логачева-Анна)

2. [Санников Владислав](https://github.com/NataliaDemyanova/Best-prices/wiki/Санников-Владислав)

3. [Демьянова Наталья](https://github.com/NataliaDemyanova/Best-prices/wiki/Демьянова-Наталья)

## Разграничение прав 

### Руководитель проекта

* разработка плана работ;
* осуществление руководства при работе над проектом;
* контроль выполнения работ участниками проекта;
* работа с корпоративным стандартом по управлению проектами (сбор замечаний и предложений по внесению изменений).

### Тестировщик

* тестировщику не рекомендуется вносить изменения в код разработчиков;
* занимается тестированием программы;
* моделирует различные ситуации, которые могут возникнуть в процессе использования предмета тестирования, чтобы разработчики смогли исправить обнаруженные ошибки.

### Документовед

* занимается ведением базы данных документов;
* контролирует ведение документации на соответствие стандартам;
* отвечает за поддержание в актуальном состоянии Wiki проекта.


# Задачи

1. Сформировать команду.
2. Выбрать тему проекта.
3. Поставить цели и задачи.
4. Разработать репозиторий проекта, сайт о проекте и техническую документацию проекта.

Задачи будут дополняться и изменяться по ходу выполнения действий с проектом.

# Документация
## Правила работы с репозиторием

Разработчик приложения имеет отдельную ветку в репозитории. Он разрабатывает код приложения в отдельном файле. После обработки файлов главный разработчик отправляет их тестировщику в его ветку в репозитории. Тестировщик занимается проверкой кода на наличие ошибок. После этой проверки он переотправляет файлы обратно разработчикам, указывая на ошибки в коде и предложения по улучшению. Разработчики, в свою очередь, исправляют ошибки и цикл снова повторяется, пока проект не будет готов полностью.

[Документация](https://vk.com/doc346196251_599423273?hash=f1ed9474e9703ff7b8&dl=8d7519217f456ee6b9)

## Структура репозитория
[Диаграмма структуры репозитория](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1&title=132.png#R5VhNc9owEP01HMnYMgZzxAaSzjRtp2SmSW8KVmy3tkWFANNfX1la2TJfJYGGZHoR0pN2tVqt39PQcoKsuGZ4Ft%2FSkKQtZIVFyxm2ELItxxM%2FJbJWiNsBIGJJCItqYJL8JtoS0EUSknljIac05cmsCU5pnpMpb2CYMbpqLnuiaXPXGY7IFjCZ4nQb%2FZaEPFaoh3o1fkOSKNY7292%2BmsmwXgwnmcc4pCsDckYtJ2CUctXLioCkZfJ0XpTdeM9sFRgjOT%2FG4EMv%2Fhx8v2vPi8fr5e3PuxsL2W1HeVnidAEHhmD5WmeAhCIhMKSMxzSiOU5HNeozushDUm5jiVG95iOlMwHaAvxBOF%2FD7eIFpwKKeZbCrNqz3Gjv2QCa0wWbkgMH0jWCWUT4gXWougFRuoRmhLO1sGMkxTxZNuPAUENRta5Os%2BhApp%2BRdfd%2FzXrnklm3d2S9m4pw%2FScqDizIAcMhu78W5Vfp3yWZ4B5kfSIr0X6lGc7rycZ9abD01J7LjA%2FEArs7K0yLbiR%2FxY31ZeuPZOvI1mqJa%2FF6su%2FKFgEuvuzSRLb%2B0GgtfYJHZjofKFfK7cDYCBn9jmw9uRIZm%2FoSCWBTfyyHlmHoareVYRWGuBeVS4hls6rrmi0LcBUnnExmKusroR%2B76nNJGCfF4QrdrigwcDT5rmrutruAxQZve9Y%2FKrreJb5sUiT8HszL%2FkPZv3JhNCyMqeFaD3JxXGl01XP1%2BEE7LAe1nRxpwzPSCDqSRvZc%2BtE0AqZfaCK%2FeygWVxcGPFV6GzWhwgKjjbKoonh5pfTfXaXYZpmA1dsqlIvqDfqb3rxUPk708mydM4TF1kq1IUTeDqkB1UJaVSpDU3nsrVm0R9MqjVJWlfh4WwKFJNJvBHakmu3RsTctci5q8hayLi163iWpzG5QGTpa9dClVK%2FzSqp30pV2zk5mJ9BQv2N8ugG8V8t2bFCS%2BeKtntD62Wy%2BXc1Hr3Kyk4Bg05HBF44OoApmaHg2A3CB%2BM4kAHu56N2%2F2O1XJDMxrP9%2BUc%2B4%2Bk8sZ%2FQH)

[UseCase диаграмма](https://github.com/NataliaDemyanova/Best-prices/blob/main/Untitled%20Diagram.png)

