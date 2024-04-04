# `useTaskManager` Hook Refactored Specification

## Overview

The `useTaskManager` hook is designed to provide a comprehensive solution for managing both synchronous and asynchronous tasks within React applications. It facilitates advanced task operations such as adding, aborting, and retrieving tasks, alongside monitoring their progress through various states. This hook integrates with a global state management system, offering a structured approach to task lifecycle management and execution tracking.

## Responsibilities

- **Task Management**: Supports adding synchronous and asynchronous tasks, with detailed control over their execution.
- **Task Lifecycle Monitoring**: Tracks tasks through their lifecycle stages: pending, processing, and final states (completed, failed, aborted).
- **Task Retrieval**: Offers methods to retrieve task history and lists of tasks in the queue, supporting pagination.

## Dependencies

- React's `useState`, `useEffect`, `useCallback`.
- Global state management system (e.g., Redux, Context API) for tracking tasks across the application.

## State Management

Manages task states and history, providing insights into task execution and outcomes.

## Methods

### `addAsyncTask(task: Task): void`

Adds an asynchronous task to the queue.

### `addSyncTask(task: Task): void`

Adds a synchronous task to the queue.

### `abortTask(taskId: string): void`

Aborts a task identified by its unique ID.

### `getTaskHistory(limit: number, page: number): TaskHistoryEntry[]`

Retrieves a paginated list of task history entries.

### `getAsyncTaskQueueList(limit: number, page: number): Task[]`

Retrieves a paginated list of asynchronous tasks in the queue.

### `getSyncTaskQueueList(limit: number, page: number): Task[]`

Retrieves a paginated list of synchronous tasks in the queue.

### Task States
This diagram aims to provide a clear visualization of the task lifecycle, capturing the dynamic behavior of tasks as they move through different states in response to events, which is essential for designing and optimizing the task management system.

![](https://cdn-0.plantuml.com/plantuml/dpng/JO_DYeH038JlzHJPwuAli2WBdhqlUsYxWmRxHxep0yFWkq-Zpk0fgO-YAccBcgotuF6bCmUcqHkxD4kKQLRCufWuhFeWnyLcMLLI1F3t_KzDyqC3HoTn0ivbXvrLkJDGevLFHKyG7M38oN8frOqDRrSlqVYBwJU5rREo-v1kJFcgUoE-oWqu6shr4GFiOmVrKBGSNVtm1G00)

### Definitions:
- **Pending**: Represents a task that has been added to the system but hasn't started yet. It transitions back to itself when a task is added.
- **Active**: A composite state representing different stages of task execution:
  - **Processing**: Sub-state indicating the task is in progress.
- **Final**: Represents the final states a task can reach:
  - **Completed**: Task completed successfully.
  - **Aborted**: Task aborted before completion.
  - **Failed**: Task failed for some reason.


```plantuml
@startuml
!theme black-knight
hide empty description


[*] --> Pending

Pending --> Active

state Active {
  state Processing
}


state Final {
  state Completed
  state Aborted
  state Failed
}

Active --> Final

Final --> [*]
@enduml
```

## Task Lifecycle

The lifecycle of a task is linear, starting from `pending`, moving to `processing`, and finally reaching a final state (`completed`, `failed`, `aborted`). During the `processing` phase, tasks may experience timeouts and retries until they are either `completed`, `failed`, or `aborted`.

## TypeScript Types Definition

```typescript
interface Task {
  id: string;
  description: string;
  executeFn: (signal: AbortSignal) => Promise<void>;
  type: 'sync' | 'async';
  status: TaskStatus;
  createdAt: Date;
  updatedAt?: Date;
  completedAt?: Date;
  options: TaskOptions;
}

type TaskStatus = 'pending' | 'processing' | 'completed' | 'failed' | 'aborted';

interface TaskOptions {
  timeout?: number;
  retry?: number;
  onTimeout?: () => void;
  onRetry?: () => void;
  onAbort?: () => void;
}

interface TaskHistoryEntry extends Omit<Task, 'executeFn'> {}

type TaskListResponse = {
  tasks: Task[];
  total: number;
  page: number;
  limit: number;
};
```

## Integration Points

- Utilizes the global state management system for task tracking and updates.
- Employs the `AbortController` API for managing task cancellation.

## Error Handling

Implements error handling strategies for task execution failures, including retries and timeouts, with comprehensive logging for debugging and audit purposes.

## Performance Considerations

Designed for efficiency, minimizing performance impact through optimized state updates and task management practices.

## Examples

```typescript
const TaskComponent = () => {
  const { addAsyncTask, abortTask, getTaskHistory } = useTaskManager();

  const handleAddTask = () => {
    const newTask: Task = {
      id: generateUniqueId(),
      description: 'Fetch data from API',
      executeFn: async (signal) => {
        // Implementation of fetch operation
      },
      type: 'async',
      status: 'pending',
      createdAt: new Date(),
      options: {
        timeout: 5000,
        retry: 2,
        onAbort: () => console.log('Task aborted'),
      },
    };

    addAsyncTask(newTask);
  };

  return (
    <div>
      <button onClick={handleAddTask}>Add Async Task</button>
      {/* Additional UI elements for task management */}
    </div>
  );
};
```

## Conclusion

The `useTaskManager` hook offers a robust framework for task management within React applications, providing detailed control over task execution and lifecycle. By leveraging TypeScript for strong typing and integrating with global state management, it ensures a reliable and efficient system for handling both synchronous and asynchronous tasks.
