# 《JavaScript 7-1 SPA單頁應用》

* HTML靜態的  
* JS 即時動態  
* 傳統動態:需要等待資料  
* 現在動態:一步一步傳資料上來，不需要等

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/a1f4cbcc-ebfb-4c26-8303-b5de22eb4cef" />   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/89410f9a-6e43-47cc-86f6-dc368d22cd66" />   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/5374ba56-2d30-405b-8e6e-75505868bd90" />   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/1cd27ca1-c608-4007-80f1-c6e2794d0733" />   



# 《JavaScript 7-1.6 安裝 Create React App》

`  npm install create-react-app -g  `    
建立檔案:` create-react-app 檔案名稱  `     

Create React App 目前有些沒落了，建議改用vite

決定好之後就無法隨意轉換，**javascripe 不能再轉 typescripe** ，反之亦然，只能手動更改   

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/48cf3009-3df4-4f3e-a025-4eb78f1930d3" />      
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/9096e04b-a160-43f2-9672-1c08e1889e75" />    

**` code . `可以開啟 vscode**
```
npm start : 建立基本開發用的網頁設計，只可以用在開發環境
npm build : 當產品幾乎完成或是要上線測試時，整合打包用的
npm test  : 測試時模擬瀏覽器用的
npm Eject : 想要直接控制設定檔，就需要Eject，但會將所以設定檔都招出
```
一般建立時不會有設定檔，這樣就不會動到，但當需要手動設定時，就會需要 Eject      
但當檔案 Eject 後，就無法再退回了，這會影響未來更新與維護， Eject 會需要自己手動

## import && export  

* 目的是為了更好的拆分
* 要給別人使用的話需要寫 `  export default 檔案名稱  `
* 輸出物件的話 ` export { } `
* 導入資料的話 `  import 檔案名稱  ‘./檔案問位置‘;  `

## Module

Module（模組）就是把程式碼拆成一個一個檔案來管理      
會在背後處理拆分