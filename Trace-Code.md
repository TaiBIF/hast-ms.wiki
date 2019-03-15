# web 

## 搜尋頁面
[speciemenQueryC.aspx](https://github.com/TaiBIF/hast-ms/blob/master/Web%20.NET45/Specimens/SpecimenQueryC.aspx)

## 搜尋結果
` "SELECT SN, specimenOrderNum, verFamilyID, verGenusID, verSpeciesID, " & _
                                    " verFamilyE, verGenusE, verSpeciesE, " & _
                                    " verFamilyC, verGenusC, verSpeciesC, " & _
                                    " verificationNo, verifierNameFL, verifierName, verifierNameFLC1, verDate FROM vwHASTWeb " & _
                                    " WHERE ( verFamilyID IS NOT NULL AND verGenusID IS NOT NULL AND verSpeciesID IS NOT NULL ) "
                txtSqlImages = "SELECT SN, imageCode, publicWeb FROM vwImageDetail WHERE publicWeb = 1 "`


[SpecimenDetailC.aspx](https://github.com/TaiBIF/hast-ms/blob/master/Web%20.NET45/Specimens/SpecimenDetailC.aspx.vb)