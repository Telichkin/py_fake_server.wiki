**py_fake_server** is a small Python library that gives you an opportunity to create high-level tests (functional tests) for your services/microservices without necessity to connect to real external http-services. It provides declarative API both for server creation and for checking expectation. 

The one of the best example to show necessary and simplicity of this library is testing the API-Gateway service in isolation. Imagine, that our API-Gateway should check a user authentication in an auth microservice before update the user information in a portfolio microservice. 
```
                       ┌───────────────┐ POST /auth             ┌───────────────────┐
                       |               | <--------------------> | auth microservice |
PATCH /portfolios/34   |               |              HTTP 200  └───────────────────┘
---------------------> |  API-Gateway  |
             HTTP 204  |               | PATCH /portfolios/34   ┌────────────────────────┐           
                       |               | <--------------------> | portfolio microservice |
                       └───────────────┘              HTTP 204  └────────────────────────┘
```


We don't want to up and run both auth and portfolio microservices, but we can use py_fake_servers instead.

```
                       ┌───────────────┐ POST /auth             ┌─────────────────────┐
                       |               | <--------------------> | FakeServer instance |
PATCH /portfolios/34   |               |              HTTP 200  └─────────────────────┘
---------------------> |  API-Gateway  |
             HTTP 204  |               | PATCH /portfolios/34   ┌─────────────────────┐           
                       |               | <--------------------> | FakeServer instance |
                       └───────────────┘              HTTP 204  └─────────────────────┘
```

### Documentation
* [FakeServer setup by example](https://github.com/Telichkin/py_fake_server/wiki/FakeServer-setup-by-example)
* [FakeServer expectations by example](https://github.com/Telichkin/py_fake_server/wiki/FakeServer-expectations-by-example)
