## Setup

The view is the responsible of trigger actions, register stores and use its data.
The first step is that each activity of our project must implements RxViewDispatch.

**_onRxStoresRegister_** will tell RxFlux which store to register.
```java
  @Override
  public void onRxStoresRegister() {
    repositoriesStore = RepositoriesStore.get(SampleApp.get(this).getRxFlux().getDispatcher());
    repositoriesStore.register();
  }
```
How we create our store is up to us. In the example we get the instance of the store and we call the method from RxStore called register(). This will register our store into the dispatcher

_Note: is safe to call register several times, we will only register once._

**_onRxStoreChanged_** will be called every time a store post a RxStoreChange. 
```java
  @Override
  public void onRxStoreChanged(RxStoreChange change) {
    switch (change.getStoreId()) {
      case RepositoriesStore.ID:
        switch (change.getRxAction().getType()) {
          case Actions.GET_PUBLIC_REPOS:
            adapter.setRepos(repositoriesStore.getRepositories());
            break;
        }
        break;
    }
  }
```
RxStoreChange has a store identifier and a RxAction. With these two, the view can perform the desired logic. 

**_onRxError_** will be called when an Error is posted into the dispatcher. 
```java
  @Override
  public void onRxError(RxError error) {
    setLoadingFrame(false);
    Throwable throwable = error.getThrowable();
    if (throwable != null) {
      Snackbar.make(coordinatorLayout, "An error ocurred", Snackbar.LENGTH_INDEFINITE)
          .setAction("Retry",
              v -> SampleApp.get(this).getGitHubActionCreator().retry(error.getAction()))
          .show();
    } else {
      Toast.makeText(this, "Unknown error", Toast.LENGTH_LONG).show();
    }
  }
```
This method will allow us to react when we get an error. Notice that RxError contains the RxAction that was intended. Thus we can use it to retry or show proper information. 

Last two methods of RxViewDispatcher are used to register any other view that is not an activity (Fragments, CustomViews, etc)
```java

  @Override
  public void onRxViewRegistered() {
    // If there is any fragment that needs to register store changes we can do it here
  }

  @Override
  public void onRxViewUnRegistered() {
    // If there is any fragment that has registered for store changes we can unregister now
  }
```

### Under the hood
RxFlux will manage the application life-cycle to register and unregister the views in the correct place avoiding any memory leak. Also will be responsible to clean up any subscription if the app is destroyed.

For more information, take a look at RxFlux.class

***
Next [Using and understanding RxFlux class](https://github.com/skimarxall/RxFlux/wiki/RxFlux).