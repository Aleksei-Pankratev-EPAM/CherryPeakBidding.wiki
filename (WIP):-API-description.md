# 1. Получение всех лотов по критериям
*  Routing: lots/saratov?creatorId=5&status=1
*  Название метода: get (http-get)
*  входные параметры: 
<table>
<tr>
<td>Название параметра</td>
<td>Описание</td>
<td>Тип</td>
<td>Обязательный</td>
<td>Значение по умолчанию</td>
<td>Ограничения</td>
<td>Комментарий</td>
</tr>
<tr>
<td>creator</td>
<td>Идентификатор создателя лота</td>
<td>long</td>
<td>нет</td>
<td>null</td>
<td></td>
<td></td>
</tr>
<tr>
<td>region</td>
<td>Название центрального города региона на латинице</td>
<td>string </td>
<td>да</td>
<td></td>
<td>Данный регион должен существовать в системе. Регистр не важен</td>
<td>Пример: saratov. Является ли регион обязательным параметром? Если да, то откуда нам взять регион с UI? Если нет, тогда мы берем его по Identity?</td>
</tr>
<tr>
<td>status</td>
<td>Статус лота</td>
<td>string</td>
<td>нет</td>
<td>active</td>
<td> Допустимые статусы: см. [Статусы] (https://github.com/Aleksei-Pankratev-EPAM/CherryPeakBidding/wiki/(WIP)-Constants#1-%D0%A1%D1%82%D0%B0%D1%82%D1%83%D1%81%D1%8B-%D0%BB%D0%BE%D1%82%D0%B0) </td>
<td></td>
</tr>
<tr>
<td>page</td>
<td>Номер страницы</td>
<td>uint</td>
<td>нет</td>
<td>1</td>
<td>Положительное целое число</td>
<td></td>
</tr>
<tr>
<td>pageSize</td>
<td>Количество элементов на странице</td>
<td>uint</td>
<td>нет</td>
<td>10</td>
<td>Положительное целое число</td>
<td></td>
</tr>
</table>

* выходные параметры: список лотов, где каждый лот: 
{
    *   id: long *Уникальный идентификатор*, 
    *   title: string *Название лота*, 
    *   mainPhotoUrl: string (not required) *Ссылка URL на фото*,
    *   startPrice: decimal *Начальная цена*,
    *   minPriceStep: decimal *Минимальное приращение цены*, 
    *   bidsCount: uint *Количество предложений*, 
    *   maxOffer: decimal *Максимальная предложенная цена*,
    *   createdAt: dateTime *Дата и время создания лота*,
    *   biddingTime: uint *Время одного раунда в секундах*,
    *   timeToLive: uint *Время в секундах, оставшееся до окончания раунда торгов*,
    *   participationStatus: string (viewed, participated, leader, winner) **
}

# 2. Получение деталей лота
  * Routing: lots/1
  * Название метода: get (http-get)
  * входные параметры:
    *   id: long *Уникальный идентификатор лота*
  * выходные параметры: лот со следующими полями:
 {
    * id: long *Уникальный идентификатор лота*, 
    * title: string *Наименование лота*, 
    * photos: string[] **,
    * startPrice: decimal, 
    * minPriceStep: decimal, 
    * bidsCount: uint, 
    * maxOffer: decimal, 
    * createdAt: dateTime *Дата и время создания лота*,
    * biddingTime: uint *Время одного раунда в секундах*,
    * participationStatus: string (viewed, participated, leader, winner) **
    * description: string
    * bids: [] **, где каждый элемент ->
      * bidder: string *имя создателя предложения*,
      * price: decimal *предлагаемая цена*,
      * createdAt: datetime *дата создания предложения*
}
# 3. Добавление фото для лота
* Routing: lots/photos/add
* Название метода: addPhoto (http-post)
* входные параметры:
   * photoId: string (required?) *GUID*,
   * photo: byte[] (required)
* выходные параметры:
   * url: string
# 4. Создать лот
* Routing: lots/create
* Название метода: create (http-post)
* входные параметры:
   * title: string (required),
   * description: string,
   * startPrice: decimal (default value = 5.0),
   * biddingTime: uint (default value = 180?),
   * photos: string[],
   * creatorId: long (required) _Или мы можем получить эту информацию из сессии? Как тогда мы будем пользоваться этим методом через API?_
* выходные данные:
   * Ссылку на получение деталей лота(201 код) - см. п.2.
# 5. Добавить предложение по лоту
* Routing: bids/create
* Название метода: create (http-post)
* входные параметры:
   * bidderId: long (required)  _Или мы можем получить эту информацию из сессии? Как тогда мы будем пользоваться этим методом через API? Или для API мы будем получать токен IdentityServer-a?_
   * lotId: long (required),
   * offer: decimal (required)
* выходные данные:
   * Результат - успешно/неуспешно
# 6. Получить баланс счета пользователя
* Routing: user/get-personal-account/1
* Название метода: getPersonalAccount (http-get)
* входные параметры:
  * userId: long (required)
* выходные параметры:
{
  * balance: decimal
}
# 7. Получить статистику
* Routing: top/lots/, top/sellers/hour, top/buyers/day, top/regions/all
* Название метода: top (http-get)
* входные параметры:
  * category: string (required),
  * duration: string (default value = hour). *Временной разрез. Доступные значения: hour/day/all*
* выходные параметры: список, где каждый элемент ->
{
  * rate: uint,
  * title: string *Имя объекта из категории - Саратов, Стул, Иванов*,
  * value: decimal 
}
# 8. Закрыть лот
* Routing: lots/complete/1
* Название метода: complete (http-get)
* входные параметры:
  * lotId: long (required)
* выходные параметры:
  * успешно/неуспешно

**Необходимо согласование с @Liudmila_Timofeeva**
# 9. Register
* Routing: user/sign-up
* Название метода: singUp (http-post)
* Входные параметры:
  * login: string (required),
  * password: string (required) *hashed value*,
  * email: string (required),
  * region: string (required)  
* Выходные параметры:
  * успешно/неуспешно
# 10. Log in
* Routing: user/sign-in
* Название метода: singIn (http-post)
* Входные параметры:
  * login: string (required),
  * password: string (required) *hashed value*,
  * rememberMe: bool
* Выходные параметры:
  * успешно/неуспешно
# 11. Log out
* Routing: user/sign-out
* Название метода: singOut (http-get)
* Входные параметры:
  * ????
* Выходные параметры:
  * успешно/неуспешно


!!!! Добавить возможные response HTTP Codes для каждого метода
Добавить ограничения 
по длине строк/значениям
требования по паролю/логину
размер картинки
