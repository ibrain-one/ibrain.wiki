# `createToolFactory` Generic Task Factory Abstraction Specification

## Overview

This specification defines the `createToolFactory` function, a TypeScript generic designed to standardize the creation and utilization of "tools" within applications. These tools are modular, reusable functions that perform specific tasks, such as data fetching, information processing, or command execution, and are intended for dynamic invocation by AI models like OpenAI's GPT. The factory ensures that each tool is strongly typed, facilitating seamless integration and interaction within various application segments.

## Responsibilities

- **Dynamic Tool Invocation**: Facilitates the dynamic calling of tools by AI models based on contextual triggers or user inputs.
- **Structured Data Handling**: Ensures each tool processes inputs and returns structured, typed data for easy integration with AI responses and application workflows.
- **Event Broadcasting**: Enables tools to emit events post-execution, allowing for result dissemination or further action within the application ecosystem.

## Dependencies

- **OpenAI SDK**: Essential for the integration with OpenAI's GPT models, enabling sophisticated function calling capabilities.
- **State Management and Event System (e.g., BrainStack)**: Utilized for global state interactions, event handling, and orchestrating communications between tools and other application components.

## State Management

While tools are state-agnostic, they can interact with the application's global state management system to access or modify shared data, leveraging execution outcomes to influence application state transitions.

## Factory Method

### `createToolFactory`

Generates a customizable `createTool` function, encapsulating logic and metadata for tool creation, ensuring adherence to a unified structure and typing.

- **Type Parameters**:
  - `TArgs`: The type of the arguments object the tool function will accept.
  - `TResult`: The type of the result the tool function will return.
- **Parameters**:
  - `defaultOptions`: Optional default configurations for tools instantiated by this factory.
- **Returns**: A configured `createTool` function specific to the provided default options.

## Type Definitions

### `ToolParameters`

Describes expected tool parameters, including type, description, and potential enum values for constrained inputs.

### `ToolFunctionArgs<T>`

Generic interface for tool execution arguments, where `T` represents the argument types.

### `ToolFunction<TArgs, TResult>`

Generic type for a tool's execution function, accepting `TArgs` arguments and returning a `Promise<TResult>`.

### `ToolDefinition<TArgs, TResult>`

Defines a complete tool, including metadata (name, description) and operational logic (parameters, execution function).

```typescript
interface ToolParameters {
  [key: string]: {
    type: string;
    description: string;
    enum?: string[];
  };
}

interface ToolFunctionArgs<T> {
  [key: string]: T;
}

type ToolFunction<TArgs, TResult> = (args: TArgs) => Promise<TResult>;

interface ToolDefinition<TArgs, TResult> {
  name: string;
  description: string;
  parameters: ToolParameters;
  requiredParameters: (keyof ToolParameters)[];
  execute: ToolFunction<TArgs, TResult>;
}
```

## Implementation Example

Creating a tool to fetch weather information:

```typescript
const createTool = createToolFactory();

// Parameters definition for the getWeather tool
const getWeatherParameters: ToolParameters = {
  location: { type: 'string', description: 'Location to fetch the weather for' },
  unit: { type: 'string', description: 'Temperature unit', enum: ['Celsius', 'Fahrenheit'] },
};

// Execution function for the getWeather tool
const getWeatherExecute: ToolFunction<{ location: string; unit: 'Celsius' | 'Fahrenheit' }, string> = async ({ location, unit }) => {
  // Fetch weather data implementation
  return `The weather in ${location} is 75 degrees ${unit}.`;
};

// Instantiating the getWeather tool
const getWeatherTool = createTool(
  'getWeather',
  'Fetches weather information for a given location.',
  getWeatherParameters,
  ['location', 'unit'],
  getWeatherExecute
);
```

This framework provides a robust foundation for integrating dynamic tool invocation capabilities into applications, leveraging AI models for function calling and ensuring structured data processing and event-driven interactions.