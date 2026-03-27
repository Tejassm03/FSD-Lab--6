# Browser Notifications Implementation Guide

This React app includes a complete implementation of browser push notifications using the Notification API.

## Files Overview

### Core Files

1. **NotificationService.js** (`src/notifications/NotificationService.js`)
   - Core service class for handling notifications
   - Provides static methods for all notification operations
   - Handles browser compatibility checks

2. **NotificationProvider.jsx** (`src/components/NotificationProvider.jsx`)
   - React Context Provider for notifications
   - Provides `useNotification` hook for use across components
   - Makes notification functions available app-wide

3. **NotificationDemo.jsx** (`src/components/NotificationDemo.jsx`)
   - Complete demo component showing all notification features
   - Allows users to enable/disable notifications
   - Provides UI for sending different notification types

4. **NotificationDemo.css** (`src/styles/NotificationDemo.css`)
   - Styling for the notification demo component
   - Responsive design for all screen sizes

## Features

- ✅ Browser compatibility checking
- ✅ Permission request handling
- ✅ Custom notifications with full options
- ✅ Pre-built notification types (success, error, info, warning)
- ✅ Persistent notifications (require user interaction)
- ✅ Auto-closing notifications
- ✅ React Context & Hook integration
- ✅ Easy to use service class

## Quick Start

### 1. Using the Hook in Any Component

```jsx
import { useNotification } from '@/components/NotificationProvider';

function MyComponent() {
  const { notify, success, error, requestPermission } = useNotification();

  const handleAction = async () => {
    // Request permission first if needed
    const permission = await requestPermission();
    
    if (permission === 'granted') {
      success('Action completed!', {
        body: 'This is a success notification'
      });
    }
  };

  return <button onClick={handleAction}>Trigger Notification</button>;
}
```

### 2. Using the Service Directly

```jsx
import NotificationService from '@/notifications/NotificationService';

// Check support
if (NotificationService.isSupported()) {
  // Request permission
  const permission = await NotificationService.requestPermission();
  
  if (permission === 'granted') {
    // Send notification
    NotificationService.success('Success!');
  }
}
```

### 3. Notification Types

#### Success Notification
```jsx
const { success } = useNotification();
success('Operation successful!', {
  body: 'Your action completed without errors'
});
```

#### Error Notification
```jsx
const { error } = useNotification();
error('Something went wrong!', {
  body: 'Please try again later'
});
```

#### Info Notification
```jsx
const { info } = useNotification();
info('Information', {
  body: 'Here is some important information'
});
```

#### Warning Notification
```jsx
const { warning } = useNotification();
warning('Please be careful!', {
  body: 'This action cannot be undone'
});
```

#### Persistent Notification
```jsx
const { notify } = useNotification();
notify('Important!', {
  body: 'This notification requires your interaction',
  requireInteraction: true
});
```

## API Reference

### NotificationService Methods

#### `isSupported()`
Check if the browser supports the Notification API.
- **Returns**: `boolean`

#### `getPermissionStatus()`
Get current notification permission status.
- **Returns**: `'default'`, `'granted'`, `'denied'`, or `'unsupported'`

#### `requestPermission()`
Request permission from the user to send notifications.
- **Returns**: `Promise<string>` - The permission status

#### `notify(title, options)`
Send a custom notification.
- **Parameters**:
  - `title` (string): Notification title
  - `options` (object): Notification options
    - `body` (string): Notification body text
    - `icon` (string): Icon URL
    - `tag` (string): Unique identifier to replace older notifications
    - `requireInteraction` (boolean): Whether notification persists
    - `autoCloseTime` (number): Time in ms before auto-close (default: 5000)
- **Returns**: `Notification` object or `null`

#### `success(message, options)`
Send a success notification.

#### `error(message, options)`
Send an error notification (requires interaction by default).

#### `info(message, options)`
Send an info notification.

#### `warning(message, options)`
Send a warning notification.

### Notification Options

```javascript
{
  body: 'Notification message',           // Body text
  icon: '/icon-url.png',                  // Icon URL
  badge: '/badge-url.png',                // Small notification icon
  tag: 'unique-tag',                      // Replace older notifications with same tag
  requireInteraction: false,              // Persist until user closes
  autoCloseTime: 5000,                    // Auto-close after X ms (0 = never)
  // Standard Notification API options
  dir: 'auto',                            // Text direction: 'auto', 'ltr', 'rtl'
  lang: 'en-US',                          // Language
  silent: false,                          // Silent notification
}
```

## Browser Support

The Notification API is supported in:
- Chrome/Edge 22+
- Firefox 4+
- Safari 6+
- Opera 11+
- Not supported in Internet Explorer

Check support: `NotificationService.isSupported()`

## Permission States

1. **'default'** - User hasn't made a choice yet
   - Action: Show "Enable Notifications" button
   
2. **'granted'** - User allowed notifications
   - Action: Can send notifications directly
   
3. **'denied'** - User blocked notifications
   - Action: Show message, suggest browser settings
   
4. **'unsupported'** - Browser doesn't support API
   - Action: Show fallback message

## Best Practices

1. **Always check permission first**
   - Use `getPermissionStatus()` before sending notifications

2. **Request permission on user action**
   - Request permission only after user clicks a button
   - Don't request automatically on page load

3. **Use appropriate notification types**
   - Success for completed actions
   - Error for failures (with `requireInteraction: true`)
   - Info for general information
   - Warning for important notices

4. **Use tags for grouped notifications**
   - Same tag replaces older notifications
   - Useful for status updates

5. **Provide meaningful titles and bodies**
   - Keep messages concise
   - Include actionable information

6. **Handle errors gracefully**
   - Wrap in try-catch when using async functions
   - Provide fallback UI if notifications not supported

## Examples

### Example 1: Form Submission Notification

```jsx
import { useNotification } from '@/components/NotificationProvider';

function ContactForm() {
  const { success, error, requestPermission } = useNotification();
  const [loading, setLoading] = useState(false);

  const handleSubmit = async (e) => {
    e.preventDefault();
    setLoading(true);
    
    try {
      await submitForm();
      
      const permission = await requestPermission();
      if (permission === 'granted') {
        success('Form submitted successfully!');
      }
    } catch (err) {
      error('Failed to submit form. Please try again.');
    } finally {
      setLoading(false);
    }
  };

  return <form onSubmit={handleSubmit}>...</form>;
}
```

### Example 2: Real-time Updates

```jsx
import { useNotification } from '@/components/NotificationProvider';
import { useEffect } from 'react';

function NotificationListener() {
  const { info } = useNotification();

  useEffect(() => {
    const socket = io();
    
    socket.on('update', (data) => {
      info(`Update: ${data.message}`, {
        tag: 'updates',
        autoCloseTime: 10000
      });
    });

    return () => socket.disconnect();
  }, [info]);

  return null;
}
```

### Example 3: Scheduled Notifications

```jsx
import NotificationService from '@/notifications/NotificationService';

function ScheduleNotification() {
  const scheduleNotification = (message, delay) => {
    setTimeout(() => {
      if (NotificationService.getPermissionStatus() === 'granted') {
        NotificationService.info(message);
      }
    }, delay);
  };

  return (
    <button onClick={() => scheduleNotification('Scheduled reminder!', 5000)}>
      Schedule Notification (5 sec)
    </button>
  );
}
```

## Troubleshooting

### Notifications not showing?

1. Check permission status: `getPermissionStatus()`
2. Verify browser support: `isSupported()`
3. Check browser notification settings
4. Try requesting permission: `requestPermission()`

### Permission denied?

- Check browser notification settings
- User may need to manually enable in browser preferences
- Different browsers have different permission management

### Notifications showing but not persisting?

- Set `requireInteraction: true`
- Increase or set `autoCloseTime` appropriately

## License

MIT - Free to use in any project
