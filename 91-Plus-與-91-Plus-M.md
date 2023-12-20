建議至 GreasyFork 安裝，或於 Release 區下載後自行安裝：

- GreasyFork：https://greasyfork.org/scripts/481925
- GitHub Release：https://github.com/DonkeyBear/91Plus/releases/latest


## 懶人包

我知道你可能會嫌麻煩，但是就更新吧，這對你我都好。

## 功能對比

|                     | 91 Plus（新版）👍            | 91 Plus M（舊版）👎          |
| ------------------- | ---------------------------- | ---------------------------- |
| 轉調                | <div align="center">✅</div> | <div align="center">✅</div> |
| 調整文字大小        | <div align="center">✅</div> | <div align="center">✅</div> |
| 切換和弦圖          | <div align="center">✅</div> | <div align="center">✅</div> |
| 深色模式            | <div align="center">✅</div> |                              |
| 美觀易用的 UI       | <div align="center">✅</div> |                              |
| 支援鍵盤操作        | <div align="center">✅</div> |                              |
| 跳轉至 91 譜搜尋    | <div align="center">✅</div> |                              |
| 跳轉至 YouTube 搜尋 | <div align="center">✅</div> |                              |
| 更多未來的新功能    | <div align="center">✴️</div> |                              |

## 如果繼續使用 91 Plus M 會怎麼樣？

你將無法使用更多新功能，並且 91 Plus M 的用戶會在每天第一次使用時跳出升級建議，如果你能接受以上兩點，那麼繼續使用你習慣的版本也未嘗不可。

## 為什麼要分兩個版本？

礙於文字難以清楚描述，先請大家看看這張簡化版的版本演進圖：

![版本演進圖](https://github.com/DonkeyBear/91Plus/assets/35475647/f0b51bdf-60d0-4c31-baf5-f5c0e174b835)

最一開始，這個針對 91 譜的功能強化腳本就是分為兩個版本編寫的，91 Plus 用於電腦，91 Plus M 則用於行動裝置。然而，這樣的開發方式很沒有效率，大量相似的程式碼在兩個版本之間四散，索性合二為一，以 91 Plus M 改寫後同時適配於電腦與行動裝置的介面，雖然離「好用」還有一段距離，但至少是堪用了。

91 Plus M 本身有不少瑣碎的小問題，多半源於規劃不夠完善，程式碼東拼西湊，導致開發上非常困難，這也是催生出新版 91 Plus 的根本原因：**我想要做得更多、更好**。

新版的 91 Plus 使用 Vue 3 框架建構，採用元件化、模組化的設計，讓新功能的開發不再受限，舊版 91 Plus M 已經能夠被完全取代，後續也不會再另行維護。