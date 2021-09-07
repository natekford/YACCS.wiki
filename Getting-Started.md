This example will show how to create a program accepting input from the console to execute commands.

This will not be as in depth as [YACCS.Examples](https://github.com/advorange/YACCS/tree/master/src/YACCS.Examples). In particular, the results of commands executed non-synchronously will be ignored and most messages will be output in the wrong order.

## Creating a service provider

We need to create a service provider for our services. For this example, we'll be using [Microsoft.Extensions.DepandencyInjection](https://www.nuget.org/packages/Microsoft.Extensions.DependencyInjection).
 
```
public sealed class Program
{
	private readonly IServiceProvider _Services;

	private Program()
	{
		_Services = new ServiceCollection()
			.AddSingleton<ICommandServiceConfig>(CommandServiceConfig.Instance)
			.AddSingleton<ICommandService, CommandService>()
			.AddSingleton<IArgumentHandler, ArgumentHandler>()
			.AddSingleton<IReadOnlyDictionary<Type, ITypeReader>, TypeReaderRegistry>()
			.BuildServiceProvider();
	}
}
```

> `CommandService` requires the other added services to work.

> As you use more services in your project you will have to add them to this service provider.

## Defining a method to gather input and execute commands

Next we'll make a method to use the command service from our service provider to execute text gotten from the console.

```
private async Task RunAsync()
{
	var commands = _Services.GetRequiredService<ICommandService>();
	while (true)
	{
		Console.WriteLine("Enter a command and its arguments: ");
		var input = Console.ReadLine();
		if (string.IsNullOrWhiteSpace(input))
		{
			continue;
		}

		var context = new ConsoleContext(_Services, input);
		await commands.ExecuteAsync(context, input).ConfigureAwait(false);
	}
}
```

> There will be an error under `ConsoleContext` because we haven't defined one yet.

## Defining a context

A simple implementation is:

```
public sealed class ConsoleContext : IContext
{
	public Guid Id { get; } = Guid.NewGuid();
	public string Input { get; }
	public IServiceProvider Services { get; }
	public object Source => Input;
	public DateTime Start { get; } = DateTime.UtcNow;

	public ConsoleContext(IServiceProvider services, string input)
	{
		Services = services;
		Input = input;
	}
}
```

## Registering commands

Let's modify the `RunAsync` method to register our future commands.

```
private async Task RunAsync()
{
	var commands = (CommandService)_Services.GetRequiredService<ICommandService>();
	await foreach (var (_, command) in typeof(Program).Assembly.GetAllCommandsAsync(_Services))
	{
		commands.Commands.Add(command);
	}

	while (true)
	{
		...
	}
}
```

> `ICommandService` does not expose a way to add/remove commands, we need to cast to whatever concrete class we're using.

> `GetAllCommandsAsync` returns a tuple of a command and it's defining type, which can be used for loading and unloading modules.

## Handling results

Let's modify the `RunAsync` method to handle success and failure results.

```
private async Task RunAsync()
{
	var commands = (CommandService)_Services.GetRequiredService<ICommandService>();
	commands.CommandExecuted += result =>
	{
		Console.WriteLine(result.Result);
		Console.WriteLine();
		return Task.CompletedTask;
	};

	...

	while (true)
	{
		...
		
		var result = await commands.ExecuteAsync(context, input).ConfigureAwait(false);
		if (!result.InnerResult.IsSuccess)
		{
			Console.WriteLine(result.InnerResult);
			Console.WriteLine();
		}
	}
}
```

> `ICommandService` does not expose a way to handle success results, we need to cast to whatever concrete class we're using.

> `ExecuteAsync` will only return results indicating failure.

> `CommandExecuted` will only receive results indicating success.

## Defining a command

Ok, now your program should compile, but there aren't any commands to execute so it doesn't do anything. We need to define some commands.

```
public sealed class Commands : CommandGroup<IContext>
{
	[Command("Add")]
	public int Add(int left, int right) => left + right;
}
```

The input `add 1 2` will print out `3`.

### Aliases

`CommandAttribute` accepts multiple values. We can add the alias `a` to `add` by changing the definition to:

```
[Command("Add", "A")]
public int Add(int left, int right) => left + right;
```

Now the input `a 1 2` will print out `3`.

# End result

```
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

using Microsoft.Extensions.DependencyInjection;

using YACCS.Commands;
using YACCS.Commands.Attributes;
using YACCS.Parsing;
using YACCS.TypeReaders;

namespace Example
{
	public sealed class Commands : CommandGroup<IContext>
	{
		[Command("Add", "A")]
		public int Add(int left, int right) => left + right;
	}

	public sealed class ConsoleContext : IContext
	{
		public Guid Id { get; } = Guid.NewGuid();
		public string Input { get; }
		public IServiceProvider Services { get; }
		public object Source => Input;
		public DateTime Start { get; } = DateTime.UtcNow;

		public ConsoleContext(IServiceProvider services, string input)
		{
			Services = services;
			Input = input;
		}
	}

	public sealed class Program
	{
		private readonly IServiceProvider _Services;

		private Program()
		{
			_Services = new ServiceCollection()
				.AddSingleton<ICommandServiceConfig>(CommandServiceConfig.Instance)
				.AddSingleton<ICommandService, CommandService>()
				.AddSingleton<IArgumentHandler, ArgumentHandler>()
				.AddSingleton<IReadOnlyDictionary<Type, ITypeReader>, TypeReaderRegistry>()
				.BuildServiceProvider();
		}

		private static Task Main()
			=> new Program().RunAsync();

		private async Task RunAsync()
		{
			var commands = (CommandService)_Services.GetRequiredService<ICommandService>();
			commands.CommandExecuted += result =>
			{
				Console.WriteLine(result.Result);
				Console.WriteLine();
				return Task.CompletedTask;
			};

			await foreach (var (_, command) in typeof(Program).Assembly.GetAllCommandsAsync(_Services))
			{
				commands.Commands.Add(command);
			}

			while (true)
			{
				Console.WriteLine("Enter a command and its arguments: ");
				var input = Console.ReadLine();
				if (string.IsNullOrWhiteSpace(input))
				{
					continue;
				}

				var context = new ConsoleContext(_Services, input);
				var result = await commands.ExecuteAsync(context, input).ConfigureAwait(false);
				if (!result.InnerResult.IsSuccess)
				{
					Console.WriteLine(result.InnerResult);
					Console.WriteLine();
				}
			}
		}
	}
}
```