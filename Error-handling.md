With the dependency injection rewrite, error handling was added to Mica Visual Studio to ensure Mica Visual Studio doesn't crash Visual Studio. Any transparentizing (or background-removing) operation is wrapped in a [try-catch](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/exception-handling-statements#the-try-catch-statement) statement, and any exceptions thrown are logged in one of three levels. Each level calls the levels before it; e.g. level 3 calls level 2 and 1, level 2 calls level 1, etc.

### Level 1
The first level of logging is never shown in Visual Studio's UI. Instead, it logs via the [Debug.WriteLine](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.debug.writeline) method and is displayed when a debugger is attached if Mica Visual Studio was built in the **`DEBUG`** configuration. If Visual Studio is started with the [`/Log`](https://learn.microsoft.com/en-us/visualstudio/ide/reference/log-devenv-exe) command-line switch, this level also logs to the specified or default `ActivityLog.xml`. This level is never directly called by Mica Visual Studio; instead, it is implicitly called by the higher levels.

### Level 2
The second level of logging — alongside calling level 1 — logs to the **Output** window. It does this within the `Extensions` pane via [Community.VisualStudio.Toolkit](https://github.com/VsixCommunity/Community.VisualStudio.Toolkit/tree/master)'s [ExceptionExtensions](https://github.com/VsixCommunity/Community.VisualStudio.Toolkit/blob/master/src/toolkit/Community.VisualStudio.Toolkit.Shared/ExtensionMethods/ExceptionExtensions.cs). This level is called when an exception is thrown during the transparentization of an element.

![Output window logging](https://github.com/user-attachments/assets/29f105f8-1fb6-48d0-8679-feb223bd820e)

### Level 3
The third and final level of logging — which also calls the first and second levels — logs to an infobar. This level is called when an exception is thrown at startup during initialization.

![InfoBar logging](https://github.com/user-attachments/assets/5f9a989a-b7e2-40dd-b6b6-f999a6bd11ac)
