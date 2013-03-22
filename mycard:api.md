以下是mycard开放的api列表，目前很少有第三方调用我们的资源，我们并不清楚有什么样的需求，如果您希望调用我们的数据但是没列在下面，可以在本项目提出issue来申请api
另外，如果您使用了api，请务必与我们联系以让我们知道这个api在被使用，否则随时可能改变。

## 数据相关
### 卡片数据
http://my-card.in/cards.json

数据库遵循mongolab和mongodb的查询接口，请参阅:  
https://support.mongolab.com/entries/20433053-REST-API-for-MongoDB  
http://docs.mongodb.org/manual/reference/operators/#query-selectors  

### 卡片文本
目前我们只维护中文和德语的数据库，需要更多翻译数据请联系我们。  
http://my-card.in/cards_zh.json  
http://my-card.in/cards_de.json

### 卡图
目前我们只提供中文卡图，需要其他卡图请联系我们  
完整大小 http://images.my-card.in/:id.jpg  
缩略大小 http://images.my-card.in/thumbnail/:id.jpg

## 对战相关
### 对战服务器列表
http://my-card.in/servers.json
### 房间列表
获取房间列表 http://my-card.in/rooms.json  
获取房间列表并实时更新 ws://my-card.in/rooms.json
### 自动匹配
http://my-card.in/match  
将会挂起那个请求，直到匹配成功返回一个结果，您必须(MUST)立即加入那个房间。

## 聊天相关
XMPP: my-card.in (srv记录解析)  
XMPP: conference: conference.my-card.in