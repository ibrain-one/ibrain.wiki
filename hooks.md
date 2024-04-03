# Hooks Overview

Hooks are a fundamental part of building React applications with the iBrain One platform, offering a way to hook into the platform's features and lifecycle with functional components. The iBrain One ecosystem provides a suite of custom hooks designed to integrate seamlessly with Brainstack, enhancing the development of AI-driven applications.

## Available Hooks

### [useBrainstack](useBrainstack-Hook.md)
- **Purpose**: Integrates Brainstack's state management and event system into React components, enabling global state access and manipulation directly within functional components.

### [useDevtools](useDevtools.md)
- **Purpose**: Connects the application to Redux DevTools, allowing developers to inspect the global state, track actions, and travel through the state history for debugging purposes.

### [useCommunicationManager](useCommunicationManager-Hook.md)
- **Purpose**: Manages WebSocket and other forms of communication, facilitating real-time data exchange and event-driven interactions within the application.

### [useIBrain](useIBrain-Hook.md)
- **Purpose**: Serves as the core hook for integrating conversational AI capabilities, managing dynamic interactions with AI models, and processing user inputs within the application.

### [useSpeech2Text](useSpeech2Text-Hook.md)
- **Purpose**: Converts spoken language into text, enabling voice input functionalities in the application by leveraging the Web Speech API's SpeechRecognition interface.

### [useTaskManager](useTaskManager-Hook.md)
- **Purpose**: Provides advanced task management capabilities, including support for asynchronous tasks with pause, resume, abort, and retry functionalities.

### [useText2Speech](useText2Speech-Hook.md)
- **Purpose**: Synthesizes speech from text inputs, facilitating voice output functionalities in the application by utilizing the Web Speech API's SpeechSynthesis interface.

Each hook is designed with specific functionalities to address different aspects of application development, from state management and AI integration to real-time communication and voice processing. By leveraging these hooks, developers can build more interactive, responsive, and intelligent applications with ease.

For detailed information on how to implement and use these hooks within your projects, please refer to the individual documentation linked above.