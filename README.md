## 📚 Language Library Viewer Script

This Python script is a simple, command-line interface that acts as a **language library viewer**. It presents a menu of programming and web languages and opens a related documentation link in a web browser based on the user's selection.

-----

### **✨ Features**

  * **Interactive Menu:** Provides a welcome message and prompts the user to either continue or exit immediately.
  * **Language Selection:** Displays a menu of five languages/technologies: **Python, C, Java, CSS, and HTML**.
  * **Web Browser Integration:** Uses the built-in `webbrowser` module to automatically open the corresponding **Mozilla Developer Network (MDN)** documentation page for the chosen language.
  * **Repeat Option (Partial):** Includes a basic `again()` function intended to allow the user to repeat the process.

-----

### **💻 How to Run**

1.  **Prerequisites:** Ensure you have **Python** installed on your system.

2.  **Save the Script:** Save the provided code into a file, for example, `new3.py`.

3.  **Execute:** Open your terminal or command prompt, navigate to the directory where you saved the file, and run the script using the following command:

    ```bash
    python new3.py
    ```

4.  **Follow Prompts:** The script will first ask you to press **1 to continue** or **2 to exit**. After continuing, it will display the language library and ask you to **enter the number** of the book you want to view.

-----

### **💡 Code Structure and Flow**

The script executes in the following sequence:

1.  **Welcome Message:** Prints `"Welcome to our page :)"`.
2.  **`run()` Function Call:**
      * Prints the **Continue/Exit** menu.
      * If the user chooses **2**, the script exits.
      * If the user chooses **1**, the script proceeds.
3.  **`languages_library()` Function Call:** Prints the menu listing for Python, C, Java, CSS, and HTML.
4.  **Language Selection:**
      * The user inputs a number (1-5).
      * The `import webbrowser` statement is used, and an `if-elif-else` block checks the input.
      * It prints the language name and uses `webbrowser.open()` to launch the corresponding MDN URL in the default web browser.
      * If the input is invalid, it prints `"Invalid choose."`.
5.  **`again()` Function Call:**
      * This function contains a `while True` loop but immediately calls `run()` and `languages_library()` again.
      * It then displays another **Continue/Exit** prompt.
      * The `break` statement inside the `while` loop causes the loop to exit after one iteration, regardless of the user's final choice, printing **"Goodbye :)"** only if the user chooses **2** for the final prompt.

-----

### **🌐 Documentation Links**

| Selection | Language/Tech | URL Opened (Mozilla Developer Network) |
| :-------: | :------------ | :----------------------------------- |
| **1** | Python        | `.../Glossary/Python` |
| **2** | C             | `.../Glossary/Computer_Programming` |
| **3** | Java          | `.../Glossary/Java` |
| **4** | CSS           | `.../Web/CSS` |
| **5** | HTML          | `.../Web/HTML` |

-----

### **⚠️ Known Issues/Improvements**

  * **Limited Replay:** The `again()` function is structured to only execute its body once due to the immediate `break` statement. To make the program truly loop, the `break` statement should be removed or conditioned on the user's choice to exit.
  * **Input Handling:** The script relies on integer input (`int(input(...))`) and will crash with a `ValueError` if the user enters non-numeric text.
  * **Code Repetition:** The Continue/Exit logic is implemented in both `run()` and partially in `again()`, which could be consolidated for better maintainability.
