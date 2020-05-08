

1. Получение всех лотов по критериям
   * Routing: lots/saratov?creatorId=5&status=1
   * Название метода: get (http-get)
   * входные параметры: 
long creatorId = null, 
**int (string?)** regionId - required, 
int statusId = default value (active), 
uint pageId - required, 
uint pageSize = default value (10)
   * выходные параметры: список лотов, где каждый лот: 
{
id, 
title, 
firstPhotoUrl,
minPrice, 
minPriceStep, 
bidsCount, 
maxBidPrice, 
startDateTime,
timeToLeave,
 status (viewed, participated, lider, winer)}
2. Получение деталей лота
   * Routing: lots/1
   * Название метода: get (http-get)
   * входные параметры lotId