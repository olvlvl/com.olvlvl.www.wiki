# The command dispatcher pattern

The command dispatcher pattern serves to decouple the implementation of a command from its commander. The commander doesn't need to know how the execution of the command is implemented, only that the command exists.

This pattern is particularly helpful to remove input concerns from the application business. Whether the input is an HTTP request, a console command, or a message from a queue, they are all mapped to the same command, which is executed in the exact same way.

Decoupling the command from its execution makes it easy to replace or refactor the implementation, without impacting the commander. Also, because the implementation is isolated we can instantiate commands with whatever parameters and confirm results.

This pattern is also a perfect fit for [domain-driven design][] because commands express domain problems, and their implementation can be neatly distributed across the various layers.

Finally, because it provides a unique location to execute commands, it makes it easy to implement caching and event sourcing. The dispatcher can also be decorated with _before_ and _after_ events for event more capable implementations.


## Concepts

Three terms always associated with the command dispatcher pattern are _command_, _dispatcher_, and _handler_. The _command_ is a simple [DTO][], usually devoid of behavior, that carries the command parameters. The _dispatcher_ matches the _command_ with the _handler_, usually using the identity of the command, its class name for example. Finally, the _handler_ receives the command as parameter and takes care of its execution.


## Disambiguation

Although similar, because the command encapsulates all the information needed to perform an action, the command dispatcher pattern is different from the [command pattern][], for which the _command_ object knows about the _receiver_.

Although complementary, the command dispatcher pattern is also different from the [command query responsibility segregation pattern][], which idea is to use different models to read and write information.

Finally, the pattern differs from the [event dispatcher pattern][], which has many handlers, where the command dispatcher pattern matches a command with a single handler.


## Example implementation

The following code samples demonstrate how the basic idea of the command dispatcher pattern could be implemented in PHP.

The dispatcher uses a handler resolver that given a command resolves the handler to use. The handler resolver usually uses a [dependency injection][] container to instantiate the handler.

```php
class Dispatcher {
    private $handlerResolver;
    public function __constructor(array $handlerResolver) {
        $this->handlerResolver = $handlerResolver;
    }
    public function dispatch(object $command) {
        $handler = $this->handlerResolver->resolve($command);
        return $handler($command);
    }
}
```

The following command can be used to create a recipe, it contains the identifier of the recipe to create and its initial payload.

```php
final class CreateRecipe {
    public $id;
    public $payload;
    public function __construct(string $id, array $payload) {
        $this->id = $id;
        $this->payload = $payload;
    }
}
```

The following handler handles the `CreateRecipe` command. It's a good idea to have the handler named after the command so it's easy to make the connection. The example code is quite shallow, but it's easy to imagine a form of validation for the payload and the use of a repository to persist the recipe.

```php
final class CreateRecipeHandler {
    // …
    public function __invoke(CreateRecipe $command) {
        // …
    }
}
```


## The life of a command

The life of a command could be summarised as follows:

1. The application receives an input
2. A command is instantiated using information from that input
3. The command is passed to a dispatcher
4. The dispatcher finds the handler for that command
5. The command is passed to the handler 
6. The handler executes that command
7. A result is returned (depending on the strictness of the implementation)


## Testing

Because when using the command dispatcher pattern the input is decoupled from the execution, it's easy to test the implementation in isolation, without having to deal with the particular logic of a controller/console/consumer. Also, because it's very easy to instantiate a command, many cases can be checked to fully cover the implementation.

Handlers are usually quite small, and rely on multiple services for their execution. Often, these services are mocked to handle different cases.

The following example demonstrates how to test a `DeleteRecipeHandler`:

```php
final class DeleteRecipeHandler {
    private $repository;
    public function __construct(RecipeRepository $repository) {
        $this->repository = $repository;
    }
    public function __invoke(DeleteRecipe $command): void {
        $this->repository->delete($command->id);
    }
}
```
```php
class DeleteRecipeHandlerTest extends TestCase {
    public function testHandler() {
        $command = new DeleteRecipe($id = uniqid());
        $repository = $this->prophesize(RecipeRepository::class);
        $repository->delete($id)->shouldBeCalled();
        $handler = new DeleteEntityHandler($repository->reveal());
        $handler($command);
    }
}
```

Once all the corner cases of the handler are tested, the integration test can simply check that executing a command yields the expected result.

The following example demonstrates how a command is used 

```php
class RecipeIntegrationTest extends TestCase {
    // ...
    public function testDelete() {
        $id = $this->fixtures['recipe']->getId();
        $command = new DeleteRecipe($id);
        $this->dispatchCommand($command);
        $this-assertFalse($this->repository->exists($id));
    }
}
```

## The Command Dispatcher pattern and DDD

The command dispatcher pattern is a perfect fit for [domain-driven design][] because commands express domain problems such as "create a recipe", "rename a recipe", "publish a recipe".

Commands are defined in the application layer, handlers in the domain layer, the services they use in the infrastructure layer, and input/output adaptors are defined in the presentation layer.

The following classes could be used to create a recipe:

- `Application\Command\CreateRecipe`
- `Application\Domain\Recipe\Handler\CreateRecipeHandler`
- `Application\Domain\Recipe\RecipeRepository` (interface)
- `Application\Infrastructure\Persistance\Repository\RecipeRepository` (implementation)
- `Presentation\HTTP\Action\CreateRecipeAction`


## Advanced usage of the Command Dispatcher pattern

### Implementing CQS
Because the core idea of the command dispatcher pattern is foremost execution decoupling, the same idea can be used to implement a query dispatcher. Having different dispatchers for queries and commands allows for specific logic to be implemented, like caching for instance.

### Implementing caching
With a query dispatcher—variant of the command dispatcher—firing events before and after the query dispatching, and because a command (or query) has all the information required to perform a query, it's very simple to implement a caching layer. The _before_ event can be used to provide a cached response, while the _after_ event can be used to refresh the cache. Finally, the _command_ can be used as cache key.

### Implementing event sourcing
[Event sourcing][] ensures that all changes to application state are stored as a sequence of events. Not just can we query these events, we can also use the event log to reconstruct past states, and as a foundation to automatically adjust the state to cope with retroactive changes. Because commands have all the information required for their execution, they are the perfect building blocks for [event sourcing]. They can be stored in a log and replayed later by passing in sequence to the command dispatcher.

### Implementing restrictions
By emitting a _before_ event or by decorating the command dispatcher one can implement restrictions. For instance, an HTTP controller could use a decorated command dispatcher that would require a user token and check its scope before actually dispatching the command.


## tl;rd

Because it decouples the command from its execution, the command dispatcher pattern increases the flexibility of applications by enabling their services to be changed at any point in time without having to modify the application itself. It removes input concerns and facilitate testing. It enables advanced implementations such as response caching or event sourcing.


## References

1. [Command pattern][] – wikipedia.org
2. [Paramore's Brighter](https://brightercommand.github.io/Brighter/CommandsCommandDispatcherandProcessor.html) –  brightercommand.github.io
3. [The Command Dispatcher Pattern](https://hillside.net/plop/plop2001/accepted_submissions/PLoP2001/bdupireandebfernandez0/PLoP2001_bdupireandebfernandez0_1.pdf) – hillside.net
4. [Commands, Command Handlers and Command Dispatcher](https://weblogs.asp.net/shijuvarghese/cqrs-commands-command-handlers-and-command-dispatcher) – weblogs.asp.net
5. [Command Buses Demystified: A Look at the Tactician Package](https://www.sitepoint.com/command-buses-demystified-a-look-at-the-tactician-package/) – sitepoint.com
6. [Event Dispatcher pattern][] – symfony.com
7. [Command Query Responsibility Segregation pattern][] – martinfowler.com
8. [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html) – martinfowler.com
9. [Domain-driven design][] – wikipedia.org

[Command Query Responsibility Segregation pattern]: https://martinfowler.com/bliki/CQRS.html
[DTO]: https://en.wikipedia.org/wiki/Data_transfer_object
[Command pattern]: https://en.wikipedia.org/wiki/Command_pattern
[Event Dispatcher pattern]: https://symfony.com/doc/current/components/event_dispatcher.html
[Event Sourcing]: https://martinfowler.com/eaaDev/EventSourcing.html
[Dependency Injection]: https://en.wikipedia.org/wiki/Dependency_injection
[Domain-driven design]: https://en.wikipedia.org/wiki/Domain-driven_design
