# Модуль реализует worker pool для асинхронного оформления полисов РГС по схеме 
## Create → Accept → Send to Email. 

Очередь забирает заявки из БД, вызывает методы интеграции с Virtu, обновляет статусы и ретраит ошибки с лимитом попыток.

## Архитектура и роли компонентов

# WorkerPool:
- Каналы:
    `createChan` — задачи на создание полиса (CreatePolicy).
    `acceptChan` — задачи на акцепт полиса и отправку (AcceptPolicy → SendPolicyToEmail).
    `errChan` — накопитель ошибок для алертов.
- Пулы:
    `createWorker` — N воркеров.
    `acceptWorker` — N воркеров.
    `dispatcher` — бесконечный циклический диспетчер, вытаскивает задачи из БД пачками и раскладывает по каналам.


### Методы РГС: 
```text
    CreatePolicy, AcceptPolicy, SendPolicyToEmail.
```
### БД-операции: 
```text
    GetInsurancesByStatus, ChangePolicyStatus.
```
### Логирование и алерты:
```text
    Ошибки из воркеров отправляются в Telegram: telegram.SendErrorToTelegram(err) и пишутся в logger.
```

## Статусы:
    - NEW — заявка готова к созданию полиса.
    - CREATED — полис создан во Вирту, есть ExternalId.
    - ACCEPTED — полис акцептован во Вирту.
    - SENT — полис отправлен клиенту на email.

## Диспетчер-воркер использует константы с наборами статусов:
```text
    NewInsuranceStatuses — для выдачи в createChan.
    CreateAcceptInsuranceStatuses — для возобновления незавершённых задач сразу в acceptChan.
```
```text
При старте: подбирает все заявки в статусах CREATED/ACCEPTED и сразу кладёт их в acceptChan — это позволяет возобновить незавершённые цепочки.
```

## Последовательность:
```text
0) Приходит вебхук на php об успешной оплаты, php передает данные в го(вебхуком)
1) Заявка создается в БД  ──>  статус NEW  (Attempts=0)
2) dispatcher(раз в 20 секунд) → createChan:
    CreatePolicy → ok:   STATUS=CREATEED, ExternalId заполнен → acceptChan
    → err: Attempts++, STATUS без изменений
3) acceptWorker:
    если STATUS=ACCEPTED (ретрай/доведение цепочки(отправляем на почту)):
        только SendPolicyToEmail → STATUS=SENT
    иначе:
        AcceptPolicy → ok: STATUS=ACCEPTED
                     → err: Attempts++, приступаем к следующему полису
    затем SendPolicyToEmail → STATUS=SENT
```

## Диспетчер:
```text
    При старте: 
        подбирает все заявки в статусах CREATED/ACCEPTED и 
        сразу кладёт их в acceptChan — это позволяет возобновить незавершённые цепочки.
    
    Далее в цикле:
        Читает NEW с пагинацией(Пагинация по Id с lastId; при пустой выдаче сбрасывает lastId=0.): 
            GetInsurancesByStatus(NewInsuranceStatuses, lastId, limitPagination).

    Каждую заявку с Attempts < maxRetry отправляет в createChan.
    (Пауза между итерациями — 20 секунд.)
```

## Поведение воркеров:
```text
1)createWorker:
    Virtu.CreatePolicy(companyId, request):
        Ok: заполняет ExternalId, прокидывает его в q.RgsPolicyRequest.Policy.ID, 
                меняет State=CREATED, сохраняет в БД, передаёт q в acceptChan.
        Error: логирует, инкрементит Attempts (Attempts+1), сохраняет в БД. 
                Заявка будет подобрана позже, если не достигнут maxRetry.

2)acceptWorker:
    Если State==ACCEPTED: 
        сразу SendPolicyToEmail, затем State=SENT.
    Иначе:
        Virtu.AcceptPolicy(companyId, request):
            OK: State=ACCEPTED, сохраняет; затем SendPolicyToEmail → State=SENT.  
            Error: инкремент Attempts, сохранить.
```
## Отправка email
Метод SendPolicyToEmail вызывается после успешного акцепта.

## Ретраи и отсечение вечных задач
- Attempts увеличивается только при ошибках внешних вызовов.
- dispatcher не отдаёт в обработку заявки с Attempts >= maxRetry (по умолчанию 20)


## Также есть крон задача, которая раз в день уведомляет людей, страховки которых закончатся через 5 дней.

## При этом человек может ПРОДЛИТЬ ргс страховку в последние 5 дней месяца.Если у него нет страховки на следующий месяц, тогда он может оформить ее в любой день текущего месяца.
