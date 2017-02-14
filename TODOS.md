###To Do:
- add unit tests
- change `subscribe()` logic. Add ability to name subscriptions and delete them by one.
- remove `trackable` attribute. Track by Id. Rename method to `binds()`
- add an ability to _freeze_ value via cloning to prevent direct value change

###Done:

- **DONE** replace `Watchable.watchables` Array with Set
- **DONE** get rid of `eval()`, use new `.value()` method for render. Thus there will be no more need to keep `name` equal to variable name. Reflect this in error messages
- **DONE** simplify `link()` method
- **DONE** add end-user /dist folder with compiled code and extend readme  
- **DONE** integrate CodeCov thru Travis-CI https://github.com/codecov/example-node
- **REJECTED** self-closing tags?

***

