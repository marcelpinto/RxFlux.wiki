First of add RxFlux to your build gradle file:
```
dependencies {
  compile 'com.hardsoftstudio:rxflux:0.2.1'
}
```

Init RxFlux on your Application class

```java
public void onCreate() {
    super.onCreate();
    rxFlux = RxFlux.init();
}
``` 