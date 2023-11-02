# TL;DR
Here's a standarized way to implements divless HTML format conversion in your application : 
1. Saving divless HTML files outside `.divless` folder should not convert them into HTML format, unless you're running a script to batch convert `.divless` HTML files intentionally.
2. Saving divless HTML formatted file inside `.divless` folder should create or replace `.html` file with the same name outside of `.divless` folder with the content of the result of divless HTML conversion.
3. IDE that supports previewing HTML files should allow for divless HTML format conversion of the previewed `.html` file even if the `.divless` folder doesn't exists. 
4. IDE that supports downloading files should allow for divless HTML format conversion of the downloaded `.html` files even if the .divless folder doesn't exists. 

---

Codetmp7 editor convert divless HTML format on preview. This behaviour can be disabled from Settings menu by checking off Preview -> "Replace Divless-HTML format (.html file only)" option.
---

When editing HTML files in File System mode, it is assumed that developer may use editor other than Codetmp7. So, converting divless format on preview would make it less consistent with the development, because it is assumed that Codetmp7 is the only editor that does that.

---

# Converting Behaviour on File Save
To make it a standard, divless HTML format should only be converted when at least one of following conditions are met :

## 1. User directly editing .html files inside .divless folder.

In this case, the converting happens and the IDE should create of replace the target .html file outside .divless folder.

## 2. User editing .html files where .divless folder exists and there's a file with the same name inside the .divless folder.

The application should warn the user that a file with the same name inside .divless folder is exists. The application then should suggest to open the file inside the .divless folder instead.

Any changes made to the original file should not affect the file inside .divless folder.

## 3. User editing .html files where no .divless folder exists.

In codetmp7 editor, if "Replace Divless-HTML format (.html file only)" option is enabled, previewing the file should convert divless HTML format into HTML format, but not when saving the file.

---

# Downloading from Codetmp7 Editor

This case is specific to editing divless HTML format on codetmp7 editor or any other IDE that implements divless HTML converting.

## Downloading divless HTML formatted file
When the option to replace divless HTML tag on download is enabled, the downloaded .html files should be converted to HTML format.

If a .divless folder exists in that folder, then the conversion should not happen.