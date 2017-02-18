###To Do:
- add unit tests
- change `subscribe()` logic. Add ability to name subscriptions and delete them by one. Do it via storing named Map or object and remove by name?
- add an ability to _freeze_ value via cloning to prevent direct value change

###Done:

- replace `Watchable.watchables` Array with Set
- create `repeat` logic  
- remove `trackable` attribute. Track by Id. Rename method to `binds()`
- get rid of `eval()`, use new `.value()` method for render. Thus there will be no more need to keep `name` equal to variable name. Reflect this in error messages
- simplify `link()` method. **Just removed**
- add end-user /dist folder with compiled code and extend readme  
- integrate CodeCov thru Travis-CI https://github.com/codecov/example-node
- **rejected** self-closing tags?

***

