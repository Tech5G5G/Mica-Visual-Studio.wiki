Knowing the difference between the main window, a tool window, and a dialog window in Mica Visual Studio is important when customizing and enabling separate options for each.

### Main window
The main window is pretty self-explanatory: it's the main window of Visual Studio. This is where you edit your code, dock tool windows (explained later), and commit changes. This type of window always follows the settings set under the **General** page, regardless if separate options are enabled under the either or **Tool Windows** or **Dialog Windows** pages.

<img height="300" alt="Main window" src="https://github.com/user-attachments/assets/87b24982-bb44-4613-b60d-0d9a49ddbdc9" />

### Tool windows
Tool windows are additional top-level windows, meant for tooling and options. Anything you can drag out of the main window is considered — at least by Mica Visual Studio — a tool window. Additionally, the start and search windows are also considered tool windows. This type of window follows the settings set under the **Tool Windows** page when enabled.

<img height="250" alt="Solution Explorer" src="https://github.com/user-attachments/assets/233c1b49-98db-454b-83f3-ed2ea5f98060" />

### Dialog windows
Dialog windows are child windows, meant for responding to requests and displaying information. Any other window not considered as the main window or a tool window falls into this category. For example, the deletion confirmation dialog is considered a dialog window. Additionally, all non-WPF windows — usually Win32 — are dialog windows. That means, for example, the legacy **Options** dialog is also considered a dialog window. This type of window follows the settings set under the **Dialog Windows** page when enabled.

<img height="150" alt="Deletion confirmation dialog" src="https://github.com/user-attachments/assets/d2c9a842-382d-4401-a860-cb3f16b709f7" />
