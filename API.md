# API 列表

## `GET` 图片下载
### **/images/filename.png**  
下载图片

## `POST` 生成数据
### **/generator/user_info**  
生成角色图片，返回一个url  
#### URL参数：
> `style`: 样式名称
#### 支持的样式：
|名称|参数|
|---|---|
|fancy|`bg_url`: 背景图片链接|
|egenshin|`uid`: 玩家的uid<br>`qid`: 查询者的QQ号码<br>`nickname`: 查询者的昵称|
|text|暂无|