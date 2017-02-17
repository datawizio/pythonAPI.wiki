## Завантаження даних на сервіс
Завантаження даних на сервіс включає три опції:

1. `Upload_to_service` - завантажує дані користувача на сервіс і запускає процес кешування.
1. `Cache_data` - запускає процес кешування.
1. `Clear_client` - очищує дані клієнта.

## POST /function/

### Upload to service

`"function":"upload_to_service"`

`"email":"<email>"`

Повертає відповідь `task_started` на вказаний e-mail.

### Cache data


`"function":"cache_data"`

`"email":"<email>"`

Повертає відповідь `task_started` на вказаний e-mail.

### Clear client


`"function":"clear_client"`

`"email":"<email>"`

Повертає відповідь `task_started` на вказаний e-mail.

