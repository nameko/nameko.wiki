## Can I access a DependencyProvider from within another DependencyProvider?

If you have two dependencies that you want to use together (e.g. RabbitMQ and a database) you have two good options:

1. Glue them together using a service method. This is the "obvious" way but will feel wrong if you want to have the interaction abstracted away and not cluttering up your service.
2. Make a combined DependencyProvider that talks to both dependencies. This will nicely abstract them away behind a single interface.

A third option is to use a 'contract" of sorts between DPs. All bound Extensions have access to the others via the service container. so you can access another DP by name if it exists. This couples the extensions together though so is not my preference.

The downside of the "combined" DP is that you may end up with duplicate resources. For example, your combined DP with an RPC proxy may be used in a service that also declares an RPC proxy. This may feel slightly wasteful but I generally prefer it for the cleaner interface that it gives you. Decent chunks of the "duplicate" resources are often shared at the process level anyway, so it's not as wasteful as it may feel. For example, Kombu uses a process level connection pool; even if you have duplicate message publishers, ultimately they won't be using many more underlying connections, which are the expensive bit.

I guess the use-case here is a DependencyProvider that configures itself using settings fetched over RPC? In this case, I would definitely recommend an embedded RPC proxy -- the reason is that you really want this setup to happen "out of band". The initial setup would need to happen during container setup, at which time the other extensions may not be ready to use.

## Why nameko did not use something like JSON RPC for serialization?

The main reason is that Nameko started out as a compatibility library for Openstack's Nova RPC protocol.

Nameko has evolved into a framework now though, and you can [write your own extensions](http://nameko.readthedocs.io/en/stable/writing_extensions.html#writing-entrypoints). It would not be much code to add a set of extensions that did JSON-RPC if that's what you need.

The "built-in" extensions like AMQP-RPC are included in the main library because they're battle-tested and most historical Nameko installations use them.



## How does RPC routing works?

The routing is as follows:
```
MESSAGE          ROUTING KEY        EXCHANGE     BINDING                  QUEUE                             CONSUMERS


                                   nameko-rpc                                                            +----------------+
                                     +---+                   +-----------------------------+      +------>service instance|
  +-+                                |X X|                   |                             |      |      +----------------+
  |X| +----------------------------> | X +-------------------> {service-name}              +------+
  +-+  {service-name}.{method-name}  |X X|  {service-name}.* |                             |      |      +----------------+
                                     +---+                   +-----------------------------+      +------>service instance|
                                                                                                         +----------------+
```

In words:

* Messages are published to the nameko-rpc exchange... 
* With a routing key describing the target service and method name
* One queue per service is bound to the (topic) RPC exchange with a wildcard binding matching the service name and any method name
* All request messages for a target service will be deposited into the queue for that service
* Finally, all instances of the target service consume from the service queue. Messages are consumed in a round-robin.

## Using a custom serializer

To write your own serializer, you can start by implementing the encoding/decoding logic:

`custom_serializer.py`:

```python
import json
from kombu.serialization import register
from nameko.rpc import rpc

def encode(value):
    value = json.dumps(value)
    return value.upper()

def decode(value):
    value = value.lower()
    return json.loads(value)

register("upperjson", encode, decode, "application/x-upper-json", "utf-8")
```

Then in your configuration:

`config.yaml`

```yaml
serializer: 'upperjson'
```


## How do you recommend doing monitoring?


Nameko doesn't dictate any particular tool. At onefinestay we log exceptions to sentry, timing stats to graphite and entrypoint invocation (service and method name, arguments, call stack, success/error status, result bytes, response time etc.) to elasticsearch/logstash. This is a really powerful setup for debugging across multiple services.

Each of these loggers is service dependency, and we intend to open source all of them as [community extensions](http://nameko.readthedocs.org/en/latest/community_extensions.html).