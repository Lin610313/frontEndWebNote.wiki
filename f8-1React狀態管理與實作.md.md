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