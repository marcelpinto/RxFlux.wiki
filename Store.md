## Setup

First step is to define what the store wants to make public. Create a new interface.
```java
public interface RepositoriesStoreInterface {

  ArrayList<GitHubRepo> getRepositories();

}
```
Now create a Store that extends RxStore 
```java
public class RepositoriesStore extends RxStore implements RepositoriesStoreInterface {
    ...
}
```
RxStore is an abstract class that will handle the subscription with the dispatcher in order to receive the actions. To retrive this actions we need to implement the _**onRxAction**_
```java
public class RepositoriesStore extends RxStore implements RepositoriesStoreInterface {

  public RepositoriesStore(Dispatcher dispatcher) {
    super(dispatcher);
  }

  @Override
  public void onRxAction(RxAction action) {

  }
}
```
The constructor needs the _**Dispatcher**_ as a parameter in order to subscribe to it. The _**onRxAction**_ method will get all the action dispatched by the Dispatcher. In order to filter them the best way is using a switch clause.
```java
  @Override
  public void onRxAction(RxAction action) {
    switch (action.getType()) {
      case Actions.GET_PUBLIC_REPOS:
        this.gitHubRepos = action.get(Keys.PUBLIC_REPOS);
        break;
      default: // IMPORTANT if we don't modify the store just ignore
        return;
    }
    postChange(new RxStoreChange(ID, action));
  }
```
We listen to the type of actions that this store cares. Then we retrieve the data from the action, we apply the desired logic and we post a store change so the Views get notified.

Last step is to implement the public interface.
```java
  @Override
  public ArrayList<GitHubRepo> getRepositories() {
    return gitHubRepos == null ? new ArrayList<GitHubRepo>() : gitHubRepos;
  }
```
The view can request to the store all the time the desired data using this interface.

***
Next [Setup View](https://github.com/skimarxall/RxFlux/wiki/View)