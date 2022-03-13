## Testing Tools

Testing is implemented as part of ApiTools. It's based on Jest testing framework.
Testing tools are provided as part of Engine and can be used with as common Jest tests from `*.test.ts` files. 

For every (in future) Api class there is Tools namespace which contains `runTests()` function. This function runs test suite that can be used both for built-in and custom Api implementations. 

Every ApiTools have their own signature depending on needs of a class, but usually it's description that you want to see as suite tag in report plus initializer for all needed entities. Initializer is called to construct tested entity and can return any implementation that follows Api.