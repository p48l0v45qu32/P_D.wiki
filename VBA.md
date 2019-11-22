**Visual Basic for Applications** (VBA) est une implémentation de Microsoft Visual Basic qui est intégrée dans toutes les applications de Microsoft Office, dans quelques autres applications Microsoft comme Visio et au moins partiellement dans quelques autres applications comme AutoCAD, WordPerfect, MicroStation, Solidworks ou encore ArcGIS. Il remplace et étend les capacités des langages macro spécifiques aux plus anciennes applications comme le langage WordBasic intégré à une ancienne version du logiciel Word, et peut être utilisé pour contrôler la quasi-totalité de l'IHM des applications hôtes, ce qui inclut la possibilité de manipuler les fonctionnalités de l'interface utilisateur comme les menus, et de personnaliser les boîtes de dialogue et les formulaires utilisateurs. 

**Dans notre projet nous l'utilisons pour créer un script qui va convertir une ensemble de fichiers Excel en .csv utilisables dans une BDD MySQL. **
**D’autre part un une autre partie du Script va suprimer les premier lignes de chaque fichier pour rendre les donnes exploitables dans une BDD. **

script:
   
   

----



  

----



----

`Sub SavePetitGrainCSVs()
    Dim xDir As String
    Dim last_row As Long
    Dim last_col As Long
    Dim folder As FileDialog
    Set folder = Application.FileDialog(msoFileDialogFolderPicker)
    If folder.Show <> -1 Then Exit Sub
    xDir = folder.SelectedItems(1)
    
    Application.DisplayAlerts = False 'avoid from "save prompt window"
    
    For Each ws In ActiveWorkbook.Worksheets
        ws.Activate
        
        Dim Column As Range: Set Column = Application.Range("A:A")
        Column.Insert Shift:=xlShiftToRight, CopyOrigin:=xlFormatFromRightOrBelow
        
        
        last_row = Cells(Rows.Count, 2).End(xlUp).Row
        last_col = Cells(1, Columns.Count).End(xlToLeft).Column
        
        ws.Cells(7, 1).Value = "id_" & ws.Name
        ws.Range(Cells(8, 1), Cells(last_row, 1)).Value = 0
        
        Range(Cells(7, 1), Cells(last_row, last_col)).Copy
        Workbooks.Add
        ActiveSheet.Paste
        ActiveSheet.SaveAs xDir & "\" & ws.Name, xlCSV
        ActiveWorkbook.Close
    Next ws
    
    Application.DisplayAlerts = True 'set to default
End Sub`