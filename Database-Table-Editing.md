The database option for the selection of a spectral area is build on a text file in csv format: **signalDB.csv**. Personalisation of the database input options can be performed with the following steps after closing MSbrowser:

1. **Locate signalDB.csv on your computer**

Locate the database file with the following R command
```R
system.file(file.path('extdata', 'signalDB.csv', fsep=.Platform$file.sep), package='msbrowser')
```
2. **Open the file with a spreadsheet editor** 
Any spreadsheet editor can be used (e.g., MS Excel or Google Spreadsheets).

3. **Edit spreadsheet** 
The spreadsheet rows can edited, removed and new rows can be added to change the compounds that show up in the MSbrowswer database option. It is important that the the column structure (header names and column order) remain as it is, since these link to the graphical user interface (UI) structure. Rows starting with # indicate comments and these will not be considered for the UI (so please feel free to include compound comments if required).

4. **Save file**
Save the spreadsheet in csv format at the same folder location and with the same name: **signalDB.csv**

*It is planned to integrate future MSbrowser versions with spectral databases run locally, please feel free to get in touch if you would like to get involved in this development** 
