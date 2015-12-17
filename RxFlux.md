Main class responsible to connect each part based on the Android life-cycle. 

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