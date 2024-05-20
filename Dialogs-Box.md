
Windows Open/Save As Dialog Box

```C
// Both
std::string OpenFileDialog(const char* filter)
std::string SaveFileDialog(const char* filter)

// Returns a filepath as std::string
```

#
> Open Dialog Box
```C
// Open Project File
std::string filepath = OpenFileDialog("text file (*.txt)\0*.txt\0");
```
![Open DialogBox](https://github.com/IrfanJames/SFML_ImGui_Template/blob/main/CirciutGUI/assets/temp/DialogBoxOpen.png)


#
> Save As Dialog Box
```C
// Save As Project File  // .txt
// Save As Image         // .png
std::string filepath = SaveFileDialog("Project file (*.TXT)\0*.TXT\0PNG (*.PNG)\0*.PNG\0"); // JPEG (*.JPG)\0*.JPG\0
```
![SaveAs DialogBox](https://github.com/IrfanJames/SFML_ImGui_Template/blob/main/CirciutGUI/assets/temp/DialogBoxSaveAs.png)

