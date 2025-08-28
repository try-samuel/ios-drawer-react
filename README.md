# @try-samuel/ios-drawer-react

A comprehensive, portable, iOS-friendly drawer component for React with smooth animations and gesture support.

## Features

- 🎯 **iOS Optimized**: Built specifically for iOS Safari with proper viewport handling
- 🎨 **Smooth Animations**: Powered by Framer Motion with spring physics
- 👆 **Gesture Support**: Full touch gesture support with momentum scrolling
- ♿ **Accessible**: WCAG 2.1 AA compliant with proper ARIA attributes
- 📱 **Mobile First**: Responsive design with safe area handling
- 🎛️ **Flexible**: Multiple snap points, directions, and customization options
- 🔧 **TypeScript**: Full TypeScript support with comprehensive types

## Installation

```bash
npm install @try-samuel/ios-drawer-react
# or
pnpm add @try-samuel/ios-drawer-react
# or
yarn add @try-samuel/ios-drawer-react
```

## Quick Start

```tsx
import React, { useState } from 'react';
import { 
  Drawer, 
  DrawerTrigger, 
  DrawerContent, 
  DrawerHeader, 
  DrawerFooter 
} from '@try-samuel/ios-drawer-react';

function App() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <Drawer open={isOpen} onOpenChange={setIsOpen}>
      <DrawerTrigger asChild>
        <button>Open Drawer</button>
      </DrawerTrigger>
      
      <DrawerContent>
        <DrawerHeader>
          <h2>Drawer Title</h2>
        </DrawerHeader>
        
        <div className="p-4">
          <p>This is the drawer content!</p>
        </div>
        
        <DrawerFooter>
          <button onClick={() => setIsOpen(false)}>Close</button>
        </DrawerFooter>
      </DrawerContent>
    </Drawer>
  );
}
```

## Components

### Drawer
The main container component that manages the drawer state and behavior.

```tsx
<Drawer
  open={isOpen}
  onOpenChange={setIsOpen}
  direction="bottom"
  snapPoints={["25%", "50%", "90%"]}
  defaultSnapPoint={1}
  dismissible={true}
  modal={true}
>
  {/* Drawer content */}
</Drawer>
```

### DrawerTrigger
The component that triggers the drawer to open.

```tsx
<DrawerTrigger asChild>
  <button>Open Drawer</button>
</DrawerTrigger>
```

### DrawerContent
The main content area of the drawer.

```tsx
<DrawerContent scrollable={true}>
  {/* Your content */}
</DrawerContent>
```

### DrawerHeader
The header section of the drawer.

```tsx
<DrawerHeader>
  <h2>Title</h2>
  <p>Subtitle</p>
</DrawerHeader>
```

### DrawerFooter
The footer section of the drawer.

```tsx
<DrawerFooter>
  <button>Action 1</button>
  <button>Action 2</button>
</DrawerFooter>
```

### DrawerHandle
A draggable handle for resizing the drawer.

```tsx
<DrawerHandle showHandle={true} />
```

## Props

### Drawer Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `open` | `boolean` | - | Controls whether the drawer is open |
| `onOpenChange` | `(open: boolean) => void` | - | Callback when open state changes |
| `direction` | `'bottom' \| 'top' \| 'left' \| 'right'` | `'bottom'` | Direction the drawer opens from |
| `snapPoints` | `SnapPoint[]` | `['25%', '50%', '90%']` | Available snap points |
| `defaultSnapPoint` | `number` | `0` | Default snap point index |
| `dismissible` | `boolean` | `true` | Whether the drawer can be dismissed |
| `modal` | `boolean` | `true` | Whether the drawer is modal |
| `closeOnOutsideClick` | `boolean` | `true` | Close on outside click |
| `closeOnEscape` | `boolean` | `true` | Close on escape key |
| `onSnap` | `(point: number, index: number) => void` | - | Callback when snapping to a point |
| `onDrag` | `(position: number, percentage: number) => void` | - | Callback during drag |

## Styling

The library uses Tailwind CSS classes. Make sure your project has Tailwind CSS configured, or override styles using the `className` prop.

### Custom Styling

```tsx
<DrawerContent className="bg-blue-500 text-white">
  {/* Custom styled content */}
</DrawerContent>
```

## iOS Specific Features

- **Safe Area Handling**: Automatically respects iOS safe areas
- **Viewport Management**: Handles dynamic viewport changes
- **Keyboard Handling**: Responds to keyboard appearance/disappearance
- **Bounce Prevention**: Prevents iOS bounce scrolling
- **Touch Optimization**: Optimized for iOS touch interactions

## Browser Support

- iOS Safari 12+
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## License

MIT

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.