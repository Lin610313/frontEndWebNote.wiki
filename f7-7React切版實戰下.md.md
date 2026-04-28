# 《JavaScript 7-7 React 切版實戰》增加路由轉換與切版 範例 frist-cooksite Project

## 7-7.1
```
如果把 className 拆得太細,元件反而會越來越多，所以只要把最大的容器，保持在 styled-components 裡面
而比較特殊的用法則使用獨立元件 Styled-components 獨立元件寫出來以外
其他還是建議使用 className ,這樣比較好管理，如果不想寫在一起可以另外建立 Styled.js 的檔案
```
## 7-7.2切換頁面應用(控制 header 的按鍵)

### 1.比較簡單但彈性較低

因為要透過網址判斷顯示區塊  ('/')首頁是斜線表示   
```const [pathname, setPathname] = React.useState('/')```   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/09523f6c-b7bc-4a38-885f-e1bd7fd0537d" />

```{pathname === '/' && ```

如果是斜線就顯示後面的東西，要全部包裝起來

### React.Fragment
目的:因為用 div 或是 span 包起來都會多一個元素，所以要用 <React.Fragment >包起來，去輔助執行程式     
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/048fb033-1f4a-45c8-b5da-efb46edaf4d3" />

### 2.連結設定

可以像下面寫兩次   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/26f266aa-fb2a-49d2-96b9-bdd14dec3f86" />

## 也可以都設成 index.js  
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/944f7304-e160-4533-a2b4-f98b75722bb5" />

因為 index 是預設進入點，所以只寫資料夾名稱還是會自動填入 index     
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/219e19a2-1d60-40e9-ae48-aceccf538ecf" />

### Exect 要一樣才可以顯示畫面，不然會都疊在一起(`exact` 在 v6 已經沒用了)  
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/4ec045f2-c526-4654-a447-659a137ff8d2" />

像下面這樣，點擊 Recipes 後，首頁的畫面沒有消失， Recipes 的內容直接出現在下面     
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/c0b8a24f-725e-45f0-b5ce-9a16807ac9b8" />
