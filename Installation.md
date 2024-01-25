> **Prerequisites**
> This project requires [Python](https://www.python.org/). It is recommended to use **Python 3.10** in a [virtual environment](https://docs.python.org/3/library/venv.html).

1. Clone this repository

```sh
git clone https://github.com/warfiaUni/RailwayScheduling.git
```

2. Create a new python virtual environment (or use an existing one)

```sh
py -m venv my_new_python_environment
```

3. Activate the virtual environment
   <details>
   <summary>Windows</summary>

   cmd.exe

   ```sh
   source my_new_python_environment/Scripts/activate.bat
   ```

   PowerShell

   ```sh
   source my_new_python_environment/Scripts/activate.ps1
   ```

   </details>
   <details>
   <summary>Linux</summary>

   (depending on distribution):

   bash

   ```sh
   source my_new_python_environment/bin/activate
   ```

4. Enter the directory of the previously cloned repository

```sh
cd /your/path/of/choice/RailwayScheduling
```

5. Install the project as an editable package

```sh
pip install -e .
```

This should install all requirements and afterwards this project is available via the `rasch` command.

Try using `rasch -h` to see if everything went as planned, this should open the `help` overview of the program.
