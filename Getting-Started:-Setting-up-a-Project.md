_This page is part of the [Getting Started](https://github.com/LaylConway/Subterran/wiki/Getting-Started) guide._
_This information will soon be outdated as the next release of Subterran will include an new way of creating projects._

## Setting up your Development Environment

Before you can get started with Subterran, you need to have Visual Studio 2013 installed. Community Edition will work. This includes all the tools you need to work with Subterran.

If you are not familiar with C#, this is a good moment to first read [Microsoft's primer on the language](http://msdn.microsoft.com/en-us/library/0cs3416d.aspx). It is the language Subterran is written in and the language used throughout this wiki in examples. You can also use Subterran in other .NET languages such as Visual Basic or F# if you are more familiar with those.

## Creating a new Subterran Project

Now that your development environment is set up, we need to create a new project to add Subterran to. Create a new C# Windows Forms Application. Your new project will start you with a pre-made windows form. We won't need this, so remove _Form1.cs_ from your project and make the following changes to _Program.cs_.

```Diff
[STAThread]
static void Main()
{
-	Application.EnableVisualStyles();
-	Application.SetCompatibleTextRenderingDefault(false);
-	Application.Run(new Form1());
}
```

Now we have to add the Subterran libraries to your project. Right-click the project in the Solution Explorer and click "Manage NuGet Packages". On the left, click "Online" and in the top right search for the package "Subterran.Toolbox". This package will install all the libraries you'll need to work with Subterran. Once you've found the package, click "Install" to install it.

## Creating a your Game

Your project's all set up and ready for your game code! First up create a new C# class file with the name of your game and make the following changes to it.

```Diff
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
+using Subterran.Toolbox;

namespace SubterranGettingStarted
{
-	class MyGame
+	static class MyGame
	{
+		public static BasicSubterranGame Create()
+		{
+			var game = new BasicSubterranGame("My Game");
+
+			// Initialize your game here
+
+			return game;
+		}
	}
}
```

Having static functions configure objects like this is a common pattern in Subterran code. Now that you've got a function to create your game, you only need to call it and run the result in Main.

```Diff
static void Main()
{
+	using (var game = MyGame.Create())
+	{
+		game.Run();
+	}
}
```

And there we go! You've now got a basic Subterran game project set up. If you run this you should see a game window pop up.

[Continue to the next part of this guide](https://github.com/LaylConway/Subterran/wiki/Getting-Started:-Creating-Entities-and-Components) to learn how to make things show up and move.