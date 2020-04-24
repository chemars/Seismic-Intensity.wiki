# 補充說明
## 使用軟體
* GNU Octave：用於計算震度與輸出相關檔案
* Generic Mapping Tools （GMT）：用於繪圖，由於使用 GMT 6 新增的現代模式（modern mode），GMT 4、GMT 5 不適用

## 資料來源
民生公共物聯網資料服務平台僅有顯著有感地震的資料，沒有小區域有感地震的資料，另外震度1級以上的測站才會有資料，2017年至2019年是使用舊制震度判斷，2020年後已改用新制震度判斷。（顯著有感地震、小區域有感地震為中央氣象局的[分類](https://www.cwb.gov.tw/Data/service/notice/download/notice_20191210113759.pdf)）

## 格式
### `intensity.csv`
* 中央氣象局地震震度（舊制）：根據中央氣象局於 2000 年 8 月 1 日公告修訂的《[交通部中央氣象局地震震度分級表](https://www.cwb.gov.tw/Data/service/notice/download/notice_20141231104524.pdf)》與其作業實務來計算
* 最大地動加速度（舊制）：直接從實測加速度三分量紀錄中得出，未經濾波或三向量合成，此數值可對照出中央氣象局地震震度（舊制）
* 中央氣象局地震震度：根據中央氣象局於 2020 年 1 月 1 日施行的《[地震震度分級表](https://www.cwb.gov.tw/Data/service/notice/download/notice_20191210113759.pdf)》與註釋來計算
* 最大地動加速度：實測加速度三分量紀錄進行 10 Hz 低通濾波後，經三向量合成所得出，此數值可對照出中央氣象局地震震度
* 最大地動速度：實測加速度三分量紀錄積分至速度並進行 0.075 Hz 低切濾波後，經三向量合成所得出，此數值可對照出中央氣象局地震震度
* 最大合成地動加速度（未濾波）：實測加速度三分量紀錄經三向量合成所得出，未經濾波。在中央氣象局2020年1月至4月的地震報告，地震參數中的最大合成地動加速度並未經濾波（現已更新為經濾波的數值）

### 圖片
`intensity_map.sh`的[圖片範例](https://git.io/chemars_examples)。

## 授權條款
### 地震測站資料
[感測資料-中央氣象局地震監測站](https://ci.taiwan.gov.tw/dsp/environmental_eq_cwb.aspx)、[感測資料-國家地震工程研究中心地震監測站](https://ci.taiwan.gov.tw/dsp/environmental_eq_ncree.aspx)的授權方式為[政府資料開放授權條款第 1 版](https://data.gov.tw/license)，此條款與[創用CC授權 姓名標示 4.0 國際版本](https://creativecommons.org/licenses/by/4.0/deed.zh_TW)相容。

## 其他
`auto.m`將自動下載民生公共物聯網資料服務平台最新一筆的中央氣象局資料，並執行`intensity.m`及`information.m`，產生`intensity.csv`及`information.csv`。（存在不明問題，請小心使用）