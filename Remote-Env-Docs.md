[![License](https://img.shields.io/badge/License-MIT-blue)](#license)
[![GitHub tag](https://img.shields.io/github/tag/vientorepublic/remote-env?include_prereleases=&sort=semver&color=blue)](https://github.com/vientorepublic/remote-env/releases/)
[![stars - remote-env](https://img.shields.io/github/stars/vientorepublic/remote-env?style=social)](https://github.com/vientorepublic/remote-env)
[![forks - remote-env](https://img.shields.io/github/forks/vientorepublic/remote-env?style=social)](https://github.com/vientorepublic/remote-env)
[![Build](https://github.com/vientorepublic/remote-env/actions/workflows/nodejs.yml/badge.svg)](https://github.com/vientorepublic/remote-env/actions/workflows/nodejs.yml)

# Hello!👋

remote-env is [Dotenv](https://www.npmjs.com/package/dotenv) & System Environment Variables Server/Client for Node.js.

It helps you share environment variables safely and conveniently in a distributed service environment.

# How to install

* npm
```
npm install @vientorepublic/remote-env
```

* yarn
```
yarn add @vientorepublic/remote-env
```

# Example Usage

> [!NOTE]  
> For security purposes, you must specify an encryption method. The plain text method is no longer supported.

* RSA Public Key Encryption

```javascript
// For CommonJS
// const { remoteEnvProvider, remoteEnvClient } = require('@vientorepublic/remote-env');

import { remoteEnvProvider, remoteEnvClient } from '@vientorepublic/remote-env';
import { readFileSync } from 'node:fs';

const publicKey = readFileSync('public_key.pem', 'utf-8');
const privateKey = readFileSync('private_key.pem', 'utf-8');

const server = new remoteEnvProvider();
server.createServer('127.0.0.1', 8080, {
  auth: {
    rsa: {
      publicKey,
    },
  },
});

const client = new remoteEnvClient();
client.connect('127.0.0.1', 8080, {
  auth: {
    rsa: {
      publicKey,
      privateKey,
    },
  },
});

const value = await client.getEnv('TEST');
console.log(value);
```

> [!TIP]
> - Generate rsa 2048bit private key: `openssl genrsa -out private_key.pem 2048`
> - Extract public key from private key: `openssl rsa -in private_key.pem -out public_key.pem -pubout`

* ChaCha20-Poly1305 Encryption

```javascript
// For CommonJS
// const { remoteEnvProvider, remoteEnvClient } = require('@vientorepublic/remote-env');

import { remoteEnvProvider, remoteEnvClient } from '@vientorepublic/remote-env';
import { readFileSync } from 'node:fs';

const key = Buffer.from(readFileSync('secretkey'));

const server = new remoteEnvProvider();
server.createServer('127.0.0.1', 8080, {
  auth: {
    key,
  },
});

const client = new remoteEnvClient();
client.connect('127.0.0.1', 8080, {
  auth: {
    key,
  },
});

const value = await client.getEnv('TEST');
console.log(value);
```

> [!TIP]
> - Generate ChaCha20-Poly1305 32byte key: `openssl rand 32 > secretkey`

# License

This project is released under the MIT License.
