The database option for the selection of a spectral area is build on a text file in csv format: **signalDB.csv**. Personalisation of the database input options can be performed with the following steps after closing MSbrowser:

1. **Locate database table file**

   Locate the database table file **signalDB.csv** with the following R command
   ```R
   system.file(file.path('extdata', 'signalDB.csv', fsep=.Platform$file.sep), package='msbrowser')
   ```

2. **Open the file with a spreadsheet editor** 

   Navigate to this file using and open it with a spreadsheet editor (e.g., MS Excel or Google Sheets).


3. **Edit spreadsheet** 

   The spreadsheet rows can edited, removed and new rows can be added to change the compounds that show up in the    MSbrowswer database option. It is important that the the column structures (header names and column order) remain as they are, since these link with the graphical user interface (UI) structure. Rows starting with # indicate comments and these will not be considered for the UI (so please feel free to include compound comments if required).


4. **Save file**

   Save the spreadsheet in csv format at the same folder location and with the same name: **signalDB.csv**. MSbrowser can not be started, any performed edits are displayed under the database option of the target area selection.



*It is planned to integrate future MSbrowser versions with spectral databases that run locally. If you would like to get involved in this development, please feel free to get in touch using the email link in the footer of this page.* 
