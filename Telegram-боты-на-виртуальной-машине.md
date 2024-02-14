16 января 2024 рассказывал про телеграм-ботов. Договорились - сделать по простому телеграм-боту.

# Wiki
Заполняем информацию о своих телеграм ботах здесь: https://github.com/prog-239/pixel-battle/wiki/Students'-TGBots

Для того, чтобы страница Вики, которая по ссылке выше, стала редактируемой, вам нужно попасть в состав организации https://github.com/prog-239

Для этого посмотрите на вот этот репозиторий:
https://github.com/prog-239/team.github.io .
В его README указано, что для нужно создать пул реквест, чтобы ваш профиль оказался на странице команды.
Когда создадите такой пул реквест, можно маякнуть мне в ТГ, чтобы я его посмотрел и принял.

И вот тогда ваш профиль окажется вот тут - https://prog-239.github.io/team.github.io/
А я создам для вас приглашение в https://github.com/prog-239
Его можно будет увидеть, перейдя на страницу организации.
Да и на почту должно прийти оповещение.

Приняв инвайт, вы получите доступ к редактированию Вики.

# Упаковка ботов
Чтобы развернуть бота где бы то ни было помимо собственного IDE, вам нужно научиться упаковывать его в jar.
Я вам показывал, как это делать с помощью Maven, но можно посмотреть и по ссылкам внизу.
А еще посмотреть, как это устроено в моем боте - https://github.com/thejerome/tgbot-tictactoe/blob/master/pom.xml

Когда вы научитесь собирать единый джарник со всеми зависимостями и указанным Main-Class в манифесте, убедитесь, что он успешно запускается локально командой вида

`java -jar <your-jar-name-with-dependencies>.jar`

У вас могут возникнуть проблемы с разницей версий Java в консоли и в IDE. Порешайте их, подредактировав системную переменную Path. Если про это погуглить, можно найти что-то такое: https://ru.hexlet.io/qna/java/questions/kak-dobavit-java-v-path

# Виртуальная машина на Yandex Cloud

В Yandex Cloud для вас сделал организацию, облако и в нем - виртуальную машину: https://console.cloud.yandex.ru/folders/b1gikirjh8mf07r1rhf9/compute/instance/fv4s2fcng1150bb8c7a2/overview

Чтобы получить доступ к консоли и посмотреть на нее, нужно написать мне в личку телеграма свои ФИО и адрес почты, на которую вы зарегистрировались в Yandex Cloud.
Тогда я смогу прислать вам приглашение. Убедитесь перед этим, что вы заполнили информацию про своего бота в Вики.

На занятии я показывал, как через ssh и sftp перенести jar-файл бота в виртуальную машину и запустить.
Документация YC, где можно это еще раз посмотреть, в материалах ниже.

Для подключения вам понадобится приватная часть SSH ключа для пользователя students:
- название ключа: prog-239-ssh-students
- Содержание ключа можно найти в секретах: https://github.com/organizations/prog-239/settings/secrets/codespaces Имя:PROG_239_SSH_STUDENTS

Этот ключ нужно сохранить как файл без расширения и затем использовать для подключения по ssh и sftp:

`ssh -i <путь до ключа, например c:/users/me/.ssh/prog-239-ssh-students> students@158.160.143.181`

Внутри ВМ нужно создать свою папку в директории `/home/students/bots/`, например 

`mkdir /home/students/bots/efimchik-ttt-bot`

Внутрь этой папки нужно сложить свой джарник и его запустить в бэкграунде:

`nohup java -jar <путь до вашего jar>` или

`nohup java -jar <путь до вашего jar> & echo $! >/home/students/bots/<ваша директория>/pid`

После этого ваш telegram бот должен успешно работать, даже когда вы выйдете из SSH сессии.

# Материалы
## Боты
- Как создать своего бота в BotFather?: https://botcreators.ru/blog/kak-sozdat-svoego-bota-v-botfather/
- Telegram-бот на Java для самых маленьких: https://habr.com/ru/post/528694/
- Bots: Introduction for Developers: https://core.telegram.org/bots
Зачем нужны и что умеют боты.
- TG Bots API Java: https://core.telegram.org/bots/samples#java
- Пример бота с демо https://github.com/thejerome/tgbot-tictactoe
- Страница используемой библиотеки для ТГ-ботов https://github.com/rubenlagus/TelegramBots

## Maven
- Apache Maven Project. Maven in 5 minutes: https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html
Микрогайд от разработчиков
- Apache Maven Tutorial. Baeldung: https://www.baeldung.com/maven
Микрогайд от мастеров микрогайдов
- Maven Tutorial. Jenkov: http://tutorials.jenkov.com/maven/maven-tutorial.html
Гайд от серьезного человека, с подробностями
- Chad Darby, Maven tutorial Youtube Playlist: https://www.youtube.com/watch?v=Fe6lrsPmseo&list=PLEAQNNR8IlB7uvr8EJbCNJq2I82A8cqE7
Видеогайд от улыбчивого человека (подробностей поменьше)

## Yandex Cloud
- Подключиться к виртуальной машине Linux по SSH
https://cloud.yandex.ru/ru/docs/compute/operations/vm-connect/ssh?from=int-console-help-center-or-nav#vm-connect
- Обмен файлами с ВМ с помощью SFTP
https://cloud.yandex.ru/ru/docs/compute/operations/vm-connect/scp-sftp#sftp

