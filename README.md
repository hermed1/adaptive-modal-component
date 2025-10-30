# Adaptive Modal Component

A flexible and customizable confirmation modal component for React applications. It provides a simple way to display confirmation dialogs, popups, and alerts with various configurations.

## Installation

```bash
npm install adaptive-modal-component
```

You also need to have `react` and `react-icons` installed as peer dependencies.

```bash
npm install react react-dom react-icons
```

## Usage

Here is a basic example of how to use the `ConfirmationModal`.

```jsx
import React, { useState } from 'react';
import ConfirmationModal from 'adaptive-modal-component';
import 'adaptive-modal-component/ConfirmationModal.css';

function App() {
  const [isModalOpen, setModalOpen] = useState(false);

  const handleConfirm = () => {
    console.log('Confirmed!');
    setModalOpen(false);
  };

  return (
    <div>
      <button onClick={() => setModalOpen(true)}>Open Modal</button>
      <ConfirmationModal
        isOpen={isModalOpen}
        onClose={() => setModalOpen(false)}
        title="Confirmation"
        tone="success"
      >
        <p>Your action was successful!</p>
        <button onClick={handleConfirm}>OK</button>
      </ConfirmationModal>
    </div>
  );
}

export default App;
```

## Props

The component accepts the following props to customize its behavior and appearance:

| Prop             | Type      | Default     | Description                                                                              |
| ---------------- | --------- | ----------- | ---------------------------------------------------------------------------------------- |
| `isOpen`         | `boolean` | `false`     | **Required.** Controls the visibility of the modal.                                      |
| `onClose`        | `function`| `undefined` | **Required.** Function called when the modal needs to be closed (e.g., by ESC key, close button, or overlay click). |
| `title`          | `string`  | `undefined` | The title displayed at the top of the modal.                                             |
| `children`       | `node`    | `undefined` | The content to be rendered inside the modal body. Can be any valid React node.           |
| `size`           | `string`  | `'md'`      | Defines the width of the modal. Can be `'sm'`, `'md'`, or `'lg'`.                         |
| `tone`           | `string`  | `'success'` | Sets the modal's tone, affecting the icon and its color. Can be `'success'`, `'info'`, `'warning'`, or `'danger'`. |
| `textAlign`      | `string`  | `'center'`  | Aligns the text and content inside the modal. Can be `'left'`, `'center'`, or `'right'`. |
| `showIcon`       | `boolean` | `true`      | If `true`, displays an icon corresponding to the `tone`.                                 |
| `closeOnOverlay` | `boolean` | `false`     | If `true`, allows closing the modal by clicking on the semi-transparent background.      |
| `closeOnEsc`     | `boolean` | `true`      | If `true`, allows closing the modal by pressing the 'Escape' key.                        |
| `scrollLock`     | `boolean` | `true`      | If `true`, prevents the background page from scrolling when the modal is open.           |

## Styling

To use the default styling, you must import the CSS file:

```jsx
import 'adaptive-modal-component/ConfirmationModal.css';
```

You can override the styles by targeting the CSS classes defined in `ConfirmationModal.css`. The main classes are:
- `.confirmationModal` (overlay)
- `.confirmationModal__card` (the modal itself)
- `.confirmationModal__header`
- `.confirmationModal__title`
- `.confirmationModal__content`
- `.confirmationModal__close`
- `.confirmationModal__icon`
