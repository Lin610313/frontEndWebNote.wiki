# 《JavaScript 8-1 React 狀態管理與實作》手動管理狀態( React.useState )

## 8-1.1 useState概念與實作

reactjs 是單向流綁定，只有資料改變，畫面才會改變(畫面依賴 data )

 `const state = React.useState('Helloworld')`

useState 在 React 裡面現在叫 Hook (React Hooks)

React Hooks 裡面的其中一個方法就叫做 useState

useState 提供元件的狀態管理， return 一個 array

## 8-1.2 全域狀態管理 Context

<img width="900" height="auto" alt="image" src="https://github.com/user-attachments/assets/d87e8f72-cff0-40b9-8a2f-23752f18f88f" />

usecontext 也是 reactjs 裡面的 hooks    

<img width="900" height="auto" alt="image" src="https://github.com/user-attachments/assets/d509c4ac-e00f-4c0d-a719-3a393fe023e2" />

TodosContext 是 Todos 環境的全域空間   
利用 .createContext 去把 TodosContext 建立起來做全域的使用    
context 有提供者與接收者， Provider 是提供者要在外層    

<img width="900" height="auto" alt="image" src="https://github.com/user-attachments/assets/889511ff-a60e-42c5-b252-ddc4dfed7e0f" />

`...todo` = 把 `todo` 裡的所有資料「攤開複製」到新物件裡


套件: redux , recoil(較新)




# 《JavaScript 8-1.4 全域狀態管理套件 React redux 》更新文件 react19 版本 進階

<img width="700" height="auto" alt="圖片" src="https://github.com/user-attachments/assets/cb638624-0ece-4987-a370-a3b70add7d0b" />
<img width="700" height="auto" alt="圖片" src="https://github.com/user-attachments/assets/c8cb78de-3a5f-4e33-8457-de89ede28c97" />
<img width="700" height="auto" alt="圖片" src="https://github.com/user-attachments/assets/6f20c718-a270-4da8-9415-62a0bae306c5" />
<img width="700" height="auto" alt="圖片" src="https://github.com/user-attachments/assets/8dddb57e-5894-434c-b28c-3c85d1ec6eff" />

# 《JavaScript 8-1.4 全域狀態管理套件 React redux》
```
create-react-app redux-app(檔名) --template redux

(上面 --template redux 是react18 的系統，所以會出現錯誤)

npx degit reduxjs/redux-templates/packages/vite-template-redux redux-app            (react 19安裝)
```

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/adeb9cab-118e-48b7-b92f-1600a9cda5e5" />

不管要改變什麼狀態，都不要直接去做改變，而是透過一個 action ，也就是做一件事情，這件事情自動觸發，讓某一件事情被發生，
被發生後會自己去做運算，運算完會再透過儲存庫(store)， store 只要發現改變，就會去改變它所指定的 view (畫面)，




# 《JavaScript 8-1.5 全域狀態管理套件 React recoil》進階   
(待研究，版本問題，跟老師教的完全不一樣)

不需要將 context 包在最外層， recoil 只要包裝一次，包在最外面管理的全域 state 的地方，也就是最大的 container ，
裡面的 atom 只要配置在想要的位置就可以使用，這樣就不用一直疊加 context api
```
npm add recoil -p
```
