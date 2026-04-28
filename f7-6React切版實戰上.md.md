# 《JavaScript 7-6 React 切版實戰》
```
建立專案:  create-react-app 檔案名稱   ->
安裝完後  cd 檔案名稱   ->
ls  ->
npm start    (會自動開瀏覽器react網站)  ->
code.   (開啟vscode)
```

## 專案檔案配置  更改位置時，記得 import 的檔案路徑要改(index.js)

index.js : 入口，不一定要配置 (建議先將裡面最下面的 serviceWorker unregister(); 先註解起來，上import的serviceWorker也是或是直接刪除，serviceWorke.js 檔案也是 )

## src ( source )裡面新增的資料夾可能的檔案命名

### container or pages : 容器類或是頁面型的 (個人習慣或公司統一)
```
App.js : 通常從這裡開始寫(大部分內容也是寫在這裡)  ,   App.css
App.test.js (沒用到可以刪)但如果有用到建議在 container 裡面再建立一個 tests 的資料夾  
```  
<img width="400" height="auto" alt="image" src="https://github.com/user-attachments/assets/203f1aaf-9499-4a48-b4ba-6054ae17a956" />

### components : 額外元件如果是共用元件就可能如此命名

## 範例練習
```
下面分配方式: 
將 logo 和右邊欄位分成左右兩邊 div    (用 flex 分成兩邊)     
右邊欄位裡面又分成三份:搜尋(一個 div ),中間項目( list ), sign in ( div + button )
```    
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/220e7eeb-9d15-493e-be64-c01f086be3ca" />

## 點擊設定 mouseClick

inline-style 沒有辦法使用 hover active 的動作    




# 《JavaScript 7-6.3 React 切版實戰》Transision search 操作 範例 frist-cooksite Project

## font-awesome

到下面連結複製網址，貼到 index.html ( title 的下面)    
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/5233b0bd-f1ba-4804-a87c-3ed603bcb225" />    

[cdnjs/font-awesome](https://cdnjs.com/libraries/font-awesome)    
icon則是到[font awesome](https://fontawesome.com/)  去尋找    

## 搜尋會用的程式碼

`const [searchStart, setSearchStart] = React.useState(false)`      
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/538cfc5a-7d8a-4f38-9c2c-7867f7eb757a" />

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/821a2a45-765a-44cf-a691-1a5ec854b050" />

