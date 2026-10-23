# 重大更改

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/breaking-changes/`

## 片段 1

```javascript
@property("MyClass")
    class MyClass extends Accessor {
        constructor(properties: Pick<MyClass, "myString">) {
            // This previously worked
            // super();

            // now
            super(properties);
        }

        @property()
        myString: string;
    }

    const instance = new MyClass({ myString: "test" });
    console.log(instance.myString);
```


## 片段 2

```javascript
// Type definitions at 4.27 and earlier
type IGeoSceneDeps = [
 __geoscene.MapConstructor,
 __geoscene.MapViewConstructor
];

// Type definitions at 4.28 and later
type IGeoSceneDeps = [
 typeof __geoscene.Map,
 typeof __geoscene.MapView
];
```


## 片段 3

```javascript
// Create a new MapView
const view = new MapView({
 // set the popup property to a new instance of Popup
 popup: new Popup(...)
});
```

