# @kenzap/k-cloud

Kenzap Cloud essentials. A collection of most frequently used functions used for extension development.

## Installation

```bash
npm install @kenzap/k-cloud
```

## Usage

```javascript
import { getAPI, initHeader, __, toast } from '@kenzap/k-cloud';
```

## API Reference

### Core Functions

#### `getAPI()`
Returns API link from local storage. API can point to different datacenters.

```javascript
const apiUrl = getAPI(); // Returns stored API URL or default EU endpoint
```

#### `getStorage()`
Returns API link of a bucket storage from local storage.

```javascript
const storageUrl = getStorage(); // Returns stored storage URL or default EU endpoint
```

#### `initHeader(response)`
Initiates Kenzap Cloud extension header and related scripts. Verifies user sessions, handles SSO, does cloud space navigation, initializes i18n localization.

```javascript
initHeader({
  header: '<div>Header HTML</div>',
  cdn: 'https://cdn.example.com',
  locale: { /* locale data */ }
});
```

### Internationalization (i18n)

#### `__init(locale)`
Initializes i18n with locale data.

```javascript
__init({
  values: {
    'hello': 'Hello',
    'welcome': 'Welcome %1$'
  }
});
```

#### `__(text, ...params)`
Translates string based on preloaded i18n locale values.

```javascript
__('hello'); // Returns 'Hello'
__('welcome', 'John'); // Returns 'Welcome John'
```

#### `__attr(text, ...params)`
Translates and escapes HTML entities.

```javascript
__attr('<script>alert("test")</script>'); // Returns escaped HTML
```

#### `__src(text, ...params)`
Translates and escapes for src attributes.

```javascript
__src('image.jpg'); // Returns escaped string for src attributes
```

### Utility Functions

#### `attr(text)`
Converts special characters to HTML entities.

```javascript
attr('<script>'); // Returns '&lt;script&gt;'
```

#### `src(text)`
Removes special characters for src attributes.

```javascript
src('image.jpg'); // Returns sanitized string
```

#### `slugify(text, options)`
Converts text to URL-friendly slug.

```javascript
slugify('Hello World!'); // Returns 'hello-world'
```

#### `toast(text)`
Triggers toast notification.

```javascript
toast('Operation completed successfully!');
```

## License

ISC

## Author

Kenzap Pte Ltd
