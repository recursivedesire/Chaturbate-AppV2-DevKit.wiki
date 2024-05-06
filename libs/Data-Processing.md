# Data Processing Library

## Overview

This library offers robust, efficient solutions for data encoding, decoding, hashing, and secure authentication. It is tailored for developers creating live chat extensions and other web applications. Our aim is to combine ease of use with high-performance algorithms to ensure data integrity and security without compromising speed.

## Features

### Base64 Encoding/Decoding
- **Description**: Fast and reliable methods to convert data to and from Base64 format, optimized for handling large volumes of data efficiently. This ensures compatibility and ease of use in data transmission over the web.
- **Usage**: Ideal for embedding images or other media in JSON, XML, or HTML documents.

### DJB2 Hashing
- **Description**: Implements the DJB2 algorithm, enhanced with a radix of 36 to generate concise, non-predictable hash codes. Provides a lightweight solution that integrates seamlessly with existing systems.
- **Usage**: Quick look-ups and data integrity checks, enhancing data retrieval operations and ensuring the integrity of stored data.

### Custom Authentication Algorithm (HMAC-SHA256 Based HOTP-TOTP)
- **Description**: A novel authentication mechanism combining HMAC-SHA256 with HOTP (using a PRNG counter) and TOTP (based on timestamp). This setup ensures secure, verifiable, and non-replayable one-time passwords, ideal for environments requiring offline capabilities or limited connectivity.
- **Usage**: Secure user actions and verify identities in disconnected systems. Particularly useful for confirming user subscriptions and actions in real-time applications without external service dependencies.

## Usage Examples

Here are some examples of how to use the library:

```javascript
import { Base64, djb2Hash } from './libs/DataProcessing';

// Example of Base64 Encoding
console.log(Base64.encode('Hello World')); // Outputs: SGVsbG8gV29ybGQ=

// Example of Base64 Decoding
console.log(Base64.decode('SGVsbG8gV29ybGQ=')); // Outputs: Hello World

// Example of DJB2 Hashing
console.log(djb2Hash('Hello World')); // Outputs: xfy7wf
```
