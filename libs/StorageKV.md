# StorageKV Library

An advanced wrapper for key-value storage, implementing namespaces, skip lists, and map interfaces to enhance data manipulation and querying efficiency. This library simplifies interaction with a generic key-value API through an abstraction layer that introduces structured data handling capabilities.

## Features
- **Namespaces for Isolation**: Utilize namespaces to segment data logically.
- **Skip List Implementation**: Fast indexing and retrieval through an integrated skip list.
- **Map Interface**: Simplified object mapping to store structured data.
- **Iterators for Traversal**: Iterate over entries efficiently with built-in iterator support.
- **List Handling**: Manage lists within the KV store with methods to handle indices automatically.
- **Robust Error Handling**: Includes comprehensive error management to prevent and inform of misuse or edge cases.

## Usage

### Basic Operations

```javascript
const storage = new StorageKV('namespace');

// Set a value
storage.set('key', { item: 'value' }, true); // Using JSON for value storage

// Get a value
const item = storage.get('key', {}, true); // Pass true to parse the JSON stored data

// Remove a value
storage.remove('key');

// Clear all values in the namespace
storage.clear();
```

### Iterators

```javascript
const iterator = storage.iter('', true); // Create an iterator, pass true to treat values as JSON

while (iterator.next()) {
    console.log(iterator.key(), iterator.value()); // Outputs keys and their corresponding values
}
```

### List Handling

```javascript
const list = storage.list('listKey', true);

// Add items to the list
list.add({ id: 1, text: 'First item' });
list.add({ id: 2, text: 'Second item' });

// Get an item from the list
const firstItem = list.get(0);

// Remove an item from the list
list.remove(1);

// Get all items
const items = list.getAll();

// Clear the list
list.clear();
```

### Map Handling

```javascript
const map = storage.map('mapKey', 'id');

// Set an item in the map
map.set({ id: '123', value: 'Hello World' });

// Get an item from the map
const value = map.get('123');

// Remove an item from the map
map.remove('123');

// Clear the map
map.clear();
```
