![IronPython Console](https://github.com/user-attachments/assets/ea038aa3-36fa-42c3-b72f-a79ae06fdada)

**IronPython** is a popular, open-source implementation of Python 3.x for .NET that is built on top of its very own [Dynamic Language Runtime](https://github.com/IronLanguages/dlr).

**To install and run IronPython, follow these steps:**

1. Read the [installation instructions](https://github.com/IronLanguages/ironpython3/wiki/Installing) and choose the installation method appropriate for your needs.
2. Download the release assets appropriate for your system and your .NET type from the [releases page](https://github.com/IronLanguages/ironpython3/releases/latest).
3. Install the package by following the chosen steps from the [installation instructions](https://github.com/IronLanguages/ironpython3/wiki/Installing).

**In order to use IronPython:**

1. Run the `ipy` command to start the IronPython console - while not in the system `PATH` variable, the IronPython installer generally adds the console to the computer's Programs menu, or the Start menu on Windows.
2. You can then execute Python code directly, using the .NET runtime libraries as needed.

> ![Start menu image](https://github.com/user-attachments/assets/429969a1-e915-45ff-8d76-401f6d580da5)

You can then interact with the IronPython Console as shown below.

> The following C# program:
>
> ```cs
> using System.Windows.Forms;
>
> MessageBox.Show("Hello World!", "Greetings", MessageBoxButtons.OKCancel);
> ```
>
> can be written in IronPython as follows:
>
> ```py
> import clr
> clr.AddReference("System.Windows.Forms")
> from System.Windows.Forms import MessageBox, MessageBoxButtons
>
> MessageBox.Show("Hello World!", "Greetings", MessageBoxButtons.OKCancel)
> ```

IronPython targets .NET Standard 2.0, .NET Framework 4.6.2, .NET 6 and .NET 8.

### 🙋 Contributing

Here are some ways you can contribute:

- Update documentation.
- Identify and fix failing tests.
- Check out our [good first issues](https://github.com/IronLanguages/ironpython3/issues?q=sort%3Aupdated-desc+is%3Aopen+label%3A%22good+first+issue%22).

### ⚖️ License

IronPython is licensed under the [Apache License 2.0](https://github.com/IronLanguages/ironpython3/blob/56d1799/LICENSE).

> Copyright (c) .NET Foundation and Contributors.
