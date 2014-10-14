# Overview of TeamSnap.js

## Callbacks and promises

TeamSnap.js asynchronous methods support both the Node.js callback style or the jQuery (and other) promises style of handling asynchronous methods.

### Callbacks

TeamSnap.js asynchronous methods all take `callback` as the last argument in regular Node.js style. This is a callback function with the signature `function (err, result) { ... }` which will be called when the operation is complete.

```javascript
teamsnap.loadTeams(function(err, teams) {
  if (err) console.error(err);
  else console.log(teams);
});
```

### Promises

In addition to accepting a `callback` argument, asynchronous methods also return a promise in order for your code to use promises instead of callbacks. A promise is an object with methods on it that allow you to respond to certain outcomes of the code. For mor information about promises in general, see http://davidwalsh.name/write-javascript-promises and http://www.mattgreer.org/articles/promises-in-wicked-detail/. Once nice thing about promises is they can be chained, and the results of previous handlers are passed on to the next handlers. And if a handler returns another promise, this "pauses" the chain until it is finished, allowing for much more readable chains of asynchronous actions.

```javascript
teamsnap.loadTeams().then(function(teams) {
  console.log(teams);
}, function(err) {
  console.error(err);
});

// chained example
function loadTeamMembers(team) {
  return teamsnap.loadMembers(team.id).then(function(members) {
    team.members = members;
    return team;
  }
}

teamsnap.loadTeam(1234).then(loadTeamMembers).then(displayTeam).fail(showError);
```

## Collections and Items
## Links, Commands, and Queries
## Load, create, save, and delete