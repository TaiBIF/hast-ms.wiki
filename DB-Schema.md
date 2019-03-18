# dbo

## tables

- abundance: 常不常見
- area: (只有一筆, ariaID:1: nationalPark)
- areaSpeciesList: areaID, speciesID, projectID
- attribute: (栽培/歸化/疑問種, 異名或誤用名)
- checkup: CKSN... [掃條碼用?] | 筆數: 88815 (2017.02.02)
- class: (蕨類/裸子植物, 雙/單子葉)
- classHast: 綱
- classX (同 class?)
- country: 國家
- countryoOld [DEPRICATED]
- dataCategory: （資料已完成建檔﹐不可再進行修改。 / 對照過採集簿，隨同人員與交換單位是正確的。 / 他館交換資料）
- division： （蕨類植物門 / 種子植物門）
- DNA: (Voucher for DNA extraction, Voucher specimen, Voucher for DNA sequencing)
- dtproperties: (empty)
- **duplications**: 複份 [可以對應 SN, dupID, dupNo, sexChar, addChar] ex: SN 70879 | 筆數: 132547
- exchangeBatch
- exchangeDept
- exchangeDetail
- exchangeFromDetail
- exchangeTo
- flower: (開花初期, 盛花期, 開花未期, 營養期, 花苞, 花期)
- flowerColor
- fruitColor
- fruits
- habitat: (林內/岩石上...)
- **hast**: SN, [主要紀錄] | 筆數: 133614 (2019.03.14)
- hast_m [DEPRICATED] 最後更新: 2009.06.26
- hsiangTown: [鄉鎮市]
- hsienCity: [縣市]
- humidity
- imageCategory
- imageLost
- imageHast
- imagesOld
- imageSourceFormat
- institution [各標本館]
- lifeForm: (木質藤本, 草質藤本...)
- light: (無遮蔭/稍遮蔭)
- List: 檔名 !!這是什麼??
- listno: F1 !!又是什麼??
- locality: [地點] (竹子湖, 加羅湖...)
- nation [國家] 筆數: 11 ??用在哪裡
- nationalPark: [國家公園, 保留區, 森林遊樂...]
- naturalness: (干擾,嚴重干擾...)
- nowUser
- order [目]
- person: [所有人名: 採集,鑑定,照片]
- personType
- phenology: [跟 flower 一樣]
- plantStatus (良好,蟲蛀,損毀,遺失)
- projectName
- province (xx州, 省, 縣, 特別行政區)
- refresh [UNKNOWN] (P_D_ACAN000001A,...)
- sampling: [UNKNOWN] institution, nameC/E. | 筆數: 90
- samplingDetail: samplingID, speciemenOrderNum
- section: sectionE (Alicida, Apterobegonia...)
- speciemens: dupID, speciemenOrderNum | 筆數: 123483
- specImgFile: [UNKNOWN]
- storedSite: (複份標本室 - 1, 複份標本室（蕨類）, 標本館（1F 雙子棄）,標本館（2F 單子葉),標本館（1F蕨類）)
- SwitchboardCheckup [UNKNOWN]
- SwitchboardItemsHAST[UNKNOWN]
- tbMonth [月份簡寫]
- topography (山峰, 稜線...)
- trophic (寄生, 半寄生...)
- trophicData: SN, hostSpeciesID, hostGenusID...
- typeCategory: (HOLOTYPE,ISOTYPE,PARATYPE)
- typeSpecimen: [模式標本] (speciemenOrderNum, typeCateID, note, reference, literaryLink...)
- userAuth [帳密 -> plant text]
- veget: typeC, vegetationTypeC(包籜矢竹原, 芒草原, 草生植群... )
- **verification** [鑑定] SN, SpeciesID, genusID, familyID, creationDate | 筆數: 154212 (2019.03.14)
- verification_m [DEPRICATED] (2009.06.12)

## views

- vwAcHastDetail: [似乎包含所有資料(join 好的), 詳細地點： additionalDescX] SN, specimenOrderNum, dupId, additionalDesc, additionalDescE, localityX, additionalDescX | 筆數: 
- vwAcHastVerificationLast
- vwAcHastVerificationLastSimple [DEPRICATED] (只有 100 筆)
- vwAcVerificationNoMax [存最大值 (最大只有 2)] | 筆數: 132885 (2019.03.14)
- vwAnnotationList [訂正] 訂正序, 訂正日期, 訂正者, 科, 屬, 學名 | 筆數: 15050
- vwCheckup: CKSN... | 筆數: 88815 (2019.03.14)
- vwExchangeBatch |筆數: 230
- vwExchangeFromBatch 空的
- vwFamily: [科] 筆數: 484
- vwGenus: | 筆數: 18643
- vwHast | 筆數:  133614(2019.03.14)
- **vwHastDetail** [最多!] 名字, 地點, | 筆數: 154941 (2019.03.14)
- **vwHastDupVerification** | 筆數: 160863 (最後更新: 2019.03.13)
- vwHastDupVerificationLast |筆數: 138467
- vwHastVerificationLast | 筆數: 133614
- vwImageDetail
- vwIndependentCollectorNum
- vwLocalityAll: [國家公園/保護區... 中英文全名]
- vwPersonName: [人名, 縮寫, 中英文對照] | 筆數: 1078
- vwPrintPeng: [一堆 SN]
- vwSamplingDetail: samplingID, HAST_no | 筆數: 90
- vwSNOfIndependentCollectNum
- vwSpecies: | 筆數: 20266
- vwSpeciesDetail: 多了 reference & referenceLink
- vwTypeDetail [模式標本]
- vwTypeVerification (typeSpeciemenNum, verificitionNo)
- vwVerification | 筆數: 21677 (最後一筆: 2018.05.30)
- vwVerificationLast | 筆數: 133796
- vwVerificationLastNo | 筆數: 132885
- vwVerificationOriginal | 筆數: 132535

# 問題

- 詳細地點： vwAcHastDetail.additionalDescX, vwAcHastDetail.localityX 
大部分 additionalDescX 比 localityX 詳細, 但是有些 localityX 有填, 反而 additionalDescX 沒有 (SN:238028)
TODO 找一筆來對
- verification (last, lastNo, Origin 的不同)