An attempt to describe the work necessary for Nameko to fulfil its full potential.

# Project website
_In progress_

# Migrate mailing list to Discourse
_In progress_

# Global config
_In progress_
https://github.com/nameko/nameko/pull/520

Allowing the config loaded from `config.yaml` to be available at the process level, outside the context of a running container, will give a lot more flexibility to Extension authors.

# Untangle QueueConsumer
_In progress_
https://github.com/nameko/nameko/pull/542

The QueueConsumer is a legacy of Nameko's history as an RPC library rather than a microservice framework. Removing it will allow us to separate a lot of concerns and make extensions more individually configurable.

# Separate Publish and Consume options

In https://github.com/nameko/nameko/pull/504 we started accepting expanding keyword arguments (`**kwargs`) in top-level extensions and passing them to Publishers. This is not the best behaviour for classes that may be used in inheritance chains since it absorbs all keyword arguments and prevents them from passing along the chain.

Additionally some Extensions should accept both publisher and consumer options (e.g. RPC proxy, which has a publisher and a reply listener consumer). We should accept simple dicts rather than expanding keyword arguments.

# Upgrade kombu / pyamqp

Possible interim step. We're tied to kombu 3.x and pyamqp 1.x. We can upgrade if we're willing to drop backwards compatibility for the older versions.

# Replace kombu with a pure AMQP library

Kombu doesn't support multiplexing channels across multiple connections, resulting in lots of connections open to RabbitMQ simultaneously. https://github.com/nameko/nameko/pull/542 introduces more individual consumers and therefore more connections.

# Remove global worker pool

It would be more preferable for each entrypoint to limit the number of concurrent workers it allows independently. Some entrypoints support this model already (c.f. AMQP `prefetch_count`) but then have to share the global worker pool, which can result in accepted requests that must then wait for a worker to be available.

# Refactor sub-extension management

We should delegate setup and stop of sub-extensions to the owning extensions rather than stopping/starting everything in parallel. This will make reasoning about when extensions start and stop easier.

Additionally, unlike sub-extensions don't need to be declared on the class of their owning extension. Owning extensions can just instantiate them normally, making it easier configure them with constructor-time arguments.

# Concurrency agnostic

I don't think theres an intrinsic reason why Nameko must use eventlet or even greenthreads. Workers are single-threaded and procedural by definition; DependencyProviders are required to maintain thread-safety already. It should be possible to abstract the concurrency primitives into something that may be provided by multiple different backends, e.g. eventlet, gevent or native threads.
