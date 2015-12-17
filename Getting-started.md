First add RxFlux to your build gradle file:
```
dependencies {
  compile 'com.hardsoftstudio:rxflux:0.2.1'
}
```

Init RxFlux on your Application class, save the variable to use it later. (Recommended: use DI frameworks)

```java
public void onCreate() {
    super.onCreate();
    rxFlux = RxFlux.init();
}
``` 

Next steps:

1. Setup [Actions](https://github.com/skimarxall/RxFlux/wiki/Actions).
2. Setup [Store](https://github.com/skimarxall/RxFlux/wiki/Store).
3. Setup [View](https://github.com/skimarxall/RxFlux/wiki/View).
4. Using and understanding [RxFlux class](https://github.com/skimarxall/RxFlux/wiki/RxFlux).