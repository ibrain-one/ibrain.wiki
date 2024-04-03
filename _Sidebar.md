# iBrain One Documentation

Welcome to the iBrain One Documentation. This guide provides a comprehensive overview of the iBrain One platform, including its architecture, core functionalities, and how to leverage its features for building intuitive, AI-driven applications.

- [Introduction](Introduction)
- **Application Architecture**
  - [High-Level Architecture](Application-High-Level-Architecture)
  - [File Structure](Application-File-Structure)
  - [Macro Awareness](Application-Macro-Awareness)

- **Brainstack Framework**
  - **Overview**
    The Brainstack Framework is a suite of packages designed to enhance application development with iBrain One, providing essential tools for state management, event handling, logging, and more. Each package is tailored to integrate seamlessly with the iBrain One ecosystem, ensuring developers have access to powerful, modular tools for building scalable, maintainable applications.
  - **Packages**
    - **@brainstack/react**
      - [GitHub Repository](https://github.com/Infinisoft-inc/public/tree/ab88f9a669b12d6aac9b6f720a9f42b32f1684a4/Packages/%40brainstack/react)
      - [npm Package](https://www.npmjs.com/package/@brainstack/react)
      - [Documentation](brainstack_react.md)
    - **@brainstack/state**
      - [GitHub Repository](https://github.com/Infinisoft-inc/public/tree/ab88f9a669b12d6aac9b6f720a9f42b32f1684a4/Packages/%40brainstack/state)
      - [npm Package](https://www.npmjs.com/package/@brainstack/state)
      - [Documentation](brainstack_state.md)
    - **@brainstack/hub**
      - [GitHub Repository](https://github.com/Infinisoft-inc/public/tree/ab88f9a669b12d6aac9b6f720a9f42b32f1684a4/Packages/%40brainstack/hub)
      - [npm Package](https://www.npmjs.com/package/@brainstack/hub)
      - [Documentation](brainstack_hub.md)
    - **@brainstack/store**
      - [GitHub Repository](https://github.com/Infinisoft-inc/public/tree/ab88f9a669b12d6aac9b6f720a9f42b32f1684a4/Packages/%40brainstack/store)
      - [npm Package](https://www.npmjs.com/package/@brainstack/store)
      - [Documentation](brainstack_store.md)
    - **@brainstack/log**
      - [GitHub Repository](https://github.com/Infinisoft-inc/public/tree/ab88f9a669b12d6aac9b6f720a9f42b32f1684a4/Packages/%40brainstack/store) *(Note: This link is the same as @brainstack/store, please verify.)*
      - [npm Package](https://www.npmjs.com/package/@brainstack/log)
      - [Documentation](brainstack_log.md)

- **Hooks**
  - [useBrainstack](useBrainstack-Hook): Leverages `@brainstack/react` for global state and event management within React components.
  - [useCommunicationManager](useCommunicationManager-Hook): Manages WebSocket and other forms of communication, utilizing `@brainstack/hub` for event-driven interactions.
  - [useIBrain](useIBrain-Hook): Integrates conversational AI capabilities, closely working with `@brainstack/state` for context awareness.
  - [useSpeech2Text](useSpeech2Text-Hook): Converts spoken language into text, powered by `@brainstack/store` for seamless state updates.
  - [useTaskManager](useTaskManager-Hook): Manages asynchronous tasks, using `@brainstack/log` for execution logging.
  - [useText2Speech](useText2Speech-Hook): Synthesizes speech from text inputs, integrating with `@brainstack/react` for reactive voice responses.

- **Tool**
  - [Specification](Tool-Specification)

- **Use Cases**
  - [Summary](Use-Cases-Summary)

- **Scenarios**
  - [User Verifies iBrain's Presence](S001-Scenario-User-Verifies-iBrain's-Presence)
  - [Dynamic Contextual Inquiry with iBrain](S002-Scenario-Dynamic-Contextual-Inquiry-with-iBrain)

