Import `createAction` method
```typescript
import { createAction } from '@qlee/redux-functional';
```
Create actions

```typescript
interface TaskActions {
  add: (task: Task) => Promise<any>
  patch: (id: number, task: Partial<Task>) => Promise<any>
}

const moduleName = 'tasks'
export const taskActions = createAction<TaskActions>(moduleName, ['add', 'patch']);

// taskActions.add = (task: Task) => ({type: '@tasks/add', payload: [task]});
// taskActions.patch = (id: number, task: Partial<Task>) => ({type: '@tasks/patch', payload: [id, task]});
```

Typescript can help us check the types

```typescript
const task: Task = ...
dispatch(taskActions.add(task)) // it's ok
dispatch(taskActions.add(1)) // error if you use typescript
```
