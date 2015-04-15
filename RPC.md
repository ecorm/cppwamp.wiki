<!-- ---------------------------------------------------------------------------
                Copyright Butterfly Energy Systems 2014-2015.
         Distributed under the Boost Software License, Version 1.0.
             (See accompanying file LICENSE_1_0.txt or copy at
                    http://www.boost.org/LICENSE_1_0.txt)
---------------------------------------------------------------------------- -->

Calling RPCs
------------

The `call` operation is used to call remote procedures. It takes an `Rpc` object as a parameter, which contains the following information related to the call:

- the procedure URI to call,
- positional `Variant` arguments, if applicable,
- an `Object` containing keyword arguments, if applicable, and,
- an _Options_ dictionary for advanced WAMP features

`call` returns a `Result` object, which contains the result payload and other details returned by the callee.

```c++
boost::asio::spawn(iosvc, [&](boost::asio::yield_context yield)
{
    auto session = CoroSession<>::create({tcpJson, tcpPack});
    session->connect(yield);
    session->join("somerealm", yield);

    // Call a remote procedure that takes no arguments
    Result result = session->call(Rpc("getElapsed"), yield);
    int elapsed = 0;
    result.convertTo(elapsed); // Will throw error::Conversion if conversion fails
    std::cout << "The elapsed number of seconds is " << elapsed << "\n";

    // Call a remote procedure that takes two positional arguments
    auto sum = session->call(Rpc("add").withArgs({12, 34}), yield);
    std::cout << "12 + 34 is " << sum[0] << "\n";

    // Call a remote procedure that takes a single keyword argument and does
    // not return any result. Also enable the `disclose_me` advanced feature.
    session->call( Rpc("setProperties").withKwargs({{"name", "John"}})
                                       .withDiscloseMe(),
                   yield );
});
```

Call Slots
----------

CppWamp allows you to register callback functions that will be executed whenever a procedure with a certain name is invoked remotely by a dealer. Such callback functions are named _call slots_. Call slots can be any callable entity that can be stored into a [`std::function`][stdfunction]:
- free functions,
- member functions (via [`std::bind`][stdbind]),
- function objects,
- lambdas, etc.

[stdfunction]: http://en.cppreference.com/w/cpp/utility/functional/function
[stdbind]: http://en.cppreference.com/w/cpp/utility/functional/bind

Registering Dynamically-Typed Procedures
----------------------------------------

`enroll()` is used to register a remote procedure call slot. `enroll` returns a reference-counting shared pointer to a `Registration` object. When the shared pointer's reference count reaches zero, the RPC is automatically unregistered. This reference counting scheme is provided to help automate the lifetime management of RPC
registrations using RAII techniques.

Note that RPCs can also be manually unregistered via `Registration::unregister`. Duplicate unregistrations are safely ignored by the library.

For some remote procedures, it may not be possible to know the number and types of the arguments passed in by the remote callee. For these situations, the following form of the `enroll` method is used:
```c++
Registration::Ptr reg = session->enroll(Procedure("name"), slot, yield);
```
where:
- `Registration::Ptr` is a shared pointer to a `Registration` object, thereafter used to manage the registration's lifetime
- `Procedure` is an object containing the procedure URI, plus other optional information related to advanced WAMP features
- _slot_ has the signature:
   ```c++
   void procedure(wamp::Invocation)
   ```

Example:
```c++
void addToCart(Invocation inv)
{
    std::string item;
    int cost;
    inv.args().convertTo(item, cost); // throws if conversions fail
    // Process invocation...
    inv.yield(); // Send an empty result back to caller
}

// Within coroutine
auto reg = session->enroll(
    Procedure("addToCart").withDiscloseCaller(),
    &addToCart,
    yield);
```

Registering Statically-Typed Procedures
---------------------------------------

Certain remote procedures may expect a fixed number of statically-typed arguments. For these situations, the templated overload of `enroll` method is used:
```c++
Registration::Ptr reg = session->enroll<StaticTypeList...>(Procedure("name"), slot, yield);
```
where:
- `Registration::Ptr` is a shared pointer to a `Registration` object, thereafter used to manage the registration's lifetime
- _StaticTypeList..._ is a parameter pack of static types
- `Procedure` is an object containing the procedure URI, plus other optional information related to advanced WAMP features
- _slot_ has the signature:
   ```c++
   void procedure(wamp::Invocation, StaticTypeList...)
   ```

Example:
```c++
void sum(Invocation inv, float x, float y)
{
    float answer = x + y;
    inv.yield(Result({answer})); // Send result back to caller
}

// Within coroutine
session->enroll<float, float>("sum", &sum, yield);
//              ^^^^^^^^^^^^
//              Note that these types match the ones in the `sum` signature
//              (after the Invocation parameter).
```

Returning an ERROR Response to a Callee
---------------------------------------
An `Error` object can be passed to `Invocation::yield`, which sends an `ERROR` response back to the callee. This would be used, for example, when invalid arguments are passed to a dynamically-typed remote procedure:

```c++
void addToCart(Invocation inv)
{
    std::string item;
    int cost = 0;
    try
    {
        inv.args().convertTo(item, cost);
    }
    catch (const error::Conversion& e)
    {
        // Send an ERROR back to caller
        inv.yield( Error("wamp.error.invalid_argument")
                   .withArgs({"expected [String, Int] arguments"}) );
    }

    // Process invocation...

    inv.yield( Result().withArgs({total}) ); // Send result back to caller
}
```

* * *

Next: [Publish/Subscribe](./Pub-Sub)
