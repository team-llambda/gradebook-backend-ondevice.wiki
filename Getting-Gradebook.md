The API Wrapper is `PXPWebServices`. It may serve as a pseudo-session.

## Initializing a session
```js
const session = PXPWebServices("USER_ID", "PASSWORD", "BASE_URL")
```

## Getting the Gradebook
```js
session.getGradebook().then(gradebook => {
   window.gradebook = gradebook
}).catch(error => {
   console.error(error)
})
```
In the example above, you can access the `Gradebook` instance either in the Promise callback, or store it somewhere else (in this case, `window.gradebook`).