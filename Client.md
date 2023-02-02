> **Note** <br>
> It is incomplete and may be incorrect. If you like, contribute and improve the pphjs experience!

# Hosting
## all()
**Returns:** A list of all hosted products for this account

**Usage:**
```typescript
const [ servers, error ] = client.hostings.all()
```

## details()
**Parameters:**
- id: Number
- - The unique identifier of the hosted product

**Returns:** Returns all details of a hosted product

**Usage:**
```typescript
const [ details, error ] = client.hostings.details(id)
```

## invoices()
**Parameters:**
- id: Number
- - The unique identifier of the hosted product

**Returns:** Returns all invoices of a hosted product

**Usage:**
```typescript
const [ invoices, error ] = client.hostings.invoices()
```

## upgrade()
**Parameters:**
- id: Number
- - The unique identifier of the hosted product
- apply: Boolean
- - NOT COMPLETED YET!

**Returns:** ?

**Usage:**
```typescript
const [ result, error ] = client.hostings.upgrade(id, apply)
```

## cancellation()
**Parameters:**
- id: Number
- - The unique identifier of the hosted product
- method: String | null (default null)
- - `refund`, `create`, `revoke` otherwise `null`
- querys: JSON | null (default null)
- - ?

**Returns:** ?

**Usage:**
```typescript
const [ result, error ] = client.hostings.cancellation(id, method, querys)
```

## features()
**Parameters:**
- id: Number
- - The unique identifier of the hosted product

**Returns:** ?

**Usage:**
```typescript
const [ features, error ] = client.hostings.features(id)
```

## actions()
**Parameters:**
- id: Number
- - The unique identifier of the hosted product

**Returns:** ?

**Usage:**
```typescript
const [ actions, error ] = client.hostings.actions(id)
```

## action()
**Parameters:**
- id: Number
- - The unique identifier of the hosted product
- action: String | null (default null)
- - `reboot`, `stop-server` or `start-server` otherwise `null`
- querys: JSON | null (default null)
- - ?

**Returns:** ?

**Usage:**
```typescript
const [ result, error ] = client.hostings.action(id, action, querys)
```