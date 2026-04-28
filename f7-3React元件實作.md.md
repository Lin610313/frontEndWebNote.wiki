# 《JavaScript 7-3.1.3 Conditional Rendering 條件渲染》
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/067b3a0b-1f92-4958-8a03-867242fbe54f" />

## 單向流模式
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/27c8c23f-d580-4048-ba82-d7223d189387" />



# 《JavaScript 7-3.4 List Rendering 列表渲染》

一個一個來、我全都要
把一系列的元件一起 render 出來

## 實做 todo List   (todos)
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/1c88398c-d184-4f8d-b4bc-8cb79123ba50" />

一個一個寫沒有效率  <li>
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/f385596d-927a-4bde-b3e1-42b775f5b6c4" />

### 用陣列的方式去寫  for 不行, forEach 也不會有內容出來
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/48b8e6ac-11f0-4f6a-bf3e-7b46771d12f4" />
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/f5bd609d-1adf-409a-bdec-a99b05d85135" />

## 使用 map 可以全部都跑一變
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/74c45045-06ab-4206-bc37-d3fc21041d8b" />

## key 不可以重複
```
Key 記得不要使用相同的內容，如果可以的話也不要用 index ，因為 index 是按照順序的，且會有副作用，
如果清單相對簡單用 index 是可以的，但如果複雜的話，就使用取的的 id ， id 通常都會有，沒有的話要記得加

key : 讓 React 知道每個元素是誰
所以key要用每個都不一樣的，使用map出來的index，index基本都是從0開始
```
**key 只有內部 REactjs 會使用**   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/622090b6-d7eb-4c73-bd35-b5236dfd14eb" />
```
1.用 map 將陣列裡的東西拿出來，一個一個去 return ，產生出新的陣列，陣列一定要是 Reactjs 可以接受的元件，或 element
2.一定要把 map 第一層所包裝的的元件，或 element ，去增加一個 key ，因為 key 是 Reactjs 內部核心在計算這些 list 清單，
內容要不要改變，或是在對比一些情況的時候，拿來使用的，所以 key 不會影響到，我們使用 props
```
如果同時想用 key 和 index 的話， props 拿到的就是 props.idx   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/b7225857-ba9f-411d-8a66-70609b03967f" />

也可以單獨設定id   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/a4d71ab8-2fb7-484b-8e0d-173ed02adde2" />
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/4a657ebe-72c9-4ccc-a2cb-59fb7ba4b96f" />
