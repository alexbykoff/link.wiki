todo:

- **DONE** replace `Watchable.watchables` Array with Set
- **DONE** get rid of `eval()`, use new `.value()` method for render. Thus there will be no more need to keep `name` equal to variable name. Reflect this in error messages  
- change `subscribe()` logic. Add ability to name subscriptions and delete them by one.
- **DONE** simplify `link()` method . 
- add unit tests
- integrate CodeCov thru Travis-CI https://github.com/codecov/example-node
- **DONE** add end-user /dist folder with compiled code and extend readme
- self-closing tags?
- add an ability to _freeze_ value via cloning to prevent direct value change (arguable)