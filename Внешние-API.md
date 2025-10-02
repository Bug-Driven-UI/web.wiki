## Введение

Внешний API
| Поле    | Описание |
| -------- | ------- |
| name  |  Название   |
| description |  Описание   |
| parameters |  Обязательные параметры, необходимые для выполнения запросов к API   |
| response mapping |  Скрипт на JavaScript для маппинга данных пришедших с API в готовый к отображению формат  |
| response schema |  Схема данных к которому приводится ответ от API с помощью mapping скрипта  |
| endpoints |  Ендпоинты, которые используются со внешнего API  |

Endpoint
| Поле    | Описание |
| -------- | ------- |
| url |  url до ендпоинта    |
| response-alias |  Алиас ответа ендпоинта, по которому можно будет получать ответ в mapping скрипте  |
| method |  Метод запроса   |
| timeout |  Таймаут для выполнения запроса  |
| required |  Обязательность выполнения запроса при использовании данного ендпоинта  |

## Описание данных

<img alt="general info" src="https://github.com/user-attachments/assets/b115aae7-2c63-401e-b0c9-fd1ce4234ec3" />
<img alt="schema and mapping" src="https://github.com/user-attachments/assets/bcf516d9-77a5-4504-9e22-482657f35100" />

## Использования внешнего API в [команде](Команды)

<img alt="api in command usage" src="https://github.com/user-attachments/assets/a7820bb1-62ab-4e59-9e49-bee6735c8549" />

##  Просмотр
На главной странице можно ознакомиться со списком внешних API.

<img src="https://github.com/user-attachments/assets/00aeb832-56b6-4637-a7e9-a69cbf78d28c" />