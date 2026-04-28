# 《JavaScript 5-3.1 網頁元素 DOM 操作 （Document Object Model）JavaScript 跟 HTML 之間的關係》

### DOM就是JavaScript 操作網頁的方式
```
DOM = JS 控制 HTML 的橋樑   
把 DOM 想成： JS 手裡的一個「遙控器」，可以控制 HTML
```
### DOM 可以做什麼？
```
✔ 找到網頁上的元素
✔ 改文字 / 顏色 / 樣式
✔ 監聽使用者動作（點擊、輸入）
✔ 動態新增 / 刪除元素
```
## DOM API流程
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/5658a391-0e44-450b-beb6-4409cfd2b596" />
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/f15077d1-ee5b-4872-9f6c-5c6421f1daea" />
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/cdd62706-134a-4bf8-b580-2ffb1ae4dd04" />
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/37edbb60-f568-4313-ba54-51d2e0f16089" />

## JavaScript 跟 HTML 之間的關係
```
選取DOM上的節點，才可以對節點或節點之下進行新增或調整 
對 js 跟 DOM 節點的操作都必須先選取，選取方式都是用 querySelector  
通常都是從 Document，或是任何一個 element 往下找，不一定要 Document
```
## 選取
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/fc8250bb-bb72-46d9-bd37-b1ba040bd101" />

data-value 裡的數字 = 給 JS 用的自訂資料，意思完全由你決定

## 對樣式、屬性、class list(樣式與CSS之間的樣式表，要有哪些class做調整)

讓頁面的元素有變化  
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/07dcedb1-d1c8-49fc-9b42-df473a5824c0" />

## 新增或移除元素

不管是新增或移除都要在選取的節點下面去新增   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/7ed8a156-077f-4fc8-979c-b99caed1e703" />

## 新增監聽器

點擊事件、滑鼠經過事件、對整個檔案去做監聽、是否 Loading 完成……   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/b8e50d6d-efba-4cea-8230-289bf2f67711" />


## 總結
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/7d774642-47ff-4358-88db-da2a52bd56f0" />


