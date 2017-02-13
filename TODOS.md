todo:

- replace `Watchable.watchables` Array with Set
- get rid of `eval()`, use new `.value()` method for render. Thus there will be no more need to keep `name` equal to variable name. Reflect this in error messages
- change `subscribe()` logic. Add ability to name subscriptions and delete them by one.
- simplify `link()` method