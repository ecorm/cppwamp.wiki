<!-- ---------------------------------------------------------------------------
                Copyright Butterfly Energy Systems 2014-2015.
         Distributed under the Boost Software License, Version 1.0.
             (See accompanying file LICENSE_1_0.txt or copy at
                    http://www.boost.org/LICENSE_1_0.txt)
---------------------------------------------------------------------------- -->

`Connector` is the abstract base class for objects that can establish client transport endpoints.

The library currently supports two types of connectors:

Connector factory                          | Declared in         | For Transport
------------------------------------------ | ------------------- | -----------
`connector<TCodec>(AsioService&, TcpHost)` | `<cppwamp/tcp.hpp>` | TCP raw socket
`connector<TCodec>(AsioService&, UdsPath)` | `<cppwamp/uds.hpp>` | Unix domain socket

The above connectors support raw socket handshaking, introduced in [version e2c4e57][e2c4e57] of the advanced WAMP specification.

[e2c4e57]: https://github.com/tavendo/WAMP/commit/e2c4e5775d89fa6d991eb2e138e2f42ca2469fa8

For WAMP routers that do not yet support handshaking, alternate connectors are available:

Connector factory                                | Declared in         | For Transport
------------------------------------------------ | ------------------- | -----------
`legacyConnector<TCodec>(AsioService&, TcpHost)` | `<cppwamp/tcp.hpp>` | Legacy TCP raw socket
`legacyConnector<TCodec>(AsioService&, UdsPath)` | `<cppwamp/uds.hpp>` | Legacy Unix domain socket

When creating a connector, you must specify which codec class (aka serializer) to use for encoding WAMP messages. The following codecs are currently supported:

Codec   | Codec class     | Declared in
------- | --------------- | -----------
JSON    | `wamp::Json`    | `<cppwamp/json.hpp>`
Msgpack | `wamp::Msgpack` | `<cppwamp/msgpack.hpp>`

Connectors are created on the heap using the `wamp::connector` factory function, as shown in the examples below. `wamp::connector` returns a `std::shared_ptr` to the newly created `Connector`.

After you have created one or more connectors, you pass them to the session API. The session object will then use these connectors while establishing a transport connection to the router.

Creating a TCP Raw Socket Connector with the Json codec
-------------------------------------------------------

```c++
#include <cppwamp/session.hpp>
#include <cppwamp/json.hpp>
#include <cppwamp/tcp.hpp>
using namespace wamp;

AsioService iosvc;   // AsioService is an alias to boost::asio::io_service
auto tcp = connector<Json>(
    iosvc,           // The I/O service to use for asynchronous operations
    TcpHost(
        "127.0.0.1", // Host address
         8001        // Port number (could also be a service name string)
     )
);

// Create a `Session` object which shall later use the above connector when
// establishing a transport connection.
auto session = Session::create(tcp);
```

Creating a Unix Domain Socket Connector with the Msgpack codec
--------------------------------------------------------------

```c++
#include <cppwamp/session.hpp>
#include <cppwamp/msgpack.hpp>
#include <cppwamp/uds.hpp>
using namespace wamp;

AsioService iosvc;         // AsioService is an alias to boost::asio::io_service
auto uds = connector<Msgpack>(
    iosvc,                 // The I/O service to use for asynchronous operations
    UdsPath("path/to/uds") // Path name of the Unix domain socket
);

// Create a `Session` object which shall later use the above connector when
// establishing a transport connection.
auto session = Session::create(uds);
```

Specifying Extra Socket Options
-------------------------------

The `TcpHost` object allows you to specify extra socket options. See the reference documentation for more details. Please note that `TcpHost` inherits options from `IpOptions` and `RawsockOptions`.

Likewise, the `UdsPath` object also allows you to specify extra socket options.

This snippet below shows how to create a TCP connector with a specified maximum incoming message length, as well as with Nagle's algorithm disabled:

```c++
auto tcp = connector<Json>(
    iosvc,
    TcpHost("127.0.0.1", 8001)
        .withMaxRxLength(RawsockMaxLength::MB_1)
        .withNoDelay()
);
```

Combining Connectors
--------------------

More than one `Connector` can be passed to a session object. In such cases, the session will successively attempt to establish a transport connection with each of the connectors until one succeeds. This allows you to specify "fallback" transports if the primary one fails to establish.

To achieve this, you must pass a `std::vector` of `Connector` shared pointers while creating session objects. The following example uses two `TcpConnector` objects, each specifying a different serializer:
```c++
#include <cppwamp/session.hpp>
#include <cppwamp/json.hpp>
#include <cppwamp/msgpack.hpp>
#include <cppwamp/tcp.hpp>
using namespace wamp;

AsioService iosvc;
auto tcpJson = connector<Json>(iosvc, TcpHost("localhost", 8001));
auto tcpPack = connector<Msgpack>(iosvc, TcpHost("localhost", 8001));

// Create a `Session` object which shall later use both of the above
// connectors (in succession) when establishing a transport connection.
auto session = Session::create({tcpJson, tcpPack});
```

* * *

Next: [Session Management using Coroutines](./Sessions)
