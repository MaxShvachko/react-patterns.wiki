A simple example of implementing the Observer pattern using React with TypeScript. In this example, we'll have a subject component that maintains a state, and observer components that subscribe to changes in that state.

Let's create a `Subject` component:

```tsx
import React, { useState } from 'react';

type Observer = () => void;

interface SubjectProps {
  children: React.ReactNode;
}

interface SubjectState {
  data: string;
  observers: Observer[];
}

const SubjectContext = React.createContext<SubjectState | undefined>(undefined);

const Subject: React.FC<SubjectProps> = ({ children }) => {
  const [state, setState] = useState<SubjectState>({
    data: 'Initial data',
    observers: [],
  });

  const addObserver = (observer: Observer) => {
    setState((prev) => ({ ...prev, observers: [...prev.observers, observer] }));
  };

  const removeObserver = (observer: Observer) => {
    setState((prev) => ({
      ...prev,
      observers: prev.observers.filter((obs) => obs !== observer),
    }));
  };

  const notifyObservers = () => {
    state.observers.forEach((observer) => observer());
  };

  const setData = (newData: string) => {
    setState((prev) => ({ ...prev, data: newData }));
    notifyObservers();
  };

  const contextValue: SubjectState = {
    data: state.data,
    observers: state.observers,
  };

  return (
    <SubjectContext.Provider value={contextValue}>
      {React.Children.map(children, (child) =>
        React.cloneElement(child as React.ReactElement, {
          addObserver,
          removeObserver,
          setData,
        })
      )}
    </SubjectContext.Provider>
  );
};

export default Subject;
export { SubjectContext };
```

Now, let's create an `ObserverComponent`:

```tsx
import React, { useContext, useEffect } from 'react';
import { SubjectContext } from './Subject';

interface ObserverComponentProps {
  render: (data: string) => React.ReactNode;
}

const ObserverComponent: React.FC<ObserverComponentProps> = ({ render }) => {
  const { addObserver, removeObserver, data } = useContext(SubjectContext);

  useEffect(() => {
    const observer = () => {
      console.log('Data has changed!');
      // You can perform any action here when the data changes
    };

    addObserver(observer);

    return () => {
      removeObserver(observer);
    };
  }, [addObserver, removeObserver]);

  return <>{render(data)}</>;
};

export default ObserverComponent;
```

Now, you can use these components in your main App:

```tsx
import React from 'react';
import Subject from './Subject';
import ObserverComponent from './ObserverComponent';

const App: React.FC = () => {
  return (
    <Subject>
      <ObserverComponent render={(data) => <div>Data: {data}</div>} />
      <ObserverComponent render={(data) => <p>Data: {data}</p>} />
      <button
        onClick={() => {
          // Simulate changing the data in the Subject
          setData('New Data');
        }}
      >
        Change Data
      </button>
    </Subject>
  );
};

export default App;
```

This is a basic example of implementing the Observer pattern in React with TypeScript. The `Subject` component maintains the state, and the `ObserverComponent` components subscribe to changes in that state. When the data changes, all subscribed observers are notified.