```typescript
import { combineReducers } from 'redux';
import { ReducerMap } from '@qlee/redux-functional';
import { taskActions } from './task-actions';

const dataReducer = new ReducerMap<Record<number, Task>>({})
  .watch(taskActions.add, (state, task: Task) => ({ ...state, [task.id]: task }))
  .watch(taskActions.patch, (state, id: number, task: Partial<Task>) => {
    const originTask = state[id] || {};
    return { ...state, [id]: { ...originTask, ...task } };
  })
  .toReducer();

const listReducer = new ReducerMap<number[]>([])
  .watch(taskActions.add, (state, task: Task) => [...state, task.id])
  .toReducer();

export const reducers = combineReducers({
  data: dataReducer,
  list: listReducer,
});
```