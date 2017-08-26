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


We don't want to up and run both auth and portfolio microservices, but we can use `FakeServer` instances instead.

```
                       ┌───────────────┐ POST /auth             ┌─────────────────────┐
                       |               | <--------------------> | FakeServer instance |
PATCH /portfolios/34   |               |              HTTP 200  └─────────────────────┘
---------------------> |  API-Gateway  |
             HTTP 204  |               | PATCH /portfolios/34   ┌─────────────────────┐           
                       |               | <--------------------> | FakeServer instance |
                       └───────────────┘              HTTP 204  └─────────────────────┘
```

Here is how it'll look in the code, using [pytest](https://github.com/pytest-dev/pytest) as a testing framework.

```python
# api_gateway_test.py
import json

import pytest
import requests
from py_fake_server import FakeServer

API_GATEWAY_BASE_URI = "http://localhost:8080"


@pytest.fixture(scope="session")
def auth_server():
    server = FakeServer(host="localhost", port=8081)
    server.start()
    yield server
    server.stop()


@pytest.fixture(scope="session")
def portfolio_server():
    server = FakeServer(host="localhost", port=8082)
    server.start()
    yield server
    server.stop()


@pytest.fixture(scope="function", autouse=True)
def servers_cleanup(auth_server, portfolio_server):
    auth_server.clear()
    portfolio_server.clear()
    yield
    auth_server.clear()
    portfolio_server.clear()


def test_patch_portfolio_description(auth_server: FakeServer, portfolio_server: FakeServer):
    auth_server.on_("post", "/auth"). \
        response(status=200, body=json.dumps({"user_id": "34"}), content_type="application/json")

    portfolio_server.on_("patch", "/portfolios/34"). \
        response(status=204)

    requests.patch(API_GATEWAY_BASE_URI + "/users/34/portfolio",
                   json={"description": "Brand new Description"},
                   cookies={"token": "auth-token-with-encrypted-user-id-34"})

    assert auth_server.was_requested("post", "/auth"). \
        exactly_once(). \
        for_the_first_time(). \
        with_cookies({"token": "auth-token-with-encrypted-user-id-34"}).check()

    assert portfolio_server.was_requested("patch", "/portfolios/34"). \
        exactly_once(). \
        for_the_first_time(). \
        with_query_params({"requested_user_id": "34"}). \
        with_json({"description": "Brand new Description"}). \
        with_content_type("application/json").check()
```

### Documentation
* [FakeServer setup by example](https://github.com/Telichkin/py_fake_server/wiki/FakeServer-setup-by-example)
* [FakeServer expectations by example](https://github.com/Telichkin/py_fake_server/wiki/FakeServer-expectations-by-example)
