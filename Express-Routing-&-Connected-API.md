### [Express JS Doc on Routing](https://expressjs.com/en/guide/routing.html)
  * We did this already so it felt like a bit of review, no real notes here.



### [prettier page for same](https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4)
  * I forgot about params this syntax here 

```// route with parameters (http://localhost:8080/hello/:name)
router.get('/hello/:name', function(req, res) {
    res.send('hello ' + req.name + '!');
});
```

also this looks useful 
```
// route middleware to validate :name
router.param('name', function(req, res, next, name) {
    // do validation on name here
    // blah blah validation
    // log something so we know its working
    console.log('doing name validations on ' + name);

    // once validation is done save the new item in the req
    req.name = name;
    // go to the next thing
    next(); 
});
```