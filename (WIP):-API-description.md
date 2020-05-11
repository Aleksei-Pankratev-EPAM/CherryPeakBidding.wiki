# 1. Получение всех аукционов по критериям
*  Routing: lots/saratov?creatorId=5&status=1
*  Название метода: get (http-get)
*  входные параметры: 
    *  creator: long (defaultValue = null) *Создатель аукциона*, 
    *  region: string (required) *Название центрального города региона. Пример: saratov*, 
    *  status: string (default value 'active') *Статус аукциона*, 
    *  page: uint (default value 1) *Номер страницы*, 
    *  pageSize: uint (default value 10) *Количество элементов на странице*
* выходные параметры: список лотов, где каждый лот: 
{
    *   id: long, 
    *   title: string, 
    *   mainPhotoUrl: string,
    *   minPrice: decimal, *AP: `startPrice` ?*
    *   minPriceStep: decimal, 
    *   bidsCount: uint, 
    *   maxBidPrice: decimal, *AP: `maxOffer`?*
    *   startDateTime: dateTime, *AP: `createdAt`?*
    *   timeToLeave: uint, *AP: `timeToLive` (кстати, не leave) двусмысленно: может означать полное время жизни лота, в то время как это время раунда торгов. Может быть `biddingTime`? А кстати, что будет в этом поле: время торгов, установленное создателем лота, или сколько времени ему жить осталось? Нужны оба, и их надо явным образом разграничить. Кстати, предлагаю везде время хранить и передавать в целых секундах (и зафиксировать это в контрактах для исключения двусмысленностей), а к минутам/часам приводить на UI*
    *   status: string (viewed, participated, leader, winner) *AP: Я изначально думал про коллекцию булевых признаков, но вообще да, невозможно стать лидером, не приняв участия, невозможно принять участие, не просмотрев и т.п. Так что такой подход со статусами тоже возможен. Но с т.з. визуализации на фронте все-таки удобнее иметь отдельные признаки, тогда признак `viewed` отвечает за, к примеру, полужирное начертание (как в эл. почте), `isLeader` за одну иконку, `isWinner` за другую и т.д. Но не настаиваю. Кстати, насколько я понял, в реквесте мы тоже указываем `status`, но там имеется в виду другой статус - типа, активные/завершенные/все. Если так, то эти поля должны называться по-разному.*
}

# 2. Получение деталей лота
  * Routing: lots/1
  * Название метода: get (http-get)
  * входные параметры:
    *   lotId: long
  * выходные параметры: лот со следующими полями:
 {
    * id: long, 
    * title: string, 
    * PhotoUrlList: string[], *AP: `photos`?*
    * minPrice: decimal, 
    * minPriceStep: decimal, 
    * bidsCount: uint, 
    * maxBidPrice: decimal, 
    * startDateTime: dateTime,*AP: `createdAt`?*
    * timeToLeave: uint,
    * status: string (viewed, participated, lider, winer)
    * description: string
    * bidsList: []*AP: `bids`?*, где каждый элемент ->
      * bidder: string,
      * price: decimal,
      * offerTime: datetime *AP: `createdAt`?*
}
# 3. Создать лот
* Routing: lots/create
* Название метода: post (http-post)
* входные параметры:
   * title: string (required),
   * minPrice: decimal (default value = 5.0),
 *  biddingTime: ??? (default value = 180?),
* photos: string[],
* creatorId: long (required) _Или мы можем получить эту информацию из сессии?_
# 4. Добавить предложение по лоту
# 5. Получить баланс счета пользователя
# 6. Получить статистику