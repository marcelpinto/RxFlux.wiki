Main class responsible to connect each part based on the Android life-cycle. 

### Flow

1. RxFlux will ask the activity during its creation to register the desired Stores as we saw in [**onRxStoresRegister**](https://github.com/skimarxall/RxFlux/wiki/View)
2. On activity resume RxFlux will register that activity to the dispatcher. 
3. On activity pause RxFlux will unregister that activity from the dispatcher.
4. When the last activity is destroyed RxFlux will call shutdown.

Why register _**onResume**_ and unregister _**onPause**_? <br>

This is the proper way to handle activity life-cycle, avoiding the view to get store changes and triggering any modification of the UI when is not in foreground. 
A good practice is to check during _**onResume**_ the state of the desired store and update the UI.

### Public Methods

```java
  public static RxFlux init(Application application) {
    if (instance != null) throw new IllegalStateException("Init was already called");
    return instance = new RxFlux(application);
  }
```
Initialize the RxFlux framework, this method must be called on application creation and only once.

```java
  public static void shutdown() {
    if (instance == null) return;
    instance.subscriptionManager.clear();
    instance.dispatcher.unregisterAll();
  }
```
Call this method to stop the app and clear all the subscriptions and registrations.

```java
  public RxBus getRxBus() {
    return rxBus;
  }
```
The instance of the RxBus in case you want to reused inside your application as a default bus system.

```java
  public Dispatcher getDispatcher() {
    return dispatcher;
  }
```
The instance of the dispatcher, responsible to handle subscriptions and deliver bus even to the right spot. Use this instance when creating a RxActionCreator.

```java
  public SubscriptionManager getSubscriptionManager() {
    return subscriptionManager;
  }
```
The instance of the subscription manager in case you want to reuse for something else. Use this instance when creating a RxActionCreator. 

## Logging

With the new version 0.3.1 you can log what is happening in your flow.

Set the log level you want using the static variable from RxFlux.LOG_LEVEL.

```java
RxFlux.LOG_LEVEL = BuildConfig.DEBUG ? LogLevel.FULL : LogLevel.NONE;
```
