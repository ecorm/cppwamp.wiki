<!-- ---------------------------------------------------------------------------
                Copyright Butterfly Energy Systems 2014-2015.
         Distributed under the Boost Software License, Version 1.0.
             (See accompanying file LICENSE_1_0.txt or copy at
                    http://www.boost.org/LICENSE_1_0.txt)
---------------------------------------------------------------------------- -->

This page describes how error handling is done using the coroutine-based API.

Exceptions
----------

Whenever a `CoroSession` operation fails, it throws an `error::Failure` exception. `error::Failure` derives from [`std::system_error`][system_error]. `error::Failure` therefore contains a [`std::error_code`][error_code] that represents the cause of the error.

[system_error]: http://en.cppreference.com/w/cpp/error/system_error
[error_code]: http://en.cppreference.com/w/cpp/error/error_code

```c++
IoService iosvc;
auto tcp = TcpConnector::create<Json>(iosvc, {"localhost", 8001});

boost::asio::spawn(iosvc, [&](boost::asio::yield_context yield)
{
    auto session = CoroSession<>::create(iosvc, tcp);
    try
    {
        session->connect(yield);
        session->join("somerealm", yield);
        // etc.
    }
    catch (const error::Failure& e)
    {
        // Print a message describing the error
        std::cerr << e.what() << "\n";

        // Obtain the std::error_code associated with the exception
        auto ec = e.code();
        if (ec == SessionErrc::noSuchRealm)
            std::cerr << "The realm doesn't exist\n";
        else
            std::cerr << "Unexpected error: " << ec << "\n";
    }
});

iosvc.run();

```

Error Codes
-----------

An error code can either belong to [`std::generic_category`][generic_category], or to one of the error categories defined by the library in `<cppwamp/error.hpp>`:

Error category            | Values                | Used for reporting
------------------------- | ----------------------| ------------------
`wamp::SessionCategory`   | `wamp::SessionErrc`   | WAMP session errors
`wamp::ProtocolCategory`  | `wamp::ProtocolErrc`  | invalid WAMP messages
`wamp::TransportCategory` | `wamp::TransportErrc` | general transport layer errors
`wamp::RawsockCategory`   | `wamp::RawsockErrc`   | raw socket transport errors
`std::generic_category`   | `std::errc`           | OS-level socket errors

[generic_category]: http://en.cppreference.com/w/cpp/error/generic_category

Passing an Error Code Pointer
-----------------------------

If you prefer that operations return error codes instead of throwing exceptions, you may pass a `std::error_code` pointer as the last argument in `CoroSession` member functions. If a runtime error occurs, `CoroSession` will set the pointed-to error code, instead of throwing an `error::Failure exception`.

```c++
boost::asio::spawn(iosvc, [&](boost::asio::yield_context yield)
{
    auto session = CoroSession<>::create(iosvc, tcp);
    std::error_code ec;
    session->connect(yield, &ec);
    if (ec)
    {
        std::cerr << "Error: " << ec << "\n";
    }
    // etc.
});

```

Note that `CoroSession` will always throw `error::Logic` exceptions whenever preconditions are not met, whether or not a `std::error_code` pointer was passed in. Preconditions for API functions are listed in the [reference documentation](http://ecorm.github.io/cppwamp/doc/index.html).

* * *

Next: [Remote Procedure Calls](./RPC)
