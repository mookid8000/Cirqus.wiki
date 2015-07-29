In order to actually do something in Cirqus, you need to map a command to some actual method calls on one or more aggregate roots. The most basic way of doing that(*), is to create a command derived from the abstract `ExecutableCommand` class, like so:

    public class DoStuff : ExecutableCommand {
        public override void Execute(ICommandContext context) {
            // do stuff in here
        }
    }

As you can see, you will have to implement the abstract `Execute` method if you do it this way. Let's take a more realistic example: a `CreateNewTodoList` command:

    public class CreateNewTodoList : ExecutableCommand {
        public CreateNewTodoList(Guid todoListId, string title)
        {
            TodoListId = todoListId;
            Title = title;
        }

        public Guid TodoListId { get; private set; }
        public string Title { get; private set; }

        public override void Execute(ICommandContext context) {
            var todoList = context.Create<TodoList>(TodoListId.ToString());

            todoList.AssignTitle(Title);
        }
    }

As you can see, we can use the `ICommandContext` passed into the `Execute` method to create and load aggregate roots by their ID - and by "load" we mean: an instance will be newed up, and all previously saved events for that aggregate root ID will be applied to the instance before it gets handed to you.

This way of executing commands is pretty generic, and you can safely load multiple aggregate roots and have them emit events, which will all be committed in the same unit of work.

Since DDD recommends that a unit of work encompasses only one single aggregate root, there's a special command base class for those scenarios: `Command<TAggregateRoot>`. By deriving off of the generic command class, the `CreateNewTodoList` command can be rewritten to this:

    public class CreateNewTodoList : Command<TodoList> {
        public CreateNewTodoList(Guid todoListId, string title) 
            : base(todoListId.ToString()) {
            Title = title;
        }

        public string Title { get; private set; }

        public override void Execute(TodoList todoList) {
            todoList.AssignTitle(Title);
        }
    }

which makes it more explicit that this command address one single aggregate root instance. Please note that deriving off of the generic `Command<SomeRoot>` will create/update as needed, depending on whether an instance already exists.

---------

(*) "The most basic way of doing that, is to create a command derived from the abstract `ExecutableCommand` class (...)"

This is not entirely true - you _can_ use the ultimate base command, `Command`, but that requires you to manually map the command to a function by using the command mapper:

	var mappings = new CommandMappings()
		.Map<SomeCommand>((context, command) => {
			context.Load<SomeRoot>(command.SomeRootId).DoStuff();
		})
		.Map<AnotherCommand((context, command) => {
			context.Load<AnotherRoot>(command.AnotherRootId).DoStuff();
		});

	CommandProcessor.With()
		.(...)
		.Options(o => o.AddCommandMappings(mappings))
		.(...)
