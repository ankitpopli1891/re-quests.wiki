# Why react-requests ?

First we need to get a little [intro][1] as to why [redux-thunk] exists, and the [problems] associated with it.

> Redux Thunk [middleware] allows you to write action creators that 
> return a function instead of an action. The thunk can be used to 
> delay the dispatch of an action, or to dispatch only 
> if a certain condition is met. 
> The inner function receives the store methods `dispatch` and 
> `getState` as parameters.

Since, now we are on the same page let's dive in. 

After using [redux-thunk], a usual action creator looks like:

```js
function fetchData () {
    return (dispatch) => {
        dispatch(fetchDataStart(api));
        fetch(`https://my-awesome-service.com/r/${api}.json`)
            .then(response => response.json())
            .then(json => dispatch(dataFetchedSucceeded(api, json)))
            .catch(err => dispatch(dataFetchedFailed(err)))      
    }
}
```

Notice the dispatched actions `fetchDataStart` & `dataFetchedFailed`. Do we need these? 
All we do using these dispatched actions is update some part of the UI that may indicates a loading state.
This may not be the case [redux-thunk] is best suited for. 

> Disclaimer: By this we don't claim to be a replacement for [redux-thunk]. 
> This is just a complementary library that might solve yet another problem.

Also, the state of the component like `isLoading` should be local, but here we get that through 
the application state, which does not feel like a clean approach though that works fine.

Now since the problem seems to be well understood, let's have a look at the example here.

```jsx
<Request
    url='https://my-awesome-doma.in/me'
    onSuccess={this.myAwesomeResponseHandler}
    renderOnStart={() => {
        return (
            <MyAwesomeSpinner />
        )
    }}
    renderOnSuccess={() => {
        return (
            <MyAwesomeContent />
        )
    }}
    renderOnError={() => {
        return (
            <MyAwesomeErrorMessage />
        )
    }}
/>
```

We just need a single action to store the __fetchedData__, 
all the async lifting is done by the [Request] component, which also maintains the local state, 
and notifies us about the state changes.

```js
// myAwesomeResponseHandler looks like

myAwesomeResponseHandler = (response) => {
    this.props.dispatch(dataFetchedSucceeded(response))
}
```

This helped us reduce the no of actions being dispatched that only changed the local state of the component.



[1]: https://stackoverflow.com/questions/35411423/how-to-dispatch-a-redux-action-with-a-timeout/35415559#35415559
[redux-thunk]: https://github.com/gaearon/redux-thunk
[middleware]: https://github.com/reactjs/redux/blob/master/docs/advanced/Middleware.md
[problems]: https://twitter.com/dan_abramov/status/800310164792414208
[Request]: https://github.com/ankitpopli1891/react-requests/blob/master/src/index.js#L6
