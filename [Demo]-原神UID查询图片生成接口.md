接口地址：[https://yuanshen.minigg.cn/generator/user_info][1]

请求方式：Post

# API 列表

## `GET` 图片下载
#### **/images/filename.png**   下载图片

## `POST` 生成数据
#### **/generator/user_info**  生成角色图片 
## `GET` 附带参数：
> `style`: 样式名称（如果不带样式参数，默认以fancy样式返回）
#### 目前支持的样式&样式支持的参数：
|样式名称|支持参数|
|---|---|
|fancy|`bg_url`: 背景图片链接<br>可省略bg_url参数|
|egenshin|`uid`: 查询结果显示的uid<br>`qid`: 查询者的QQ号码<br>`nickname`: 查询者的昵称<br>可省略uid/qid/nickname参数|
|text|暂无参数支持|

### 请求Demo（以egenshin格式为例）

请求地址：https://yuanshen.minigg.cn/generator/user_info

GET参数


```
style=egenshin&uid=100012315&nickname=小灰灰

```


POST参数
```
{
    "data":{
        "role": "None",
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
        },{
            "id": 10000044,
            "image": "https://upload-os-bbs.mihoyo.com/game_record/genshin/character_icon/UI_AvatarIcon_Xinyan.png",
            "name": "辛焱",
            "element": "Pyro",
            "fetter": 10,
            "level": 21,
            "rarity": 4,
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
            },
            {
                "level": 12,
                "exploration_percentage": 1000,
                "icon": "https://upload-os-bbs.mihoyo.com/game_record/genshin/city_icon/UI_ChapterIcon_Dragonspine.png",
                "name": "龙脊雪山",
                "type": "Offering",
                "offerings": [
                    {
                        "name": "忍冬之树",
                        "level": 12
                    }
                ],
                "id": 3
            },
            {
                "level": 8,
                "exploration_percentage": 1000,
                "icon": "https://upload-os-bbs.mihoyo.com/game_record/genshin/city_icon/UI_ChapterIcon_Liyue.png",
                "name": "璃月",
                "type": "Reputation",
                "offerings": [],
                "id": 2
            },
            {
                "level": 8,
                "exploration_percentage": 1000,
                "icon": "https://upload-os-bbs.mihoyo.com/game_record/genshin/city_icon/UI_ChapterIcon_Mengde.png",
                "name": "蒙德",
                "type": "Reputation",
                "offerings": [],
                "id": 1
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
            },
            {
                "level": 10,
                "visit_num": 64,
                "comfort_num": 21720,
                "item_num": 1325,
                "name": "翠黛峰",
                "icon": "https://upload-os-bbs.mihoyo.com/game_record/genshin/home/UI_HomeworldModule_1_Pic.png",
                "comfort_level_name": "贝阙珠宫",
                "comfort_level_icon": "https://upload-os-bbs.mihoyo.com/game_record/genshin/home/UI_Homeworld_Comfort_10.png"
            },
            {
                "level": 10,
                "visit_num": 64,
                "comfort_num": 21720,
                "item_num": 1325,
                "name": "清琼岛",
                "icon": "https://upload-os-bbs.mihoyo.com/game_record/genshin/home/UI_HomeworldModule_3_Pic.png",
                "comfort_level_name": "贝阙珠宫",
                "comfort_level_icon": "https://upload-os-bbs.mihoyo.com/game_record/genshin/home/UI_Homeworld_Comfort_10.png"
            },
            {
                "level": 10,
                "visit_num": 64,
                "comfort_num": 21720,
                "item_num": 1325,
                "name": "绘绮庭",
                "icon": "https://upload-os-bbs.mihoyo.com/game_record/genshin/home/UI_HomeworldModule_4_Pic.png",
                "comfort_level_name": "贝阙珠宫",
                "comfort_level_icon": "https://upload-os-bbs.mihoyo.com/game_record/genshin/home/UI_Homeworld_Comfort_10.png"
            }
        ]
    }
}
```


### 返回格式

```
{
"Image_url": "/image/20211206164934-h7QddZ8L.png",
"retcode": 0
}
```
**参数说明**

1.Image_url：图片路径，拼接接口域名即可

2.retcode：目前返回值默认为0，预留参数，目前未定义

  [1]: https://yuanshen.minigg.cn/generator/user_info