# 《JavaScript 7-4 CSS的問題》style.component 安裝

style.component 會稍微讓檔案變大   
reactjs 提倡 css in js

## 安裝 style.component

語法應該是 : ` npm add styled-components -p `   
要使用的話需要 : ` import styled from ‘styled-components‘;  `    
<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/9e129378-525d-4a6d-8068-fe143fc37dc3" />

### react 與 css 分開寫就會像下面這樣
React (橘色字體圍起來的，然後再拉到下面用 css 寫)   
<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/54342977-4939-49cc-ba05-52371ba957d0" />


### Css (用上面 react 命好的名字，到下面寫 css， ``` ex: const StyledApp = styled.div`...`; ```)   
<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/412eea4b-ebc5-4bc6-a3fb-780dc70b1a09" />


## Props加入元件屬性(紅色${ })

StyledAppLink 的 fontColor 部分

### React
<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/e04296fa-5a2c-4076-84e5-25a52cbae7eb" />

### CSS
<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/025b2399-8eee-43e8-a750-7e57c699b72c" />

## style.component 進階

button 可以重複使用 StyleButtonCool 可以直接複製 StyleButton 的樣式

### hover 的寫法
<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/c890cfea-0103-44f0-9ec3-76495c929a79" />

### keyframes 使用  (import styled 裡面)
<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/55cdab50-d128-4335-82c9-0558ab5b5415" />

### rotate 的 keyframes (會有權重問題 rotate 要在上面)
<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/b04a9090-1dcb-4b4b-968d-7ad7c4a51ca9" />
