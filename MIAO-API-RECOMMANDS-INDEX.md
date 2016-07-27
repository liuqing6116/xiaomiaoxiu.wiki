### 特别推荐

App 首屏启动显示给用户的推荐信息

```
GET index.php?r=mainpanel/getlist
```

#### 资料参考

> 接口适用于 App 6.0 （包含）以下版本，以上版本使用[特别推荐加强版]


#### 请求参数

| 字段名      | 必选    | 类型     | 说明             | 备注               |
|:------------|:--------|:---------|:-----------------|:-------------------|
| token | `false` | `string` | OAuth 登录后令牌 | 登录用户必传此参数 |

#### `6.0` 版本（包含）以上返回字段

| 字段名   | 接口返回类型 | 说明           | 备注                                       |
|----------|--------------|----------------|--------------------------------------------|
| search   | `string`     | 全局搜索提示词 | **搜索目的地、帖子、穷游er**<br />默认文字 |
| slide    | `array`      | 头图推荐       | 默认 4 个                                  |
| mguide   | `array`      | 微锦囊推荐     | 默认 4 个                                  |
| discount | `array`      | 折扣推荐       | 默认 4 个                                  |
| trip     | `array`      | 精华游记推荐   | 默认 5 个                                  |

##### slide 数据结构

| 字段名 | 接口返回类型 | 说明 | 备注 |
|--------|--------------|------|------|
| url    | `string`     | 链接 |      |
| photo  | `string`     | 头图 |      |

##### mguide 数据结构

| 字段名      | 接口返回类型 | 说明      | 备注 |
|-------------|--------------|-----------|------|
| id          | `string`     | 微锦囊 ID |      |
| title       | `string`     | 标题      |      |
| photo       | `string`     | 封图      |      |
| user_id     | `string`     | 用户 id   |      |
| username    | `string`     | 用户名    |      |
| avatar      | `string`     | 用户头像  |      |
| description | `string`     | 描述      |      |
| count       | `string`     | POI 数量  |      |

##### discount 数据结构

| 字段名   | 接口返回类型 | 说明     | 备注 |
|----------|--------------|----------|------|
| id       | `integer`    | 折扣 id  |      |
| title    | `string`     | 标题     |      |
| price    | `string`     | 价格     |      |
| priceoff | `string`     | 折扣     |      |
| end_date | `string`     | 到期数据 |      |
| photo    | `string`     | 折扣图片 |      |

##### trip 数据结构

| 字段名          | 接口返回类型 | 说明         | 备注                          |
|-----------------|--------------|--------------|-------------------------------|
| id              | `integer`    | 游记 id      |                               |
| title           | `string`     | 游记标题     |                               |
| photo           | `string`     | 游记预览图   |                               |
| user_id         | `string`     | 用户 id      |                               |
| user_avatar     | `string`     | 用户头像     |                               |
| username        | `string`     | 用户名       |                               |
| likes           | `string`     | 喜欢游记数字 |                               |
| replys          | `string`     | 回复游记数字 |                               |
| views           | `string`     | 查看游记数字 |                               |
| digest_level    | `string`     | 精华级别     | 0/1/2/3<br />`0` 表示不是精华 |
| view_url        | `string`     | 游记链接     |                               |
| view_author_url | `string`     | 用户信息链接 |                               |

```json
{
    "code": 0,
    "msg": "",
    "data": {
        "note": [
            {
                "userId": "6",
                "nickName": "马上有你",
                "headPic": "feed/17_1468929869_1.jpg",
                "sex": "女",
                "content": "今天天气不错",
                "subtopicId": "5",
                "age": "0岁"
            },
            {
                "userId": "11",
                "nickName": "吖吖",
                "headPic": "",
                "sex": "男",
                "content": "哥哥哥哥",
                "subtopicId": "5",
                "age": "0岁"
            },
            {
                "userId": "4",
                "nickName": "我们的生活",
                "headPic": "feed/17_1468926485_1.jpg",
                "sex": "女",
                "content": "今天妈妈没在家",
                "subtopicId": "0",
                "age": "0岁"
            }
        ],
        "messageNum": "0",
        "banner": [
            {
                "url": "example.jpg",
                "jumpId": "1",
                "type": "1",
                "title": "轮播图1"
            },
            {
                "url": "example.jpg",
                "jumpId": "1",
                "type": "1",
                "title": "轮播图2"
            },
            {
                "url": "example.jpg",
                "jumpId": "1",
                "type": "1",
                "title": "轮播图3"
            }
        ],
        "news": [
            {
                "url": "example.jpg",
                "jumpId": "1",
                "type": "2",
                "title": "小喵咨询"
            },
            {
                "url": "example.jpg",
                "jumpId": "1",
                "type": "1",
                "title": "轮播图3"
            }
        ],
        "topic": []
    }
}
```
