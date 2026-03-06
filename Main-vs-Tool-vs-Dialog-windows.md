Knowing the difference between the main window, a tool window, and a dialog window in Mica Visual Studio is important when customizing and enabling separate options for each.

### Main window
The main window is pretty self-explanatory: it's the main window of Visual Studio. This is where you edit your code, dock tool windows (explained later), and commit changes. This type of window always follows the settings set under the **General** page, regardless if separate options are enabled under the either or **Tool Windows** or **Dialog Windows** pages.

<img height="300" alt="Main window" src="https://github.com/user-attachments/assets/c845146c-1d50-44c5-b521-e68e738d2bea" />

### Tool windows
Tool windows are additional top-level windows, meant for tooling and options. Anything you can drag out of the main window is considered — at least by Mica Visual Studio — a tool window. Additionally, the start and search windows are also considered tool windows. This type of window follows the settings set under the **Tool Windows** page when enabled.

<img height="250" alt="Solution Explorer" src="https://github.com/user-attachments/assets/953ae210-0463-457a-aa5f-02c97fdf6712" />

### Dialog windows
Dialog windows are child windows, meant for responding to requests and displaying information. Any other window not considered as the main window or a tool window falls into this category. For example, the **About Microsoft Visual Studio** dialog is considered a dialog window. Additionally, all non-WPF windows — usually Win32 — are dialog windows. This means that the legacy **Options** dialog is also considered a dialog window. This type of window follows the settings set under the **Dialog Windows** page when enabled.

<img height="250" alt="About Microsoft Visual Studio" src="https://github.com/user-attachments/assets/d2d0b367-131a-41ac-b183-e26513546ef7" />
