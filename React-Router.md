### Installation

To install React Roter use:
```
npm install react-router-dom
```
___

### Guide

#### Basic Routing

- When you click `<Link>` the router renders the matching `<Route>`.
```js
<ul>
  <li><Link to="/">Home</Link></li>
  <li><Link to="/counter">Counter</Link></li>
  <li><Link to="/role-list">Role List</Link></li>
</ul>
```
- A `<Switch>` looks through its children `<Route>`s and renders the first one that matches the current URL.
```js
<Switch>
  <Route exact path="/" render={() => (<h1>Welcome to the WHAT project!</h1>)} />
  <Route exact path="/counter" component={Counter} />
  <Route exact path="/role-list" component={RoleList} />
  <Route path="/role-list/:role" component={Role} />
  <Route render={() => <h2>Page Not Found</h2>} />
</Switch>
```

#### Hooks

There are few hooks that let you access the state of the router and perform navigation from inside your components:
- useRouteMatch
- useParams
- useHistory

##### useRouteMatch

useRouteMatch hook attempts to match the current URL

```js
const RoleList = () => {
  const { url } = useRouteMatch();
  return (
    <div>
      <ul>
        <li><Link to={`${url}/secretary`}>Secretary</Link></li>
        <li><Link to={`${url}/mentor`}>Mentor</Link></li>
        <li><Link to={`${url}/student`}>Student</Link></li>
      </ul>
    </div>
  );
};
```

##### useParams

useParams returns an object of URL parameters. Use it to access match.params of the current <Route>.

```js
const Role = () => {

  const { role } = useParams();
  
  return (
    <div>
      <h3>{role}</h3>            
    </div>
  );
};
```

##### useHistory

useHistory hook gives you access to the history instance that you may use to navigate.

```js
const Role = () => {
  const history = useHistory();
  
  return (
    <div>                
      <button type="button" onClick={() => (history.push('/counter'))}>Counter</button>
      <button type="button" onClick={history.goBack}>Go Back</button>
    </div>
  );
};
```
___

### Useful links
- More information and examples you can find ___[hire](https://reactrouter.com/web/guides/quick-start)___
- Information about future of React Router v6 you can find ___[hire](https://reacttraining.com/blog/react-router-v6-pre/)___