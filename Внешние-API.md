## Введение

Внешний API
| Поле    | Описание |
| -------- | ------- |
| name  |  Название   |
| description |  Описание   |
| parameters |  Обязательные параметры, необходимые для выполнения запросов к API   |
| response mapping |  Скрипт на JavaScript для маппинга данных пришедших с API в готовый к отображению формат, данные будут доступны по алиасу указанному в endpoint.responseAlias  |
| response schema |  Схема данных к которому приводится ответ от API с помощью mapping скрипта  |
| endpoints |  Ендпоинты, которые используются со внешнего API  |

Endpoint
| Поле    | Описание |
| -------- | ------- |
| url |  url до ендпоинта    |
| responseAlias |  Алиас ответа ендпоинта, по которому можно будет получать ответ в mapping скрипте  |
| method |  Метод запроса   |
| timeout |  Таймаут для выполнения запроса  |
| required |  Обязательность выполнения запроса при использовании данного ендпоинта  |

## Описание данных

<img alt="general info" src="https://github.com/user-attachments/assets/b115aae7-2c63-401e-b0c9-fd1ce4234ec3" />
<img alt="schema and mapping" src="https://github.com/user-attachments/assets/bcf516d9-77a5-4504-9e22-482657f35100" />

## Использования внешнего API в [команде](Команды)

<img width="3024" height="1964" alt="image" src="https://github.com/user-attachments/assets/06330810-8c72-434b-a19c-5e1d62ef7e68" />


##  Просмотр
На главной странице можно ознакомиться со списком внешних API.

<img src="https://github.com/user-attachments/assets/00aeb832-56b6-4637-a7e9-a69cbf78d28c" />