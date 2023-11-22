The new GOSQAS backend is implemented with [Azure Functions](https://azure.microsoft.com/en-us/products/functions/). This wiki page describes how to interact with this backend via TypeScript. 

> Note, there is a test deployment of this backend, but any provenance data published to this endpoint will be destroyed prior to release of GOSQAS 2.0.

The base URL of the test deployment is `https://gosqasbe.azurewebsites.net`

# Device Key

All data stored in the GOSQAS backend is encrypted with an AES-CBC key (128-, 192- and 256-bit key lengths are all supported). The device key is passed as a URL parameter to all the endpoints listed below. The device key is [Base-58 encoded](https://en.wikipedia.org/wiki/Binary-to-text_encoding#Base58) for use as a URL parameter. 

Here is some example code for generating and encoding a 128-bit device key in Typescript using the [WebCrypto API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API) (also available in NodeJS) and the [bs58 package](https://www.npmjs.com/package/bs58).

```ts
export async function makeDeviceKey(): Promise<Uint8Array> {
  const key = await crypto.subtle.generateKey({
    name: "AES-CBC",
    length: 128
  }, true, ['encrypt', 'decrypt']);
  const buffer = await crypto.subtle.exportKey("raw", key);
  return new Uint8Array(buffer).slice();
}

function encodeDeviceKey(key: Uint8Array): string { 
  return bs58.encode(key); 
}
```

# Endpoints

## getProvenance

Relative URL: `/api/provenance/{deviceKey}`
HTTP Verb: GET

This endpoint retrieves the decrypted provenance records for a given device. The device key 

## getAttachement

## postProvenance