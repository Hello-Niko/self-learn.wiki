Welcome to the self-learn wiki!
# 1级标题
你好
[1234](https://search.bilibili.com/all?keyword=BIOS%E5%8E%9F%E7%90%86%E8%AE%B2%E8%A7%A3)
## 二级标题
你好
![美景](https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1588418949801&di=c2a4d72d55d185137459ee8a7fd17774&imgtype=0&src=http%3A%2F%2Fpic1.win4000.com%2Fwallpaper%2F2017-11-01%2F59f92ee195bef.png)
### 三级标题
你好
**你好**
_你好_
_**你好**_

`
class Battery:
    def __init__(self, battery_size=70):
        self.battery_size = battery_size

    def describe_battery(self):
        print(self.battery_size)
`
`
class Restaurant:
    def __init__(self, restaurant_name, cuisine_type):
        self.restaurant_name = restaurant_name
        self.cuisine_type = cuisine_type
        # self.battery = Battery()

    def describe_restaurant(self):
        print('This is ' + self.restaurant_name)
        print('My type is ' + self.cuisine_type)
`
`
class Hotel(Restaurant):
    def sleep(self,):
        print('Book days')
`
