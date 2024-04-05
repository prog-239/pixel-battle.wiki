02 апреля 2024 разворачивали телеграм-ботов в Serverless Containers.

## Что делали и что надо сделать тем, кто еще не
В консоли Yandex Cloud есть Container Registry: https://console.yandex.cloud/folders/b1gikirjh8mf07r1rhf9/container-registry/registries/crpj474brk1fb602vqsb/overview

Для того, чтобы развернуть свой докеризованный телеграм бот в Serverless Containers, нужно в этот Container Registry пушнуть Docker-образ.

Для этого нужно 
* локально установить Yandex Cloud CLI - https://yandex.cloud/ru/docs/cli/quickstart#install
* залогиниться локально в Yandex Cloud - https://yandex.cloud/ru/docs/cli/operations/authentication/user
* настроить локально Docker для доступа в Container Registry - https://yandex.cloud/ru/docs/container-registry/operations/authentication?from=int-console-help-center-or-nav#cred-helper
* тагнуть Docker-образ, указав координаты в Container Registry и запушить его туда - https://yandex.cloud/ru/docs/container-registry/operations/docker-image/docker-image-push

После этого вы должны увидеть свой Docker образ в Container Registry.
Теперь можно развернуть его в Serverless Containers:
* концепция - https://yandex.cloud/ru/docs/serverless-containers/concepts/?from=int-console-help-center-or-nav
* создаем контейнер и ревизию - https://yandex.cloud/ru/docs/serverless-containers/quickstart/container#deploy
  * Имя и описание - опишите так, чтобы было понятно, что это именно ваш бот
  * vCPU - 1
  * доля vCPU - 50%
  * RAM - 1024
  * URL образа - выберите свой образ
  * Сервисный аккаунт - tg-bots-vm-sa
  * Количество одновременных вызовов экземпляра контейнера - 4
  * Количество подготовленных экземпляров - 1
  * Логирование - лог-группа, default

После того, как ревизия станет активной, ваш телеграм-бот должен заработать. Первый/первые запросы могут быть медленными.