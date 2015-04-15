<!-- ---------------------------------------------------------------------------
                Copyright Butterfly Energy Systems 2014-2015.
         Distributed under the Boost Software License, Version 1.0.
             (See accompanying file LICENSE_1_0.txt or copy at
                    http://www.boost.org/LICENSE_1_0.txt)
---------------------------------------------------------------------------- -->

Publishing Events
-----------------

The `publish` operation is used to publish events related to a topic. It takes a `Pub` object as a parameter, which contains the following information related to the publication:

- the topic URI to publish under,
- positional `Variant` arguments, if applicable,
- an `Object` containing keyword arguments, if applicable, and,
- an _Options_ dictionary for advanced WAMP features

```c++
boost::asio::spawn(iosvc, [&](boost::asio::yield_context yield)
{
    auto session = CoroSession<>::create(tcp);
    session->connect(yield);
    session->join("somerealm", yield);

    // Publish a publication with no arguments
    session->publish(Pub("topic"));

    // Publish a publication with two positional arguments
    session->publish(Pub("topic").withArgs({12, "foo"}), yield);

    // Publish a publication with a single keyword argument.
    // Also enable the `disclose_me` advanced feature.
    session->publish( Pub("topic").withKwargs({{"name", "John"}})
                                  .withDiscloseMe() );
});
```

The above uses a non-blocking publish, which enqueues the publication for transmission. If you need to obtain the publication ID of a published event, then you need to use the "blocking" version that takes a yield context:

```c++
PublicationId pid = session->publish(Pub("topic").withArgs({12, "foo"}),
                                     yield);
```

Event Slots
-----------

CppWamp allows you to register callback functions that will be executed whenever an event with a certain topic is received from a broker. Such callback functions are named _event slots_. Event slots can be any callable entity that can be stored into a [`std::function`][stdfunction]:
- free functions,
- member functions (via [`std::bind`][stdbind]),
- function objects,
- lambdas, etc.

[stdfunction]: http://en.cppreference.com/w/cpp/utility/functional/function
[stdbind]: http://en.cppreference.com/w/cpp/utility/functional/bind

Subscribing to Dynamically-Typed Events
---------------------------------------

`subscribe()` is used to register an event slot for a given topic. `subscribe` returns a reference-counting shared pointer to a `Subscription` object. When the shared pointer's reference count reaches zero, the subscription is automatically unsubscribed. This reference counting scheme is provided to help automate the lifetime management of event subscriptions using RAII techniques.

Note that subscriptions can be manually unsubscribed via `Subscription::unsubscribe`. Duplicate unsubscriptions are safely ignored by the library.

For some topics, it may not be possible to know the number and types of the arguments passed by the remote publisher. For these situations, the following form of the `subscribe` method is used:
```c++
Subscription::Ptr sub = subscribe(Topic("name"), slot, yield);
```
where:
- `Subscription::Ptr` is a shared pointer to a `Subscription` object, thereafter used to manage the subscription's lifetime
- `Topic` is an object containing the topic URI, plus other optional information related to advanced WAMP features
- _slot_ has the signature:
   ```c++
   void handler(wamp::Event)
   ```

Example:
```c++
void onSensorSampled(Event event)
{
    float value = 0;
    event.args().convertTo(value); // throws if conversion fails
    std::cout << "Sensor sample value: " << value << "\n";
}

// Within coroutine
auto sub = session->subscribe(
    Topic("sensor.").usingPrefixMatch(),
    &onSensorSampled,
    yield);
```

Subscribing to Statically-Typed Events
--------------------------------------

Certain event handlers may expect a fixed number of statically-typed arguments. For these situations, the following form of the `subscribe` method is used:
```c++
Subscription::Ptr sub =
    subscribe<StaticTypeList...>(Topic("name"), slot, yield);
```
where:
- `Subscription::Ptr` is a shared pointer to a `Subscription` object, thereafter used to manage the subscription's lifetime
- _StaticTypeList..._ is a parameter pack of static types
- `Topic` is an object containing the topic URI, plus other optional information related to advanced WAMP features
- _slot_ has the signature:
   ```c++
   void handler(wamp::Event, StaticTypeList...)
   ```

Example:
```c++
void onSensorSampled(Event event, float value)
{
    std::cout << "Sensor sample value: " << value << "\n";
}

// Within coroutine
auto sub = session->subscribe<float>("sensorSampled", &onSensorSampled, yield);
//                            ^^^^^
//                Note that this type matches the one in onSensorSampled
//                (after the Event parameter)
```


* * *

Next: [Asynchronous Client API](./Async-API)
