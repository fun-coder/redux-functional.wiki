
```typescript
import { default as React } from "react";
import { taskActions } from './task-actions';
import { ContainerAction } from '@qlee/redux-functional';

interface HomeComponentProps {
  addTask?: ContainerAction<typeof taskActions.add>
}

class HomeComponent extends React.Component<HomeComponentProps> {
  ...
}

const mapDispatchToProps = <T extends Action>(dispatch: Dispatch<T>, ): HomePageProps => {
  return {
    addTask: taskActions.add(dispatch),
  }
};
                            
...
```