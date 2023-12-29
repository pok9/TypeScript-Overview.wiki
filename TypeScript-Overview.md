# Function Overloading

```typescript
function addInt(n: number, m: number): number;
function addInt(n: string, m: string): string;
function addInt(n: unknown, m: unknown): unknown {
    if (typeof n === 'number' && typeof m === 'number') return n + m;
    if (typeof n === 'string' && typeof m === 'string') {
        return `${parseInt(n) + parseInt(m)}`;
    }

    throw new Error('must be the same type');
}

console.log(addInt(1, 2)) // 3
console.log(addInt('3', '4')) // '7'
console.log(addInt(5, '6')) // error
```

# Type Guards

```typescript
type Item = string | number | unknown[];

function truncate(item: Item, length: number): Item {
    // number
    if (typeof item === 'number') {
        return Math.floor(item / 10 ** (length - 1));
    }

    // string || unknown[]
    return item.slice(0, length);
}

console.log(truncate('Hello', 3)); // "Hel"
console.log(truncate(12345, 3)); // 123
console.log(truncate([1, 2, 3, 4, 5], 3)); // [1, 2, 3]
```
เราสามารถสร้างฟังก์ชันพิเศษขึ้นมาได้ ฟังก์ชันนี้จะใช้ในการพิจารณา item ว่าเป็น number หรือไม่
ถ้าเกิด Item เป็น number เราต้องการให้ TypeScript ทราบ ว่าบรรทัดถัดไปที่อยู่ภายใต้ if ของเรา
Item ก็จะเป็น number เช่นเดียวกัน
```typescript
type Item = string | number | unknown[];

function isNumber(item: Item): item is number {
    return typeof item === 'number';
}

function truncate(item: Item, length: number): Item {
    // number
    if (isNumber(item)) {
        return Math.floor(item / 10 ** (length - 1));
    }

    // string || unknown[]
    return item.slice(0, length);
}

console.log(truncate('Hello', 3)); // "Hel"
console.log(truncate(12345, 3)); // 123
console.log(truncate([1, 2, 3, 4, 5], 3)); // [1, 2, 3]
```

```typescript
```

```typescript
```

```typescript
```

```typescript
```

```typescript
```

```typescript
```

```typescript
```

```typescript
```

```typescript
```

```typescript
```

```typescript
```
```typescript
```
```typescript
```
```typescript
```
```typescript
```
