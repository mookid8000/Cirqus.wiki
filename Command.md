In order to actually do something in Cirqus, you need to map a command to some actual method calls on one or more aggregate roots. The most basic way of doing that, is to create a command derived from the abstract `Command` class, like so:

    public void DoStuff : Command {
        public override void Execute(ICommandContext context) {
            // do stuff in here
        }
    }

As you can see, you will have to implement the abstract `Execute` method if you do it this way. Let's take a more realistic example: a `CreateNewTodoList` command:

    public void CreateNewTodoList : Command {
        public Guid TodoListId { get; set; }
        public string Title { get; set; }

        public override void Execute(ICommandContext context) {
            var todoList = context.Load<TodoList>(TodoListId);

            todoList.AssignTitle(Title);
        }
    }

As you can see, we can use the `ICommandContext` passed into the `Execute` method to load aggregate roots by their ID - and by "load" we mean: an instance will be newed up, and all previously saved events for that aggregate root ID will be applied to the instance before it gets handed to you.