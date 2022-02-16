Testing is covered from two perspectives: Engine developer and Engine user.

# For Engine developer

Developing Engine comes down to extending API objects and implementing some custom functionaity over them. It's not that important to test exact implementation, instead general API object integration tests should be run against any implementation. This is how we can grant that Engine will work smoothly.

Also, some Users can replace Engine parts with custom implementations, this is why testing tools for built-in API objects should be provided with Engine.

# For User

From User perspective testing in most cases comes down to unit testing Rules. This can be done simply because Rules are pure functions. You just need to provide them some mock world state and check the result.

It's also possible to do E2E testing by running Engine simulation and creating different Events on Client-side.

# Testing levels

## Unit testing

Engine provides mock API objects for user to do unit testing. Built-in API object implementations are tested by built-in Unit tests. If user do their custom implementation, they need to do Unit testing on their own.

Unit tests test public methods of API object implementation.
Unit tests can be writen to test custom Rules.

## Integration testing

Engine provides suits that take configured API object to test. Object configuration is done by user.

Integration testing tests public methods of API object in integration with other API objects.

### E2E tests

Engine provides suits for E2E testing, they take complitely configured Engine Client and Server instances.

E2E tests test Engine instance by inputing and reading output through Display layer.