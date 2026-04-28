# 《JavaScript 7-2.1.4 Virtual DOM虛擬元素 概念與實作》

虛擬元素:不直接控制網頁上的元素    
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/5d8269e3-0fcd-468c-b0d8-3cbbb34b3ba6" />

## reflow  &&  repain
* repain是相當常發生的    
* reflow會比repain浪費更多效能     
* 清單在改變的時候，盡可能只改變裡面的內容，而不改變任何元素位置與尺寸

## Virtual DOM虛擬元素

先複製一個一樣的清單，將舊有的和新的去做比對哪裡不一樣就是 diff
只改變裡面的內容(將5改成12)，這樣只觸發 repain ，而不是將5的格子抽走替換成12的格子 
   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/45434031-9be7-47cd-bd07-c50868b603f4" />
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/25bcb0ac-ea19-40d5-b4bd-2688e36e2788" />

## Virtual DOM &&  Native DOM
```
Native DOM 的意思就是瀏覽器上面操作元素的方式
Native DOM才有能力將物件繪製到網頁上面，Virtual DOM只能去操作和做邏輯上的改變，不能改變畫面
Virtual DOM 的規格大致上都和 Native DOM 一樣，不一樣的是 Virtual DOM 可以重新規劃元素物件裡面以及操作物件的方法該如何使用，  
但 Virtual DOM 還是需要依賴 Native DOM
如果單純只有 Virtual DOM 的物件，這樣只有資料，但沒有 Native DOM 的功能
```

## Virtual DOM虛擬元素使用目的

讓 Virtual DOM 增加了更多，原本 Native DOM 規格以外的更多的操作邏輯，讓元件變的更可控，
這樣就可以放其他物件以及想要紀錄的東西在 Virtual DOM 上面，畫面要什麼時候(時機點)渲染就改由 Reactjs 核心去控制(屬性、元素狀態、重要的生命週期)

畫面渲染不是由 Reactjs 核心去控制，畫面還是由 Native DOM 和瀏覽器本身的能力去顯現

## Native DOM  (瀏覽器原生 DOM API)
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/ff6018a6-df50-4987-b878-8a2215e2bff1" />

將原本2改成12就是 Native DOM

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/11883e05-a791-43bf-a3db-fd826a0223f3" />




# 《JavaScript 7-2.5 Functional Component》React 元件都是 function
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/b78f4135-d31c-4242-9c4b-8282e44e1421" />

Element 元素 : 最小單位就是 ` div,input,button `

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/4e93363d-c21e-41cf-9cbd-cfe7f44243d6" />



# 《JavaScript 7-2.6 方法參數、屬性 Props》 Properties

呼叫 function 都是用 function+function 的名字以及呼叫參數碼(丟入參數)，去進行運算、計算、邏輯
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/99ed6ebb-a038-4163-a3a7-fc5621f9bcc1" />

## Pros寫法
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/5f63b12c-4bb9-4d3b-bc1d-a3786805f6ae" />



# 《JavaScript 7-2.7 不可變資料 Immutable》Immutable 使用上與 Reactjs 比較相似

reactjs 資料流向是直線流向，只有資料到元件的流向

Immutable 不是一定要的，寫起來比較繁瑣，但可以確保程式是可預期的，也就是不用擔心在產生新的物件時更動到資料

在改 data 會遇到的問題

## 陣列

* 使用 arr.push 的時候，會有不確定性   
* 但使用 arr.concat (連接)的話，就會是可預期的  
 
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/0e5b419b-7773-4371-b845-89a07d896862" />

## Immutable套件  Immutable.js

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/8ce438a2-fbc8-42ff-bd7e-21492df0deb4" />
