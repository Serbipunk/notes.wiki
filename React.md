## useState

useState 是 React 最基础的 Hook，用来给组件添加响应式状态——状态变化时组件会自动重新渲染。

基本用法

const [value, setValue] = useState(initialValue);
value — 当前状态值
setValue — 更新状态的函数（调用它才会触发重渲染）
initialValue — 初始值，只在组件第一次渲染时用一次


