# 《JavaScript 5-5 NPM 套件管理工具》安裝node.js

Node 套件管理器

## 安裝node.js
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/8a72d5aa-78bc-420b-901b-9fcb7f43f28a" />

## 模組
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/a057014d-0bcf-43eb-8bdf-97193fe49405" />   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/204a9b58-f117-4949-b00a-6a0b4b2829d5" />

## 套件
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/2a2d940b-934b-4ced-9cc7-7d33c73a60ff" />

## 下載移除

npm install會將套件直接下載到專案資料夾裡，所以分享的時候會全部分享出去，但 package.json 都會記錄我們使用的套件，
所以就算換電腦也可以直接到 npm 線上套件庫下載需要的套件，就不用搬這麼多套件檔案    
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/a0965115-bbad-4dc7-bcb9-709eb1160a07" />

如果電腦是房子，專案是房間(一般 install 的情況是直接裝在專案裡的， `-g `才會裝在全域)，
全域就像是客廳，將套件裝在客廳就可以讓個房間自行取用，但因為會有版本問題，所以如果都裝在全域可能會有不相容的情況

## 執行相依套件

只要執行的話就不用開發相依套件   
如果只裝執行相依套件  `npm install -production`

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/abbdb536-f77d-4338-bda8-816dfaf4ab75" />

## 開發相依套件

只有在開發時才會用到的套件   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/a8a0dbd7-9536-421b-a220-555846c3cd2b" />

## 發布套件
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/1c13ab5d-3d04-4748-bda6-c10eec112228" />

```
指令(Cmder)
npm whoami
npm login
npm publish  ( 上傳到套件庫了指令)
```   
**開發的套件最少要有 package.json 和 index.js (起始檔案)兩個檔案在資料夾裡面**

# 套件

Sass 套件 在 Node.js 專案裡就是用 npm 安裝的 sass    (CSS預處理用的)

## 開發相依套件

`npm install babel --save-dev  `  (轉換js版本)