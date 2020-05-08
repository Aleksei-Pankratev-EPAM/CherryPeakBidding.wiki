

1. Получение всех лотов по критериям
      *  Routing: lots/saratov?creatorId=5&status=1
      *  Название метода: get (http-get)
      *  входные параметры: 
           *   creatorId: long (defaultValue = null), 
           *   regionId: **int (string?)** (required), 
           *   statusId: int (default value 1), 
           *   pageId: uint (required), 
           *   pageSize: uint (default value 10)
      * выходные параметры: список лотов, где каждый лот: 
{
           *   id: long, 
           *   title: string, 
           *   firstPhotoUrl: string,
           *   minPrice: decimal, 
           *   minPriceStep: decimal, 
           *   bidsCount: uint, 
           *   maxBidPrice: decimal, 
           *   startDateTime: dateTime,
           *   timeToLeave: uint,
           *   status: string (viewed, participated, lider, winer)
         }
2. Получение деталей лота
   * Routing: lots/1
   * Название метода: get (http-get)
   * входные параметры:
           *   lotId: long
   * выходные параметры: лот со следующими полями:
 {
           *   id: long, 
           *   title: string, 
           *   PhotoUrlList: string[],
           *   minPrice: decimal, 
           *   minPriceStep: decimal, 
           *   bidsCount: uint, 
           *   maxBidPrice: decimal, 
           *   startDateTime: dateTime,
           *   timeToLeave: uint,
           *   status: string (viewed, participated, lider, winer)
           *   description: string
           *   bidsList: [], где каждый элемент ->
                        *     bidder: string,
                        *     price: decimal,
                        *     offerTime: datetime
}
