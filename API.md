**[DEMO](https://yuanshen.minigg.cn/) 接口地址：**
- [user_info](https://yuanshen.minigg.cn/generator/user_info) `POST | GET`
- [image](https://yuanshen.minigg.cn/image/) `GET`
- [index](https://yuanshen.minigg.cn/) `GET`

# API 列表

## `GET` 图片下载
#### **/images/filename.png**   下载图片

## `POST` 图片生成
#### **/generator/user_info**  生成角色图片 
#### 附加参数：
> `style`: 样式名称（如果不带样式参数，默认以fancy样式返回）
#### 目前支持的样式&样式支持的参数：
|样式名称|支持参数|
|---|---|
|text|暂无参数支持|
|fancy|^`bg_url`: 背景图片链接|
|adachi|^`uid`: 查询结果显示的uid<br>^`avatar`: 查询者的QQ号码或自定义头像的url (仅支持http/https)<br>^`nickname`: 查询者的昵称<br>|
|egenshin|^`uid`: 查询结果显示的uid<br>^`avatar`: 查询者的QQ号码或自定义头像的url (仅支持http/https)<br>^`nickname`: 查询者的昵称<br>|

> 带^参数可省略

### 请求Demo（以egenshin样式为例）

请求地址：https://yuanshen.minigg.cn/generator/user_info

#### Url参数


```
style=egenshin&uid=100012315&nickname=小灰灰

```


#### POST Data

```json
{
    "data": {
	"avatars": [
	    {
                "id": 10000037,
                "image": "https://upload-os-bbs.mihoyo.com/game_record/genshin/character_icon/UI_AvatarIcon_Ganyu.png",
                "name": "甘雨",
                "element": "Cryo",
                "fetter": 10,
                "level": 90,
                "rarity": 5,
                "actived_constellation_num": 6
            }
	],
	"stats": {
            "active_day_number": 404,
            "achievement_number": 492,
            "win_rate": 0,
            "anemoculus_number": 66,
            "geoculus_number": 131,
            "avatar_number": 42,
            "way_point_number": 136,
            "domain_number": 31,
            "spiral_abyss": "12-3",
            "precious_chest_number": 291,
            "luxurious_chest_number": 114,
            "exquisite_chest_number": 1080,
            "common_chest_number": 1370,
            "electroculus_number": 181,
            "magic_chest_number": 45
        },
	"city_explorations": [],
        "world_explorations": [
	    {
                "level": 10,
                "exploration_percentage": 1000,
                "icon": "https://upload-os-bbs.mihoyo.com/game_record/genshin/city_icon/UI_ChapterIcon_Daoqi.png",
                "name": "稻妻",
                "type": "Reputation",
                "offerings": [
                    {
                        "name": "神樱眷顾",
                        "level": 40
                    }
                ],
                "id": 4
            }
	],
        "homes": [
	    {
                "level": 10,
                "visit_num": 64,
                "comfort_num": 21720,
                "item_num": 1325,
                "name": "罗浮洞",
                "icon": "https://upload-os-bbs.mihoyo.com/game_record/genshin/home/UI_HomeworldModule_2_Pic.png",
                "comfort_level_name": "贝阙珠宫",
                "comfort_level_icon": "https://upload-os-bbs.mihoyo.com/game_record/genshin/home/UI_Homeworld_Comfort_10.png"
            }
	]
    }
}
```
实际data格式依选择的样式有所删减


### 返回格式
```json
{
    "Image_url": "/image/20211206164934-h7QddZ8L.png",
    "retcode": 0
}
```
**参数说明**

1.Image_url：图片路径，拼接接口域名即可

2.retcode：
|retcode|备注|
|---|---|
|0|成功生成角色信息图片|
|1|传入data错误|
|2|生成图片时发生错误|
|3|传入style样式名称错误|
|4|图片(文件)路径错误|