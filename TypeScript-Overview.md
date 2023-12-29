## Function Overloading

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

## Type Guards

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
## const assertions    
`แบบที่ 1`   
```typescript
const theme = {
    colors: {
        amethyst: '#9b59b6' as const,
        carrot: '#e672e22' as const,
    },
};
```
<img width="755" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/d397cb73-6f19-4dbb-8e39-27acfcd7488a">

`แบบที่ 2`   
ใส่ const assertions ในครั้งเดียว
```typescript
const theme = {
    colors: {
        amethyst: '#9b59b6',
        carrot: '#e672e22',
    },
} as const;
```

<img width="769" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/f2a6c4d7-7f65-4379-b982-0763f2962193">

ความแตกต่าง`แบบที่ 1` กับ `แบบที่ 2`

`แบบที่ 1` 
ไม่มี read only    
<img width="379" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/2302f1d4-8ed7-4e00-b8d8-1f69930cf878">

`แบบที่ 2` 
มี read only      
<img width="460" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/e01fd090-7cac-4146-9eda-c71a678bb171">

# Advanced Types
## Template Literal Types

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
```typescript
```
