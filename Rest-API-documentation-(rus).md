[Введение](https://github.com/datawizio/pythonAPI/wiki/REST-API-%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5)<br/>
Общее описание сервиса Datawiz BI. А также основных его команд, ресурсов и данных.

[Аутентификация пользователя](https://github.com/datawizio/pythonAPI/wiki/REST-API-%D0%90%D1%83%D1%82%D0%B5%D0%BD%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D1%8F-%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8F)<br/>
Опис процесса и процедуры проверки личности пользователя.

[Список магазинов](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%BC%D0%B0%D0%B3%D0%B0%D0%B7%D0%B8%D0%BD%D0%BE%D0%B2)<br/>
Это список названий магазинов сети клиента и их идентификаторы. С помощью ресурса можно получить доступ "только для чтения" к списку магазинов. Удалять магазины через REST API нельзя. При необходимости добавить/удалить магазин из сервиса обращайтесь к администратору сервиса.

[Список кассовых терминалов для каждого из магазинов](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%BA%D0%B0%D1%81%D1%81%D0%BE%D0%B2%D1%8B%D1%85-%D1%82%D0%B5%D1%80%D0%BC%D0%B8%D0%BD%D0%B0%D0%BB%D0%BE%D0%B2-%D0%B4%D0%BB%D1%8F-%D0%BA%D0%B0%D0%B6%D0%B4%D0%BE%D0%B3%D0%BE-%D0%B8%D0%B7-%D0%BC%D0%B0%D0%B3%D0%B0%D0%B7%D0%B8%D0%BD%D0%BE%D0%B2)<br/>
Это список терминалов обслуживания покупателей применительно к каждому магазину торговой сети, который дает возможность получить доступ к списку кассовых терминалов, а также добавлять в справочник новые терминалы.

[Справочник категорий товаров](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D1%80%D0%B0%D0%B2%D0%BE%D1%87%D0%BD%D0%B8%D0%BA-%D0%BA%D0%B0%D1%82%D0%B5%D0%B3%D0%BE%D1%80%D0%B8%D0%B9-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%BE%D0%B2)<br/>
Это иерархический список категорий товаров, который дает возможность получить доступ к списку категорий товаров, а также добавлять в справочник новые категории и удалять ненужные.

[Справочник единиц измерения товаров](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D1%80%D0%B0%D0%B2%D0%BE%D1%87%D0%BD%D0%B8%D0%BA-%D0%B5%D0%B4%D0%B8%D0%BD%D0%B8%D1%86-%D0%B8%D0%B7%D0%BC%D0%B5%D1%80%D0%B5%D0%BD%D0%B8%D1%8F-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%BE%D0%B2)<br/>
Это список единиц измерение товаров. С помощью ресурса можно получить доступ к списку единиц измерения товаров, а также добавлять в справочник новые ед.измерения.

[Справочник по товарам](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D1%80%D0%B0%D0%B2%D0%BE%D1%87%D0%BD%D0%B8%D0%BA-%D0%BF%D0%BE-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0%D0%BC)<br/>
Это список названий товаров и их идентификаторов. С помощью этого ресурса можно получить доступ к списку товаров, а также добавлять в справочник новые товары.

[Список клиентов, участвующих в программе лояльности](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82%D0%BE%D0%B2,-%D1%83%D1%87%D0%B0%D1%81%D1%82%D0%B2%D1%83%D1%8E%D1%89%D0%B8%D1%85-%D0%B2-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B5-%D0%BB%D0%BE%D1%8F%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D0%B8)<br/>
Это список покупателей, зарегистрировавшихся в программе лояльности сети магазинов. С помощью которого можно получить доступ к списку клиентов, участвующих в программе лояльности, а также добавлять в справочник новых учасников программы.

[Справочник кассиров](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D1%80%D0%B0%D0%B2%D0%BE%D1%87%D0%BD%D0%B8%D0%BA-%D0%BA%D0%B0%D1%81%D1%81%D0%B8%D1%80%D0%BE%D0%B2)<br/>
Это общий список кассиров сети магазинов, с которым можно получить доступ к списку кассиров, а также добавлять в справочник новые данные.

[Список чеков](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D1%87%D0%B5%D0%BA%D0%BE%D0%B2)<br/>
Это список кассовых чеков. Каждый чек включает в себя список товарных позиций. С помощью которого можно получить доступ к списку чеков, а также добавлять новые чеки.

[Список цен](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D1%86%D0%B5%D0%BD)<br/>
Это список цен товаров магазинов сети клиента. С помощью которого можно получить доступ к списку цен на товари магазинов. А также добавлять новые цены.

[Список остатков](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%BE%D1%81%D1%82%D0%B0%D1%82%D0%BA%D0%BE%D0%B2)<br/>
Это перечень остатков товаров магазинов сети клиента. С помощью которого можно получить доступ к списку остатков товаров. А также добавлять информацию об остатках.

[Список поставщиков товара](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%BF%D0%BE%D1%81%D1%82%D0%B0%D0%B2%D1%89%D0%B8%D0%BA%D0%BE%D0%B2-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0) <br/>
Это список всех поставщиков, с которыми были или ведутся торговые отношения. 

[Список документов на заказ продукта](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%B4%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%BE%D0%B2-%D0%BD%D0%B0-%D0%B7%D0%B0%D0%BA%D0%B0%D0%B7-%D0%BF%D1%80%D0%BE%D0%B4%D1%83%D0%BA%D1%82%D0%B0) <br/>
Это документ, который составляется магазином во время заказа товаров в поставщиков или производителя. Он включает название товара, артикул, штрих-код, единицы измерения, цену и количество товара.

[Список документов на получение товара](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%B4%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%BE%D0%B2-%D0%BD%D0%B0-%D0%BF%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0) <br/>
Это накладная, в которой указаны данные на поставленный поставщиком товар в магазин. В накладной указывается название товара, штрих-код, цена, количество.

[Список документов на перемещение товара](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%B4%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%BE%D0%B2-%D0%BD%D0%B0-%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D1%89%D0%B5%D0%BD%D0%B8%D0%B5-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0) <br/>
Это документ с указанными деталями по поводу перемещения товара между складами и магазинами.

[Справочник контрагентов](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D1%80%D0%B0%D0%B2%D0%BE%D1%87%D0%BD%D0%B8%D0%BA-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%B0%D0%B3%D0%B5%D0%BD%D1%82%D0%BE%D0%B2) <br/>
Это Справочник всех контрагентов, с которыми были или ведутся торговые отношения. 

[Список категорийных менеджеров](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%BA%D0%B0%D1%82%D0%B5%D0%B3%D0%BE%D1%80%D0%B8%D0%B9%D0%BD%D1%8B%D1%85-%D0%BC%D0%B5%D0%BD%D0%B5%D0%B4%D0%B6%D0%B5%D1%80%D0%BE%D0%B2) <br/>
Это список категорийных менеджеров, которые работают в магазинах сети клиента.

[Список акций](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%B0%D0%BA%D1%86%D0%B8%D0%B9) <br/>
Это список акций, которые происходили или происходят в магазинах сети клиента.

[Список брендов](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%B1%D1%80%D0%B5%D0%BD%D0%B4%D0%BE%D0%B2) <br/>
Это список брендов, которые присутствуют в сети.

[Список возвратов поставщикам](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%B2%D0%BE%D0%B7%D0%B2%D1%80%D0%B0%D1%82%D0%BE%D0%B2-%D0%BF%D0%BE%D1%81%D1%82%D0%B0%D0%B2%D1%89%D0%B8%D0%BA%D0%B0%D0%BC)   
Содержит документы возвратов товара поставщикам.

[Список документов оплаты полученного товара](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%B4%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%BE%D0%B2-%D0%BE%D0%BF%D0%BB%D0%B0%D1%82%D1%8B-%D0%BF%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%BD%D0%BE%D0%B3%D0%BE-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0)   
Содержит документы о оплате полученного товара.

[Список документов инвентаризации](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%B4%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%BE%D0%B2-%D0%B8%D0%BD%D0%B2%D0%B5%D0%BD%D1%82%D0%B0%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B8)   
Содержит документы инвентаризации.

[Список документов оприходований (в результате инвентаризации)](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%B4%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%BE%D0%B2-%D0%BE%D0%BF%D1%80%D0%B8%D1%85%D0%BE%D0%B4%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B9-(%D0%B2-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D0%B5-%D0%B8%D0%BD%D0%B2%D0%B5%D0%BD%D1%82%D0%B0%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B8))   
Содержит документы оприходований.

[Список документов списаний](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%B4%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%BE%D0%B2-%D1%81%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B9)   
Содержит документы списаний.

[Список типов списаний](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D1%82%D0%B8%D0%BF%D0%BE%D0%B2-%D1%81%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B9)
Содержит словарь типов списаний.

[Продажи категорий](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%9F%D1%80%D0%BE%D0%B4%D0%B0%D0%B6%D0%B8-%D0%BA%D0%B0%D1%82%D0%B5%D0%B3%D0%BE%D1%80%D0%B8%D0%B9)
Содержит данные о категориях по основым показателям

[Продажи товаров](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%9F%D1%80%D0%BE%D0%B4%D0%B0%D0%B6%D0%B8-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%BE%D0%B2)
Содержит данные о товарах по основым показателям

[Остатки по категориям](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%9E%D1%81%D1%82%D0%B0%D1%82%D0%BA%D0%B8-%D0%BF%D0%BE-%D0%BA%D0%B0%D1%82%D0%B5%D0%B3%D0%BE%D1%80%D0%B8%D1%8F%D0%BC)
Содержит данные об остатках по категориям

[Остатки по товарам](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%9E%D1%81%D1%82%D0%B0%D1%82%D0%BA%D0%B8-%D0%BF%D0%BE-%D1%82%D0%BE%D0%B2%D0%B0%D1%80%D0%B0%D0%BC)
Содержит данные об остатках по товарам

[Продажи программы лояльности](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%9F%D1%80%D0%BE%D0%B4%D0%B0%D0%B6%D0%B8-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D1%8B-%D0%BB%D0%BE%D1%8F%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D0%B8)
Содержит данные о продажах программы лояльности

[Клиенты программы лояльности](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%9A%D0%BB%D0%B8%D0%B5%D0%BD%D1%82%D1%8B-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D1%8B-%D0%BB%D0%BE%D1%8F%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D0%B8)
Содержит данные о клиентах программы лояльности

[Акции](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%90%D0%BA%D1%86%D0%B8%D0%B8)
Содержит агрегированные данные о акциях

[Информация о акции](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%98%D0%BD%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%86%D0%B8%D1%8F-%D0%BE-%D0%B0%D0%BA%D1%86%D0%B8%D0%B8)
Содержит данные об акционных продуктах

[Динамика акций](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%94%D0%B8%D0%BD%D0%B0%D0%BC%D0%B8%D0%BA%D0%B0-%D0%B0%D0%BA%D1%86%D0%B8%D0%B9)
Содержит данные о динамике акций

[Анализ корзин](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%90%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7-%D0%BA%D0%BE%D1%80%D0%B7%D0%B8%D0%BD)
Содержит типичные корзины покупателей в торговой сети

[Трафик клиентов](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A2%D1%80%D0%B0%D1%84%D0%B8%D0%BA-%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82%D0%BE%D0%B2)
Содержит данные о трафике клиентов в магазине, а также дает возможность добавлять новый трафик

[Товары поставщиков](https://github.com/datawizio/pythonAPI/wiki/Rest-API-%D0%A2%D0%BE%D0%B2%D0%B0%D1%80%D1%8B-%D0%BF%D0%BE%D1%81%D1%82%D0%B0%D0%B2%D1%89%D0%B8%D0%BA%D0%BE%D0%B2)
Содержит данные о товарах поставщиков, а также дает возможность добавлять новые

[Загрузка данных на сервис](https://github.com/datawizio/pythonAPI/wiki/Rest-API-Upload-to-service-(rus)) <br/>
Это функции для управления загрузкой данных на сервис.

### [Перечень проблем, которые могут возникнуть во время интеграции](https://github.com/datawizio/pythonAPI/wiki/%D0%9F%D0%B5%D1%80%D0%B5%D1%87%D0%B5%D0%BD%D1%8C-%D0%BF%D1%80%D0%BE%D0%B1%D0%BB%D0%B5%D0%BC,-%D0%BA%D0%BE%D1%82%D0%BE%D1%80%D1%8B%D0%B5-%D0%BC%D0%BE%D0%B3%D1%83%D1%82-%D0%B2%D0%BE%D0%B7%D0%BD%D0%B8%D0%BA%D0%BD%D1%83%D1%82%D1%8C-%D0%B2%D0%BE-%D0%B2%D1%80%D0%B5%D0%BC%D1%8F-%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8)