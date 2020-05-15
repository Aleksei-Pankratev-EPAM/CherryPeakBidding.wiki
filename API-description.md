# 0. Общие требования
* Все вызовы API требуют авторизации (напр., посредством токена, передаваемого в заголовке `Authorization`). Получение токена производится путем аутентификации на IdentityServer. Информация о пользователе (Id и регион) получается на основании переданного токена.

# 1. Получение всех лотов по критериям
*  Routing: `/api/lots?region=saratov&creator=5&status=active`
*  Название метода: http-get
*  входные параметры: 
<p> Таблица 1.</p>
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
<td>нет</td>
<td>Регион пользователя</td>
<td>Данный регион должен существовать в системе. Регистр не важен</td>
<td>Если значение не передано, то регион пользователя достается из Identity</td>
</tr>

<tr>
<td>status</td>
<td>Статус лота</td>
<td>string</td>
<td>нет</td>
<td>active</td>
<td> см. <a href="https://github.com/Aleksei-Pankratev-EPAM/CherryPeakBidding/wiki/Constants#1-Статусы-лота">Статусы-лота</a></td>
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


* Возможные HTTP codes в ответе
  * 404 - регион не найден
  * 200 - поиск был произведен успешно. Отсутствие подходящих лотов является вариантом нормы.
    *    выходные параметры: список лотов, где каждый лот см. т.2
<p>Таблица 2.</p>

<table>

<tr>
<td>Название свойства</td>
<td>Описание</td>
<td>Тип</td>
<td>Обязательный</td>
<td>Значение по умолчанию</td>
<td>Ограничения</td>
<td>Комментарий</td>
</tr>

<tr>
<td>id</td>
<td>Уникальный идентификатор лота</td>
<td>long</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>title</td>
<td>Название лота</td>
<td>string</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>mainPhotoUrl</td>
<td>Ссылка URL на первое фото</td>
<td>string</td>
<td>нет</td>
<td>null</td>
<td>Валидная URL на картинку.</td>
<td></td>
</tr>

<tr>
<td>startPrice</td>
<td>Начальная цена</td>
<td>decimal</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>minPriceStep</td>
<td>Минимальное приращение цены</td>
<td>decimal</td>
<td>да</td>
<td>5</td>
<td></td>
<td></td>
</tr>

<tr>
<td>bidsCount</td>
<td>Количество предложений</td>
<td>uint</td>
<td>да</td>
<td>0</td>
<td></td>
<td></td>
</tr>

<tr>
<td>maxOffer</td>
<td>Максимальная предложенная цена</td>
<td>decimal</td>
<td>нет</td>
<td>null</td>
<td></td>
<td></td>
</tr>

<tr>
<td>createdAt</td>
<td>Дата и время создания лота</td>
<td>dateTime</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>biddingTime</td>
<td>Время одного раунда в секундах</td>
<td>uint</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>timeToLive</td>
<td>Время в секундах, оставшееся до окончания раунда торгов</td>
<td>uint</td>
<td>да</td>
<td>По умолчанию равно biddingTime</td>
<td></td>
<td></td>
</tr>

<tr>
<td>participationStatus</td>
<td>Статус участия пользователя в аукционе</td>
<td>string</td>
<td>да</td>
<td></td>
<td>См. <a href="https://github.com/Aleksei-Pankratev-EPAM/CherryPeakBidding/wiki/Constants#2-Статус-участия-пользователя-в-аукционе">Статусы участия пользователя в аукционе</a></td>
<td></td>
</tr>

</table>

# 2. Получение деталей лота
* Routing: `/api/lots/1`
* Название метода: http-get
* входные параметры:
    *   id: long *Уникальный идентификатор лота*
* Возможные HTTP codes в ответе
  * 404 - лот не найден
  * 200 - лот найден.
     * выходные параметры: лот с полями из т.2. плюс:

<p>Таблица 3.</p>

<table>

<tr>
<td>Название свойства</td>
<td>Описание</td>
<td>Тип</td>
<td>Обязательный</td>
<td>Значение по умолчанию</td>
<td>Ограничения</td>
<td>Комментарий</td>
</tr>

<tr>
<td>description</td>
<td>Описание лота</td>
<td>string</td>
<td>нет</td>
<td>null</td>
<td></td>
<td></td>
</tr>

<tr>
<td>photos</td>
<td>Ссылки URL на фото</td>
<td>string[]</td>
<td>нет</td>
<td>[]</td>
<td>Валидные URL на картинку. Используется только первая</td>
<td></td>
</tr>

<tr>
<td>bids</td>
<td>Описание лота</td>
<td>[] предложений, где каждый объект см. т.4</td>
<td>нет</td>
<td>[]</td>
<td></td>
<td></td>
</tr>

</table>

<p>Таблица 4.</p>

<table>

<tr>
<td>Название свойства</td>
<td>Описание</td>
<td>Тип</td>
<td>Обязательный</td>
<td>Значение по умолчанию</td>
<td>Ограничения</td>
<td>Комментарий</td>
</tr>

<tr>
<td>bidder</td>
<td>Имя создателя предложения</td>
<td>string</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>price</td>
<td>Предлагаемая цена</td>
<td>decimal</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>createdAt</td>
<td>Дата создания предложения</td>
<td>dateTime</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

</table>

# 3. Добавление фото для лота
* Routing: `/api/photos`
* Название метода: addPhoto (http-post)
* входные параметры:

<p>Таблица 5.</p>

<table>

<tr>
<td>Название свойства</td>
<td>Описание</td>
<td>Тип</td>
<td>Обязательный</td>
<td>Значение по умолчанию</td>
<td>Ограничения</td>
<td>Комментарий</td>
</tr>

<tr>
<td>lotGuid</td>
<td>GUID лота, к которому прикрепляется фото. Генерируется клиентом.</td>
<td>string</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>photo</td>
<td>Картинка</td>
<td>FormData</td>
<td>да</td>
<td></td>
<td>Максимальный размер фото - 5MB</td>
<td></td>
</tr>

</table>

* выходные параметры:
   * url: string

# 4. Создать лот
* Routing: `/api/lots`
* Название метода: http-post
* входные параметры:

<p>Таблица 6.</p>

<table>

<tr>
<td>Название свойства</td>
<td>Описание</td>
<td>Тип</td>
<td>Обязательный</td>
<td>Значение по умолчанию</td>
<td>Ограничения</td>
<td>Комментарий</td>
</tr>

<tr>
<td>lotGuid</td>
<td>GUID лота. Создается на клиенте, служит для связывания с ранее загруженными изображениями.</td>
<td>string</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>title</td>
<td>Название лота</td>
<td>string</td>
<td>да</td>
<td></td>
<td>Максимальная длина 50 символов</td>
<td></td>
</tr>

<tr>
<td>description</td>
<td>Описание лота</td>
<td>string</td>
<td>нет</td>
<td></td>
<td>Максимальная длина 1000 символов</td>
<td></td>
</tr>

<tr>
<td>startPrice</td>
<td>Начальная цена</td>
<td>decimal</td>
<td>да</td>
<td>1</td>
<td>Положительное число</td>
<td></td>
</tr>

<tr>
<td>biddingTime</td>
<td>Время одного раунда торгов в секундах</td>
<td>uint</td>
<td>да</td>
<td>180</td>
<td>Положительное число</td>
<td></td>
</tr>

</table>

* Возможные HTTP codes в ответе
  * 404 - создатель не найден
  * 201 - лот создан успешно.
    * Ссылку на получение деталей лота - см. п.2.

# 5. Добавить предложение по лоту
* Routing: `/api/lots/{lotId}/bids`
* Название метода: http-post
* входные параметры:

<p>Таблица 7.</p>

<table>

<tr>
<td>Название свойства</td>
<td>Описание</td>
<td>Тип</td>
<td>Обязательный</td>
<td>Значение по умолчанию</td>
<td>Ограничения</td>
<td>Комментарий</td>
</tr>

<tr>
<td>lotId</td>
<td>Идентификатор лота, по которому создается предложение</td>
<td>long</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>offer</td>
<td>Сумма предложения</td>
<td>decimal </td>
<td>да</td>
<td></td>
<td>Не должна быть меньше, чем текущее максимальное значение предложения по лоту + минимальный шаг приращения цены</td>
<td></td>
</tr>

</table>

* Возможные HTTP codes в ответе
  * 404 - лот не найден
  * 400 - предложение поступило после закрытия торгов, или предложенная сумма недостаточна, или у пользователя недостаточно средств на счету (детализация в теле ответа)
  * 201 - предложение создано успешно

# 6. Получить баланс счета пользователя
* Routing: `/api/users/{userId}/balance`
* Название метода: http-get
* входные параметры:
  * userId: long (required)
* выходные параметры:
  * balance: decimal

* Возможные HTTP codes в ответе
  * 403 - userId не соответствует Id текущего пользователя (если пользователь - не администратор)
  * 200 - успешно

# 7. Получить статистику
* Routing: api/top/
* Название метода: http-get
* Входные параметры
* Возможные HTTP codes в ответе
  * 200 - успешно
    * выходные параметры:

<p>Таблица 8.</p>

<table>

<tr>
<td>Название свойства</td>
<td>Описание</td>
<td>Тип</td>
<td>Обязательный</td>
<td>Значение по умолчанию</td>
<td>Ограничения</td>
<td>Комментарий</td>
</tr>

<tr>
<td>lots</td>
<td>Топ 3 самых дорогих проданных лотов</td>
<td>Сложный объект, см. т.9. Контракт объектов в разрезе интервала времени описан в т.10</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>sellers</td>
<td>Топ 3 пользователей по величине выручки</td>
<td>Сложный объект, см. т.9. Контракт объектов в разрезе интервала времени описан в т.11</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>buyers</td>
<td>Топ 3 пользователей по количеству приобретенных лотов</td>
<td>Сложный объект, см. т.9. Контракт объектов в разрезе интервала времени описан в т.11</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>regions</td>
<td>Топ 3 регионов с максимальным количеством завершенных аукционов </td>
<td>Сложный объект, см. т.9. Контракт объектов в разрезе интервала времени описан в т.12</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

</table>

<p>Таблица 9.</p>

<table>

<tr>
<td>Название свойства</td>
<td>Описание</td>
<td>Тип</td>
<td>Обязательный</td>
<td>Значение по умолчанию</td>
<td>Ограничения</td>
<td>Комментарий</td>
</tr>

<tr>
<td>hour</td>
<td>Список топовых значений в разрезе последнего часа</td>
<td>[] объектов из т.10-12 (все объекты одного типа)</td>
<td>да</td>
<td>[]</td>
<td></td>
<td></td>
</tr>

<tr>
<td>day</td>
<td>Список топовых значений в разрезе последних суток (начало в 0:00)</td>
<td>[] объектов из т.10-12 (все объекты одного типа)</td>
<td>да</td>
<td>[]</td>
<td></td>
<td></td>
</tr>

<tr>
<td>all</td>
<td>Список топовых значений в разрезе всего временнего интервала</td>
<td>[] объектов из т.10-12 (все объекты одного типа)</td>
<td>да</td>
<td>[]</td>
<td></td>
<td></td>
</tr>

</table>

<p>Таблица 10.  Строка для рейтинга лотов</p>

<table>

<tr>
<td>Название свойства</td>
<td>Описание</td>
<td>Тип</td>
<td>Обязательный</td>
<td>Значение по умолчанию</td>
<td>Ограничения</td>
<td>Комментарий</td>
</tr>

<tr>
<td>rate</td>
<td>Позиция в топе</td>
<td>uint</td>
<td>да</td>
<td></td>
<td>Положительное число от 1</td>
<td></td>
</tr>

<tr>
<td>title</td>
<td>Название лота</td>
<td>string</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>lotId</td>
<td>Идентификатор лота</td>
<td>string</td>
<td>да</td>
<td></td>
<td>GUID</td>
<td></td>
</tr>

<tr>
<td>amount</td>
<td>Цена лота</td>
<td>decimal</td>
<td>да</td>
<td>0</td>
<td>Положительное число</td>
<td></td>
</tr>

</table>

<p>Таблица 11. Строка для рейтинга пользователей</p>

<table>

<tr>
<td>Название свойства</td>
<td>Описание</td>
<td>Тип</td>
<td>Обязательный</td>
<td>Значение по умолчанию</td>
<td>Ограничения</td>
<td>Комментарий</td>
</tr>

<tr>
<td>rate</td>
<td>Позиция в топе</td>
<td>uint</td>
<td>да</td>
<td></td>
<td>Положительное число от 1</td>
<td></td>
</tr>

<tr>
<td>title</td>
<td>Имя пользователя</td>
<td>string</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>amount</td>
<td>Выручка</td>
<td>decimal</td>
<td>нет</td>
<td>null</td>
<td>Положительное число</td>
<td></td>
</tr>

<tr>
<td>count</td>
<td>Количество купленных лотов</td>
<td>uint</td>
<td>нет</td>
<td>null</td>
<td>Положительное число</td>
<td></td>
</tr>

</table>

<p>Таблица 12. Строка для рейтинга регионов</p>

<table>

<tr>
<td>Название свойства</td>
<td>Описание</td>
<td>Тип</td>
<td>Обязательный</td>
<td>Значение по умолчанию</td>
<td>Ограничения</td>
<td>Комментарий</td>
</tr>

<tr>
<td>rate</td>
<td>Позиция в топе</td>
<td>uint</td>
<td>да</td>
<td></td>
<td>Положительное число от 1</td>
<td></td>
</tr>

<tr>
<td>region</td>
<td>Строковое уникальное название региона на латинице</td>
<td>string</td>
<td>да</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td>title</td>
<td>Имя региона</td>
<td>string</td>
<td>да</td>
<td></td>
<td>Название лота</td>
<td></td>
</tr>

<tr>
<td>count</td>
<td>Количество лотов</td>
<td>uint</td>
<td>да</td>
<td></td>
<td>Положительное число</td>
<td></td>
</tr>

</table>

# 8. Закрыть лот
* Routing: `/api/lots/{lotId}`
* Название метода: http-patch
* входные параметры:
  * lotId: long (required)
  * status: completed, см. <a href="https://github.com/Aleksei-Pankratev-EPAM/CherryPeakBidding/wiki/Constants#1-Статусы-лота">Статусы лота</a>

* Возможные HTTP codes в ответе
  * 404 - лот не найден
  * 403 - нет прав
  * 400 - уже закрыт
  * 200 - успешно

# 9. Подписаться на обновления по лотам
**Not implemented**

***

# 10. Authentication and Authorization

**Для аутентификации будет использоваться IdentityServer**
* 
http://localhost:5000/.well-known/openid-configuration, you should see the so-called discovery document. The discovery document is a standard endpoint in identity servers. The discovery document will be used by your clients and APIs to download the necessary configuration data.

For communication from SPA client with IdentityServer should be used oidc-client kibrary (identityModel)

# 11. Register
* Routing: user/sign-up
* Название метода: singUp (http-post)
* Входные параметры:

<p>Таблица 13.</p>

<table>

<tr>
<td>Название свойства</td>
<td>Описание</td>
<td>Тип</td>
<td>Обязательный</td>
<td>Значение по умолчанию</td>
<td>Ограничения</td>
<td>Комментарий</td>
</tr>

<tr>
<td>login</td>
<td>Логин</td>
<td>string</td>
<td>да</td>
<td></td>
<td>См. <a href="https://github.com/Aleksei-Pankratev-EPAM/CherryPeakBidding/wiki/Security#1-Требования-к-логину">Требования к логину</a></td>
<td></td>
</tr>

<tr>
<td>email</td>
<td>Адрес электронной почты</td>
<td>string</td>
<td>да</td>
<td></td>
<td>См. <a href="https://github.com/Aleksei-Pankratev-EPAM/CherryPeakBidding/wiki/Security#2-Требования-к-e-mail">Требования к email</a></td>
<td></td>
</tr>

<tr>
<td>password</td>
<td>Пароль</td>
<td>string</td>
<td>да</td>
<td></td>
<td>См. <a href="https://github.com/Aleksei-Pankratev-EPAM/CherryPeakBidding/wiki/Security#3-Требования-к-паролю">Требования к паролю</a> и <a href="https://github.com/Aleksei-Pankratev-EPAM/CherryPeakBidding/wiki/Security#4-Требования-к-передаче-пароля-по-сети">Требования к передаче пароля по сети</a></td>
<td></td>
</tr>

<tr>
<td>region</td>
<td>Ключ региона</td>
<td>string</td>
<td>да</td>
<td></td>
<td>Валидный существующий регион см. <a href="https://github.com/Aleksei-Pankratev-EPAM/CherryPeakBidding/wiki/Constants#3-Регионы">Регионы</a></td>
<td>Пример: saratov</td>
</tr>

</table>

* Выходные параметры:
  * успешно/неуспешно
# 12. Log in
* Routing: user/sign-in
* Название метода: singIn (http-post)
* Входные параметры:

<p>Таблица 14.</p>

<table>

<tr>
<td>Название свойства</td>
<td>Описание</td>
<td>Тип</td>
<td>Обязательный</td>
<td>Значение по умолчанию</td>
<td>Комментарий</td>
</tr>

<tr>
<td>login</td>
<td>Логин</td>
<td>string</td>
<td>да</td>
<td></td>
<td></td>
</tr>

<tr>
<td>password</td>
<td>Пароль</td>
<td>string</td>
<td>да</td>
<td></td>
<td></td>
</tr>

<tr>
<td>rememberMe</td>
<td>Запомнить меня?</td>
<td>bool</td>
<td>нет</td>
<td></td>
<td></td>
</tr>

</table>

* Выходные параметры:
  * успешно/неуспешно
# 12. Log out
* Routing: user/sign-out
* Название метода: singOut (http-get)
* Входные параметры:
  * ????
* Выходные параметры:
  * успешно/неуспешно
