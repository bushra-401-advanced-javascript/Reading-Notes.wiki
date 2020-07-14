# Other ways to build and manage a Redux store

When using Redux, there is a lot of boilerplate code to be written, and every developer or company will have their own internal pattern for putting it all together, and for that reason, there are few projects that aim at unifying the community around some simple standard ways to build stores.

## Redux Toolkit

- a package for making stores, which was created by the creators of Redux (the Redux Team), and intended to be the standard way to write Redux logic
- specifies a few different means of building a reducer and action set that work well together and are easier to understand and integrate
- originally created to help address three common concerns about Redux:
  - the complexity of configuring a Redux store
  - the need to integrate and add other packages to make use of Redux
  - requiring too much boilerplate code to be written
- provides some tools that abstract over the setup process and handle the most common use cases
- include some useful utilities that simplify the user's application code

