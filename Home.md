# 補充說明
## 使用軟體
* GNU Octave：用於計算震度與輸出相關檔案
* Generic Mapping Tools （GMT）：用於繪圖，由於使用 GMT 6 新增的現代模式（modern mode），GMT 4、GMT 5 不適用

## 資料來源
民生公共物聯網資料服務平台僅有顯著有感地震的資料，沒有小區域有感地震的資料，另外震度 1 級以上的測站才會有資料，2017 年至 2019 年是使用舊制震度判斷，2020 年後已改用新制震度判斷。

## 格式
### `intensity.csv`
* 中央氣象署地震震度（舊制）：根據中央氣象署於 2000 年 8 月 1 日公告修訂的《[交通部中央氣象局地震震度分級表](https://web.archive.org/web/20191205100233/https://www.cwb.gov.tw/Data/service/notice/download/notice_20141231104524.pdf)》與其作業實務來計算
* 最大地動加速度（舊制）：直接從實測加速度三分量紀錄中得出，未經濾波或三向量合成，此數值可對照出中央氣象署地震震度（舊制）
* 中央氣象署地震震度：根據中央氣象署於 2020 年 1 月 1 日施行的《[地震震度分級表](https://www.cwa.gov.tw/Data/service/notice/download/Notice_catalog_20231024091326.pdf)》與註釋來計算
* 最大地動加速度：實測加速度三分量紀錄進行 10 Hz 低通濾波後，經三向量合成所得出，此數值可對照出中央氣象署地震震度
* 最大地動速度：實測加速度三分量紀錄積分至速度並進行 0.075 Hz 低切濾波後，經三向量合成所得出，此數值可對照出中央氣象署地震震度
* 最大合成地動加速度（未濾波）：實測加速度三分量紀錄經三向量合成所得出，未經濾波。中央氣象署繪製等震度圖時使用

### 圖片
`intensity_map.sh`的[圖片範例](https://git.io/chemars_examples)。

## 授權條款
### 地震測站資料
* [中央氣象署地震監測站](https://ci.taiwan.gov.tw/dsp/Views/dataset/detail.aspx?id=earthquake_1)、[國家地震工程研究中心地震監測站](https://ci.taiwan.gov.tw/dsp/Views/dataset/detail.aspx?id=earthquake_6) （[歷史資料](https://history.colife.org.tw/#/)）的授權方式為[政府資料開放授權條款第 1 版](https://data.gov.tw/license)。
* [顯著有感地震報告資料-強地動波形](https://opendata.cwa.gov.tw/dataset/earthquake/E-A0015-004)的授權方式為[氣象資料開放平臺使用規範](https://opendata.cwa.gov.tw/about/rules)。

## 其他
以下為一些輔助功能
* `tool_cwa_web.m`：下載中央氣象署最新一筆地震報告的地震參數檔案，若無地震參數檔案則會下載地震報告文字檔
* `tool_cwa_parameters.m`：轉換中央氣象署地震報告的地震參數檔案（txt）格式，方便與計算結果比較
* ~~`tool_auto.m`：下載民生公共物聯網資料服務平台最新一筆的中央氣象署資料，並執行`intensity.m`及`information.m`，產生`intensity.csv`及`information.csv`~~