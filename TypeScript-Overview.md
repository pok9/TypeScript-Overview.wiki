# เริ่มต้นกับ TypeScript

## TypeScript คืออะไร

## การติดตั้งและใช้งาน TypeScript

## tsconfig.json

# Basic Types

## Primitive Data Types

## Literal Types

## Strict Null Checks

## ชนิดข้อมูล any และ unknown

## ชนิดข้อมูล void และ never

## Type Assertions

# Composition/Compound Types

## Array

## Tuples และ Labeled Tuples

## Enums

## Interfaces

## Extending Interfaces

## Readonly และ Optional Properties

## Type Alias

## Excess Property Checks

## ฟังก์ชันและการจัดการชนิดข้อมูล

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
type verticalAlignment = 'top' | 'middle' | 'bottom';
type horizontalAlignment = 'left' | 'center' | 'right';

// type Alignment = 
//     | 'top-left'
//     | 'top-center'
//     | 'top-right'
//     | 'middle-left'
//     | 'middle-center'
//     | 'middle-right'
//     | 'bottom-left'
//     | 'bottom-center'
//     | 'bottom-right'

type Alignment = `${verticalAlignment}-${horizontalAlignment}`
```
<img width="797" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/fc0647fc-25e1-49d6-805f-ebda3d41800c">

## Union Types

เครื่องหมาย union | สื่อความหมายว่าหรือ ตัว union type ใช้ควบคู่กับตัว type alias เพื่อสร้าง  Type ใหม่
แล้วบอกว่า Type ใหม่นี้สามารถเป็นชนิดข้อมูลใดได้บ้าง   

```typescript
type Printable = string | string[]

const text: Printable = 'my message';

function format(thing: Printable): string {
    if (Array.isArray(thing)) return thing.join(', ');

    return thing;
}

format(['Hello', 'World']); // "Hello, World"
format('hi'); // "hi"
```

```typescript
interface Human {
    name: string;
    talk: () => void;
}

interface Cat {
    name: string;
    walk: () => void;
    meow: () => void;
}

const person: Human | Cat = {
    name: 'Somchai',
    talk() {
        console.log('Talking...');
    },
};
```
## Discriminated Unions
```typescript
interface Triangle {
    type: 'triangle';
    base: number;
    height: number;
}

interface Regtangle {
    type: 'regtangle';
    width: number;
    height: number;
}

interface Circle {
    type: 'circle';
    radius: number;
}

type Shape = Triangle | Regtangle | Circle;

function assertNever(x: never): never {
    throw new Error('Unexpected value. Should have been never.');
}

function area(s: Shape) {
    switch (s.type) {
        case 'circle':
            return Math.PI * s.radius ** 2;
        case 'triangle':
            return 0.5 * s.height * s.base;
        case 'regtangle':
            return s.width * s.height;
        default:
            return assertNever(s)
    }
}

area({ width: 20, height: 10, type: 'regtangle' })
```

## Intersection Types

```typescript
interface Identity {
    id: number;
    name: string;
}

interface Contact {
    email: string;
    phone: string;
    address: string;
}

type Employee = Identity & Contact // <-- &

const somchai: Employee = {
    id: 11001,
    name: 'Somchai',
    email: 'somchai@haha.com',
    phone: '082-111-1111',
    address: '111/11',
}
```
## keyof
```typescript
interface Person {
    name: string;
    age: number;
    address: string;
}

// type PersonKeys = 'name' | 'age' | 'address';
type PersonKeys = keyof Person;

// type PersonAgeType = number;
type PersonAgeType = Person['age'];

// type PersonValues = string | number;
type PersonValues_1 = Person['name' | 'age' | 'address'];
// ใช้แบบ keyof ก็ได้
type PersonValues_2 = Person[keyof Person];

// ลองใช้งาน keyof
const person: Person = {
    name: 'Somchai',
    age: 24,
    address: '111/11'
}

function printValue(key: keyof Person) {
    console.log(person[key])
}

printValue("name") // "Somchai"
printValue("age") // 24
printValue("address") // "111/11"
```

## Indexable Types

```typescript
interface States {
    [state: string]: boolean;
}

const states: States = { enables: true, readable: true } 
```

ทำไม่ได้ key ต้องเป็น string, value ต้องเป็น boolean

<img width="978" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/5db8b577-6290-45c8-8578-a012135fc55b">

ทำได้    
<img width="454" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/d25ce85b-ce33-4703-b022-887afeb9dc05">

## Mapped Types

```typescript

interface Course {
    title: string;
    credit: number;
}

---------------------------------------------------
// type CourseReadOnly = {
//     readonly title: string;
//     readonly credit: number;
// }
type CourseReadOnly = {
    readonly [K in keyof Course]: Course[K];
}
---------------------------------------------------

// type CourseReadOnlyWithSemaster = {
//     readonly title: string;
//     readonly credit: number;
//     semaster: string;
// }
type CourseReadOnlyWithSemaster1 = CourseReadOnly & { semaster: string };
// หรือ
type CourseReadOnlyWithSemaster2 = {
    readonly [K in keyof Course]: Course[K];
} & { semaster: string };
---------------------------------------------------

// type CourseOptional = {
//     title?: string;
//     credit?: number;
// }
type CourseOptional = {
    [K in keyof Course]?: Course[K];
}
---------------------------------------------------

// type CourseReadOnlyRequired = {
//     readonly title: string;
//     readonly credit: number;
// }
type CourseReadOnlyRequired = {
    readonly [K in keyof CourseOptional]-?: Course[K]
}

```

## Key Remapping

```typescript
type Person = {
    name: string;
    age: number;
};

// type PersonSubscribers = {
//     nameChanged: (key: "name", value: string) => void;
//     ageChanged: (key: "age", value: number) => void;
// }
type PersonSubscribers = {
    [K in keyof Person as `${K}Changed`]: (key: K, value: Person[K]) => void;
}
```

-----
## ข้อแตกต่างระหว่าง Type Alias กับ Interfaces

```typescript
interface Person {
    name: string;
    age: number;
    gender: string;
}

type Person = {
    name: string;
    age: number;
    gender: string;
}
```

interface ใช้ extends 
type alias ใช้ intersection
```typescript
interface Website {
    url: string;
}

interface Article {
    title: string;
    content: string;
}

interface BlogPost extends Website, Article {
    view: number;
}

//--------------------------------------------------------

type Website = {
    url: string;
}

type Article = {
    title: string;
    content: string;
}

type BlogPost = Website & Article & {
    view: number;
};
```
interface สามารถ ขยายความสามารถบนตัวมันเองได้
```typescript
interface Person {
    name: string;
    age: number;
}

interface Person {
    gender: string;
}

const person: Person {
    name: 'Somchai',
    age: 24,
    gender: 'male',
}
// ---------------------------------------------
type Person {
    name: string;
    age: number;
}

// Duplicate identifier 'Person'.
type Person {
    gender: string;
}
```
interface สร้างการทำงาน map type เหมือนกับ type alias  ไม่ได้
```typescript
interface Course {
    title: string;
    credit: number;
}


type CourseReadOnly = {
    readonly [K in keyof Course]: Course[K];
}
```

# Classes

## Classes

```typescript
// const somchai = {
//     name: 'Somchai',
//     age: 24,
//     printDetails() {
//         console.log('name:', this.name, 'age:', this.age);
//     },
// };

// const somsree = {
//     name: 'Somsree',
//     age: 18,
//     printDetails() {
//         console.log('name:', this.name, 'age:', this.age);
//     }
// };

class Person {
    name: string;
    age: number;

    constructor(name: string, age: number) {
        this.name = name;
        this.age = age;
    }

    // method
    printDetails() {
        console.log('name:', this.name, 'age:', this.age);
    }
}

const somchai = new Person('Somchai', 24)

somchai.name;
somchai.age;
somchai.printDetails()
const somsree = new Person('Somsree', 18)
```

```typescript
// เมื่อไหร่ที่ class มีข้อมูล ข้อมูลนั้นจะจัดเก็บแยกในแต่ละ object
// แต่ถ้า class มีส่วนของ method ส่วนของ method นั้นจะจัดเก็บแยก และมีอยู่แค่ตัวเดียว 
// เมื่อไหร่ที่ object ทำการเรียก method ก็จะเป้นการเรียก method ที่แชร์ร่วมกัน
somchai                 somsree
name: 'Somchai'         name: 'Somsree'
age: 24                 age: 18
printDetails            printDetails
     |                       |
     |                       |
            printDetails
```

อีกตัวอย่าง   

```typescript
class BankAccount {
    static interesRate = 3.5;
    balance: number;

    constructor(balance: number) {
        this.balance = balance;
    }

    getInterest() {
        return this.balance * BankAccount.interesRate;
    }
}

const myAcc1 = new BankAccount(20);
const myAcc2 = new BankAccount(30);
myAcc1.balance; // 20
myAcc1.getInterest(); // 70
```

ในส่วน object ใดที่สร้างขึ้นมา ค่าข้อมูลจะจัดเก็บอยู่ใน object
แต่ส่วนของ method จะใช้งานแชร์ร่วมกันในทุกๆ object เพราะฉะนั้น method จะมีอยู่แค่ตัวเดียว
สำหรับค่าข้อมูลที่เป็น property หรือ function ถ้าเติม static เข้าไปนำหน้า สิ่งนั้นก็จะเกิดขึ้นมาเป็นชุดข้อมูลเดียวเช่นเดียวกัน
จะสังเกตเห็นว่าตอนนี้ในส่วนของ interestRate ก็จะมีค่า 3.5 เก็บแยกออกไปข้างนอก ไม่ได้เก็บอยู่ภายใต้ object ใด object นึง
เวลาที่จะเข้าถึงค่าที่เป็น static เราจะต้องเอาชื่อ class ขึ้นต้น อย่างเช่น BankAccount.interesRate
<img width="462" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/7dc2784d-3815-47d1-b8bc-ca5f55866633">


## Inheritance

การสืบทอด หมายความว่า แม่ของเรามีอะไรอยู่ข้างในลูกของเราจะได้รับการสืบทอดสิ่งนั้นมาด้วย

```typescript
class BankAccount {
    balance: number;

    constructor(balance: number) {
        this.balance = balance;
    }

    withdraw(amount: number) {
        if (amount <= this.balance) this.balance -= amount;
    }

    deposit(amount: number) {
        if (amount > 0) this.balance += amount;
    }
}

class SavingAccount extends BankAccount {
    static interestRate = 3.5;
    debitCard: number;

    constructor(balance: number, debitCard: number) {
        super(balance);
        this.debitCard = debitCard;
    }

    getInterest() {
        return this.balance * SavingAccount.interestRate;
    }
}

class FixedAccount extends BankAccount {
    static interestRate = 5;

    constructor(balance: number) {
        super(balance)
    }

    getInterest() {
        if (this.balance < 10_000) return this.balance;
        return this.balance * FixedAccount.interestRate;
    }
}

const myAcc1 = new SavingAccount(1000, 123456);
myAcc1.deposit(100)

console.log(myAcc1.balance) // 1100
```

## Access Modifiers

```typescript
class BankAccount {
    balance: number;

    constructor(balance: number) {
        this.balance = balance;
    }

    withdraw(amount: number) {
        if (amount <= this.balance) this.balance -= amount;
    }

    deposit(amount: number) {
        if (amount > 0) this.balance += amount;
    }
}

class SavingAccount extends BankAccount {
    static interestRate = 3.5;
    debitCard: number;

    constructor(balance: number, debitCard: number) {
        super(balance);
        this.debitCard = debitCard;
    }

    getInterest() {
        return this.balance * SavingAccount.interestRate;
    }
}

class FixedAccount extends BankAccount {
    static interestRate = 5;

    constructor(balance: number) {
        super(balance)
    }

    getInterest() {
        if (this.balance < 10_000) return this.balance;
        return this.balance * FixedAccount.interestRate;
    }
}
```

<img width="444" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/b44b2611-ace4-426e-bb03-1536d2aa8120">       


SavingAccount เปรียบเสมือนเป็นบัญชีของเราเอง เพราะฉะนั้นเราไม่อยากให้คนอื่นซึ่งอยู่ในโลกภายนอกของเรา สามารถที่จะเข้าถึงข้อมูล `debitCard` ของเราได้
เราจึงอยากที่จะให้ การเขาถึงข้อมูล `debitCard` นั้น เกิดขึ้นได้เฉพาะนั้นตัวเราคือ SavingAccount

อย่างเช่น    
<img width="538" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/61b457cb-ccd2-4c3f-a933-38e0f4bfa928">    
ถ้าเกิดมีส่วนใดส่วนหนึ่งของเรา ซึ่งอยู่ภายใต้ SavingAccount สามารถอนุญาตให้เรียก debitCard ได้    

แต่ถ้าเป็นโค้ดโลกภายนอกอย่างเช่น    
<img width="444" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/408dbd61-280d-4d53-bd18-ca15fbdc615f">     
อยู่นอก class เราไม่ควรจะอนุญาตให้สามารถเข้าถึงค่าข้อมูลที่เป็น ความลับแบบนี้ได้      

วิธีการป้องกันไม่ให้โลกภายนอกสามารถเข้าถึงข้อมูล `debitCard` ของเราได้    
<img width="516" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/10b596cc-3d5e-4b20-8b8b-5b4a95c87a3a">    
เราจะต้องทำการเติมสิ่งที่เรียกว่าเป็น `private` เข้าไปนำหน้าจะถือว่าข้อมูลที่เป็น property หรือ method นั้นเป็นแบบ private ถูกซ้อนเอาไว้ ให้สามารถเรียกใช้งานได้เฉพาะใน class และโลกภายนอกไม่สามารถเข้าถึงได้     

ดังนั้นบรรทัด 27    
<img width="530" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/0eb7445f-4666-4d7e-8108-87f15ead55d1">    
อยู่ภายใต้ class ของเราเลยยังสามารถเข้าถึง `this.debitCard` ได้    

แต่ว่าโลกภายนอกของเรา    
<img width="444" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/98bf949c-b401-4a39-a1b6-c0d9111ef336">    
ก็จะไม่สามารถเรียกใช้งาน `debitCard` ได้ เพราะว่า `debitCard` ของเราเป็น private เปรียบเสมือนสถานะการจริง ที่คนภายนอก ไม่ควรจะรู้ข้อมูลของ `debitCard` ของเรานั้นเอง    

เมื่อข้อมูลของ `debitCard` ถูกเรียกอยู่ภายใน class ของเราเอง ในclassของเราอาจจะไปแก้ไขข้อมูลของ `debitCard` ได้อย่างเช่น    
<img width="518" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/07722fd1-bf24-4516-bf73-7c23ad0c19c5">    
แก้เป็น 789 ในลักษณะแบบนี้ ซึ่งในความเป็นจริงไม่ควรที่จะถูกแก้ไขได้    

วิธีป้องกันไม่ให้ถูกแก้ไข เราจะต้องใส่คำว่า `readonly` เพื่อเป็นการบอกอ่านได้อย่างเดียว    
<img width="533" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/c8614247-0deb-405a-bba8-cba376314f96">     
เมื่อเราใส่ `readonly` จะเห็นว่าบรรทัด 27 จะแดงขึ้นมา เพราะว่า `debitCard` ของเราตอนนี้จะสามารถอ่านได้อย่างเดียวเท่านั้น เราไม่สามารถแก้ไขค่าได้   
โดยวิธีการของ `readonly` นั้นจะอนุญาตให้เราเขียนค่าของ `debitCard` ได้แค่ครั้งเดียวเท่านั้น คือใน constructor ถ้าไม่ใช้โค้ดใน constructor จะไม่อนุญาตให้เขียนค่าของ `debitCard` อีกเลย

เราเรียก `interestRate` ได้   
<img width="263" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/6d142cb7-b43f-43ca-b554-f86044edf5b6">   
จริงๆแล้ว `interestRate` หรืออัตราดอกเบี้ย ของสมุดบัญชีเงินฝากที่เป็นออมทรัพย์มันเหมือนกันทุกสมุดบัญชีเงินฝาก เพราะฉะนั้น `interestRate` ไม่ใช่ข้อมูลที่เป็นความรับอะไร เราอยากให้ทุกคนสามารถเข้าถึงค่านี้ได้ แต่เราไม่อยากให้แก้ไขค่าของ `interestRate` หรือว่าค่าของอัตราดอกเบี้ยไปเป็นค่าอื่น

<img width="314" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/baf4c855-f0f6-44ad-a1ee-62235b4307e1">   
ถ้าเราไม่อยากให้ `interestRate` ของ `SavingAccount` ถูกแก้ไข เราต้องไปใส่ readonly เข้าไป

<img width="504" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/6837a647-4d13-4cb6-9bee-27904db07637">   

พาเราใส่ readonly เสร็จจะสังเกตเห็นว่า   
<img width="315" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/4656c51d-6e19-45d7-92f7-0e853f8a0466">    
เราไม่สามารถแก้ไขค่า `interestRate` ได้   

โดยปกติแล้ว property หรือ method อะไรก็ตาม ที่เราไม่ได้มีการเติม private หรือเติมคำอื่นลงไปนำหน้าแท้จริงแล้วจะมีคำว่า public อยู่นำหน้า   
เช่น   
<img width="520" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/c48de91b-f03e-43df-8564-db5d744573a7">   
public ความหมายคือเปิดเผยให้โลกภายนอกสามารถเข้าถึงได้ เพราะฉะนั้นแล้ว `getInterest` ก็เลยถูกเรียกได้จากโลกภายนอก 
<img width="432" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/9da0e0ee-5750-4686-ba3e-dff5a3628178">

มาดูในส่วนของ `balance`   
<img width="525" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/a08d2a4f-e4b3-4472-af81-e9adf53c2009">   

`balance` อยู่ภายใต้ `BankAccount` เราไม่อยากให้โลกภายนอกเข้าถึงค่า `balance` นี้ได้     

เราก็เลยเติมคำว่า private    
<img width="505" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/7c5e714e-ca61-425f-a22f-52be0838a2f1">   

พอเราทำการเติมคำว่า private เสร็จสิ่งที่มันจะเกิดขึ้นก็คือ ในตัวของ class ลูก `SavingAccount` และ `FixedAccount` จะไม่สามารถเขาถึงค่า `balance` ได้เลย   

<img width="502" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/9f2323e4-6569-421c-a10d-a58495d49529">   

<img width="498" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/adc4c1ca-2bec-4a00-b736-bed72cfa1025">   

นั้นเป็นเพราะว่า เมื่อไหร่ที่เติมคำว่า private จะสามารถเข้าถึงค่า นั้นได้เฉพาะภายใต้ class ของมันเท่านั้น   

แต่ถ้าเกิดเราบอกว่า ค่าตัวนี้ต้องการให้ตัวมันเองและ class ลูกเข้าถึงได้แต่ไม่ต้องการให้โลกภายนอกเข้าถึง เราจะต้องใช้คำว่า protected 

<img width="525" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/0bf5ff44-0db3-41f3-b16c-e110d70e11f8">   

เมื่อเราเติมคำว่า protected จะสังเกตเห็นว่า balance สามารถเข้าถึงได้ภายใต้ class ตัวมันเอง

และสามารถเข้าถึงได้ภายใต้ class ลูกที่ทำการ extends ตัวมัน   
<img width="510" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/a5e49c82-f23d-44d7-8f1d-fff140b7d9b2">   
<img width="493" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/280dfd71-9332-4a94-a3fb-5c2463d3958b">   

แต่ว่าถ้าเกิดเรียก `balance` จากโลกภายนอก    
<img width="446" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/90fa38d0-d9ab-4cf5-885e-73c0da130d13">   
จะเกิด error ขึ้นมาทันที  เพราะเราไม่สามารถเข้าถึงค่า `balance` จากโลกภายนอกได้

และนี้คือตัว private, protected, public, แล้วก็ readonly ในส่วนของการประกาศ class


## Parameter Properties

```typescript
class BankAccount {
    // protected balance: number;

    // constructor(balance: number) {
    //     this.balance = balance;
    // }

    //* Parameter Properties ทำงานเหมือนกับที่คอมเมนต์ไว้ด้านบน
    constructor(protected balance: number) {}

    withdraw(amount: number) {
        if (amount <= this.balance) this.balance -= amount;
    }

    deposit(amount: number) {
        if (amount > 0) this.balance += amount;
    }
}

class SavingAccount extends BankAccount {
    static interestRate = 3.5;
    // private readonly debitCard: number;

    // constructor(balance: number, debitCard: number) {
    //     super(balance);
    //     this.debitCard = debitCard;
    // }

    //* Parameter Properties ทำงานเหมือนกับที่คอมเมนต์ไว้ด้านบน
    constructor(balance: number, private readonly debitCard: number) {
        super(balance);
    }

    getInterest() {
        return this.balance * SavingAccount.interestRate;
    }
}

class FixedAccount extends BankAccount {
    static readonly interestRate = 5;

    constructor(balance: number) {
        super(balance)
    }

    getInterest() {
        if (this.balance < 10_000) return this.balance;
        return this.balance * FixedAccount.interestRate;
    }
}
```

## Abstract Classes

```typescript
// class ต้องใส่ abstract ด้วยเพื่อให้ข้างในใส่ abstract ได้
abstract class BankAccount {
    constructor(protected balance: number) {}

    withdraw(amount: number) {
        if (amount <= this.balance) this.balance -= amount;
    }

    deposit(amount: number) {
        if (amount > 0) this.balance += amount;
    }

    // method นี้จะต้องถูกเขียนในclassลูก
    // และไม่มีส่วนของการ implement ในตัวของแม่
    abstract getInterest(): void;
}

class SavingAccount extends BankAccount {
    static interestRate = 3.5;
   
    constructor(balance: number, private readonly debitCard: number) {
        super(balance);
    }

    getInterest() {
        return this.balance * SavingAccount.interestRate;
    }
}

class FixedAccount extends BankAccount {
    static readonly interestRate = 5;

    constructor(balance: number) {
        super(balance)
    }

    getInterest() {
        if (this.balance < 10_000) return this.balance;
        return this.balance * FixedAccount.interestRate;
    }
}
```

ถ้าไม่ใส่ method getInterest   
<img width="569" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/50721956-e797-46fe-a267-8a0ca5265519">

<img width="582" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/ac16b699-c8b1-4c3f-bd44-8da6301531ff">

class ใดๆที่เป็น abstract class มีข้อจำกกันอยู่อย่างนึงคือ   
class ตัวนั้นไม่มีส่วนของการ implement บางอย่าง    
อย่างเช่น ไม่มีส่วนของการ implement method getInterest   

ดังนั้น class ที่เป็น abstract มันจะไม่สมบูรณ์ในตัวเอง พอไม่สมบูรณ์ในตัวเอง เราเลยไม่สามารถสร้าง object จาก class ที่เป็น abstract ได้ และ abstract class ไม่สมบูรณ์ในตัวมันเอง   
อย่างเช่น   
<img width="546" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/338d513e-f3b8-4c5a-a3ac-7a746a9132d1">


# Generic และ Constraints

## Generic Functions และ Generic Classes

Generic Functions
```typescript
// nomal function
// function last<T>(arr: T[], count: number) {
//     return arr.slice(arr.length - count);
// }

// arrow function
const last = <T>(arr: T[], count: number) => {
    return arr.slice(arr.length - count);
};

// ระบุ type ส่ง generic
last<number>([1, 2, 3, 4, 5], 3); // [3, 4, 5]
last<string>(['A', 'B', 'C', 'D', 'E'], 2) // ['D','E']

// infer type
last([1, 2, 3, 4, 5], 3); // [3, 4, 5]
last(['A', 'B', 'C', 'D', 'E'], 2) // ['D','E']
```

Generic Classes
```typescript
class Stack<T> {
    private items: T[] = [];

    push(item: T) {
        this.items.push(item);
    }

    pop(): T | undefined {
        return this.items.pop();
    }
}

const s = new Stack<number>();
s.push(1);
s.push(2);
s.push(3);

s.pop(); // 3
```

## การใช้ Generic Types กับ Type Aliases และ Interfaces

```typescript
// Interface
interface Dict<T> {
    [key: string]: T
}

// Type Aliases
type Dict<T>  = {
    [key: string]: T
}

function initialize<T>(keys: string[], value: T): Dict<T> {
    return keys.reduce((result, key) => ({ ...result, [key]: value }), {});
}

// { a: 0, b: 0, c: 0 }
const result = initialize(['a', 'b', 'c'], 0);

console.log(result)
```

## Generic Constraints

```typescript
function merge<U extends object, V extends object>(obj1: U, obj2: V) {
    return { ...obj1, ...obj2 };
}

// { name: 'pok', age: 24 }
const result = merge({ name: 'pok'}, { age: 24 });

console.log(result);
```
<img width="644" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/068393c0-5648-4954-8213-122b9afe5906">

## Conditional Types

ในบางกรณีเราต้องการสร้าง type ใหม่ขึ้นมา โดย type ใหม่จะพิจารณาจากเงื่อนไขบางประการที่ทำอยู่บน type เดิม   
อย่างเช่น   
T extends U ? X : Y   
เราอาจจะมี Type เดิมคือ type T เราจะพิจารณาว่า type T เป็น type U มั้ยถ้าเกิด type T เป็น type U เราจะทำการคืนกลับมาเป็น type X แต่ถ้าเกิด type T ไม่ใช่ type U เราจะคืนกลับมาเป็น type Y


```typescript
// T extends U ? X : Y

type NumOrString = string[] | number[] | number | string | undefined;

type ArrayFilter<T> = T extends unknown[] ? T : never;

// type ArrayOnly = string[] | number[] | never | never | never
// ถ้ามี type อื่น union กับ never ก็จะเหลือ
// type ArrayOnly = string[] | number[]
type ArrayOnly = ArrayFilter<NumOrString>;
```

```typescript
const person = {
    name: 'Somchai',
    age: 24,
    getName() {
        return this.name;
    },
    getAge() {
        return this.age;
    },
};

type Person = typeof person;
type FunctionPropKeys<T> = {
    [K in keyof T]: T[K] extends Function ? K : never
}[keyof T]

// type PersonFunctionKeys = "getName" | "getAge"
type PersonFunctionKeys = FunctionPropKeys<Person>
```

## Type Inference

```typescript
type Unpacked<T> = T extends (infer R)[] ? R : T;


// type StringUnpacked = string
type StringUnpacked = Unpacked<string>;

// type StringArrUnpacked = string
type StringArrUnpacked = Unpacked<string[]>;


// type StringArrAndNumberArrUnpacked = string | number
type StringArrAndNumberArrUnpacked = Unpacked<string[] | number[]>;


// type StringArrAndNumberArrAndStringAndNumberUnpacked = string | number
type StringArrAndNumberArrAndStringAndNumberUnpacked = Unpacked<string[] | number[] | string | number>;
```

```typescript
type Swapped<T> = T extends [infer R, infer S] ? [S, R] : never;

// [number, string]
type StringNumberSwapped = Swapped<[string, number]>

// never
type Test = Swapped<string>
```

## Recursive Conditional Types

```typescript
type ArrayItem<T> = T extends (infer U)[] ? ArrayItem<U> : T;

// T => number[][], U => number[]
// T => number[], U => number
// T => number
declare function flatten<T extends unknown[]>(arr: T): ArrayItem<T>[];

// const x1: number[][]
const x1 = [
    [1, 2],
    [3, 4],
]
// const arr1: number[]
const arr1 = flatten(x1); // typeof arr === number[]


// const x2: (string | number)[][]
const x2 = [
    [1, 2],
    [3, '4'],
]
// const arr2: (string | number)[]
const arr2 = flatten(x2);
```

# Utility Types

## Intrinsic String Types   
ชนิดข้อมูลที่มีอยู่แล้วในภาษา TypeScript และเอาไว้จัดการเกี่ยวกับตัว String Literal Types    

```typescript
type T10 = Uppercase<'hello'>; // type T10 = "HELLO"
type T11 = Lowercase<'HELLO'>; // type T11 = "hello"
type T12 = Capitalize<'hello'>; // type T12 = "Hello"
type T13 = Uncapitalize<'Hello'>; // type T13 = "hello"

type T20 = Uppercase<'foo' | 'bar'>; // type T20 = "FOO" | "BAR"
type T21 = Lowercase<'FOO' | 'BAR'>; // type T21 = "foo" | "bar"
type T22 = Capitalize<'foo' | 'bar'>; // type T22 = "Foo" | "Bar"
type T23 = Uncapitalize<'Foo' | 'Bar'>; // type T23 = "foo" | "bar"
```

## Exclude และ Extract

```typescript
type MyExclude<T, U> = T extends U ? never : T

// T = 'name', U = 'name' | 'age'
// T = 'age', U = 'name' | 'age'
// T = 'address', U = 'name' | 'age'

// never | never | 'address'

// type MyAddress = "address"
type MyAddress = MyExclude<'name' | 'age' | 'address', 'name' | 'age'>;

type MyExtract<T, U> = T extends U ? T : never

// type MyNameAndAge = "name" | "age"
type MyNameAndAge = MyExtract<'name' | 'age' | 'address', 'name' | 'age'>;
```

ในภาษา TypeScript มี Exclude กับ Extract ที่เราเรียกใช้งานได้โดยตรง
```typescript
// type MyAddress = "address"
type MyAddress = Exclude<'name' | 'age' | 'address', 'name' | 'age'>;

// type MyNameAndAge = "name" | "age"
type MyNameAndAge = Extract<'name' | 'age' | 'address', 'name' | 'age'>;
```

## NonNullable

```typescript
type MyNonNullable<T> = T extends null | undefined ? never : T;

// type MyNonNull = string | number
type MyNonNull = MyNonNullable<number | string | null | undefined>;
```
ในภาษา TypeScript มี NonNullable ที่เราเรียกใช้งานได้โดยตรง
```typescript
// type MyNonNull = string | number
type MyNonNull = NonNullable <number | string | null | undefined>;
```

## Record

```typescript
type MyRecord<T extends string | number | symbol, U> = {
    [K in T]: U
};

// type MyPerson = {
//     name: string;
//     address: string;
// }
type MyPerson = MyRecord<'name' | 'address', string>;
```

ในภาษา TypeScript มี Record ที่เราเรียกใช้งานได้โดยตรง
```typescript
// type MyPerson = {
//     name: string;
//     address: string;
// }
type MyPerson = Record<'name' | 'address', string>;
```

## ReturnType

```typescript
type MyReturnType<T extends (...args: any) => any> = T extends (...args: any) => infer R ? R : any

type Person = {
    name: string;
    age: number;
};

function get(person: Person, key: keyof Person) {
    return person[key];
}

type Fn = typeof get

// type myGetReturnType = string | number
type myGetReturnType = MyReturnType<Fn>;
```
ในภาษา TypeScript มี ReturnType ที่เราเรียกใช้งานได้โดยตรง
```typescript
type Person = {
    name: string;
    age: number;
};

function get(person: Person, key: keyof Person) {
    return person[key];
}

type Fn = typeof get

// type myGetReturnType = string | number
type myGetReturnType = ReturnType<Fn>;
```

## Parameters

```typescript
type MyParameters<T extends (...args:any) => any>  = T extends (...args: infer P) => any ? P : never;

type Person = {
    name: string;
    age: number;
};

function get(person: Person, key: keyof Person) {
    return person[key];
}

type Fn = typeof get

// type myGetParams = [person: Person, key: keyof Person]
type myGetParams = MyParameters<Fn>;
```

ในภาษา TypeScript มี Parameters ที่เราเรียกใช้งานได้โดยตรง
```typescript
type Person = {
    name: string;
    age: number;
};

function get(person: Person, key: keyof Person) {
    return person[key];
}

type Fn = typeof get

// type myGetParams = [person: Person, key: keyof Person]
type myGetParams = Parameters<Fn>;
```

## Pick และ Omit

```typescript
type Person = {
    name: string;
    age: number;
    address: string;
};

type MyPick<T, K extends keyof T> = {
    [P in K]: T[P];
}

// type MyNameAndAge = {
//     name: string;
//     age: number;
// }
type MyNameAndAge = MyPick<Person, 'name' | 'age'>;



// MyOmit เปรียบเสมือน MyPick<Person, 'address'>
// 1: MyPick<Person, Exclude<keyof Person, 'name' | 'age'>>
// 2: MyPick<Person, Exclude<'name' | 'age' | 'address', 'name' | 'age'>>
// 3: MyPick<Person, 'address'>

type MyOmit<T, K extends keyof T> = MyPick<T, Exclude<keyof T, K>>

// type MyAddress = {
//     address: string;
// }
type MyAddress = MyOmit<Person, 'name' | 'age'>;
```

ในภาษา TypeScript มี Omit ที่เราเรียกใช้งานได้โดยตรง
```typescript
type Person = {
    name: string;
    age: number;
    address: string;
};

// type MyNameAndAge = {
//     name: string;
//     age: number;
// }
type MyNameAndAge = Pick<Person, 'name' | 'age'>;

// type MyAddress = {
//     address: string;
// }
type MyAddress = Omit<Person, 'name' | 'age'>;
```

## Required Partial และ Readonly

```typescript
type Person = {
    name?: string;
    age?: number;
    address?: string;
};

type MyRequired<T> = {
    [K in keyof T]-?: T[K]
}

// type MyRequiredPerson = {
//     name: string;
//     age: number;
//     address: string;
// }
type MyRequiredPerson = MyRequired<Person>
```
ในภาษา TypeScript มี Required ที่เราเรียกใช้งานได้โดยตรง
```typescript
type Person = {
    name?: string;
    age?: number;
    address?: string;
};

// type MyRequiredPerson = {
//     name: string;
//     age: number;
//     address: string;
// }
type MyRequiredPerson = Required<Person>
```

```typescript
type Person = {
    name: string;
    age: number;
    address: string;
};

type MyPartial<T> = {
    [K in keyof T]?: T[K];
};

// type MyPartialPerson = {
//     name?: string | undefined;
//     age?: number | undefined;
//     address?: string | undefined;
// }
type MyPartialPerson = MyPartial<Person>
```

```typescript
type Person = {
    name: string;
    age: number;
    address: string;
};

ในภาษา TypeScript มี Required ที่เราเรียกใช้งานได้โดยตรง
// type MyPartialPerson = {
//     name?: string | undefined;
//     age?: number | undefined;
//     address?: string | undefined;
// }
type MyPartialPerson = Partial<Person>
```

```typescript
type Person = {
    name: string;
    age: number;
    address: string;
};

type MyReadonly<T> = {
    readonly [K in keyof T]: T[K]
}

// type MyReadOnlyPerson = {
//     readonly name: string;
//     readonly age: number;
//     readonly address: string;
// }
type MyReadOnlyPerson = MyReadonly<Person>
```

ในภาษา TypeScript มี Readonly ที่เราเรียกใช้งานได้โดยตรง
```typescript
type Person = {
    name: string;
    age: number;
    address: string;
};

// type MyReadOnlyPerson = {
//     readonly name: string;
//     readonly age: number;
//     readonly address: string;
// }
type MyReadOnlyPerson = Readonly<Person>
```

# Declaration Files

## Definitely Typed

ในกระบวนการพัฒนาซอฟต์แวร์บ่อยครั้งเราไม่ได้เขียนโค้ดเอง แต่เราไปเอา package หรือ library ข้างนอกมาใช้งาน

<img width="901" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/630861c7-6d40-4529-babe-125b5329a422">   
ไม่สามารถหา declaration file module 'lodash' ได้ 

มีหลาย package เวลาเขียนโค้ดเขาเขียนด้วยภาษา JavaScript ซึ่งเรารู้อยู่แล้วว่าภาษา JavaScript ไม่ได้ประกาศ type แบบตรงตัวลงไปเลย 
เวลาเอา package ที่เขียนด้วย JavaScript มาใช้ใน Project TypeScript   TypeScript ก็เลยไม่สามารถขาดเดาได้ว่า function หรือว่า class หรือว่าตัวแปรใดๆ ที่อยู่ภายใต้ package นั้นมีชนิดข้อมูลเป็นอะไร เพราะ TypeScript ทำณจังหวะการ compile มันจะต้องรู้ Type ที่ชัดเจน ตั้งแต่ต้น


<img width="454" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/8839259b-741c-45df-b8af-d552dfe8732c">   

 
มันไม่แนะนำฟังก์ชันอะไรเลย 

<img width="414" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/7191f5c2-1057-42f0-8c8e-9c3d9f4fba51">    


ไม่สามารถรู้ได้เลยว่าจะต้องส่งค่าอะไรเข้าไปบ้าง

<img width="871" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/4033e67c-f4db-4b24-8638-ad267d0fb4d4">   


โปรเจค Definitely Typed เป็นโปรเจคอยู่ใน github เป็นโปรเจครวบรวม Type ของตัว package ต่างๆที่เขียนด้วย JavaScript   

<img width="915" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/10feab94-1e2a-4347-a1fb-9edcc9d2ded4">    

 
ถ้าเรามี package ที่เรากำลังใช้งานอยู่และ package นั้นเขียนด้วย JavaScript และเป็น package ที่มันดัง เพราะฉนั้นเราคาดหวังได้เลยว่ามันจะต้องมี Type ที่ถูกนิยามเอาไว้และให้สามารถเอามาใช้กับตัว TypeScript ได้   

![image](https://github.com/pok9/TypeScript-Overview/assets/47868032/2ff8e0de-4e4e-47df-90cb-a2b468a768f7)    
<img width="501" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/bbed5ca0-589a-4402-a950-53f22217593c">  

   
สังเกตว่า loadash ไม่มีสีแดงขึ้นแล้ว   

<img width="693" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/6b2384ca-94d0-49df-a77f-9b837e2fe1ef">  

 
TypeScript สามารถที่จะแนะนำได้แล้วว่ามี function อะไรบ้าง   

<img width="689" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/4c6ac6c5-38dd-4221-ad82-7162c7064932">     


จะสังเกตเห็นว่า มันสามารถ suggest ทั้งหมดได้แล้ว ว่า last จะต้องส่งค่าอะไรไปบ้าง   


ในบางกรณี ก็จะมี package ที่อาจจะใช้ชื่อที่มี slash ติดมาด้วย     
อย่างเช่น    
<img width="288" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/01bb1b7c-da30-47eb-9661-14f86f4eee24">     


ชื่อ package ของเราจะมี slash ติดมา   

<img width="397" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/359f471c-6adf-460d-93a6-619a639aac73">   

 
ตอนเราทำการติดตั้ง package ไม่มีอะไรแปลกไป เราก็ออกคำสั่ง yarn add ตามปกติ   

<img width="779" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/d4179b56-9240-43a2-a768-6a5c20f1350d">   
  

<img width="150" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/759924a4-a24d-48ae-acce-b422c7693b96">    


<img width="682" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/7d6de953-6cea-4788-987d-180be253d6d9">   
 

package อะไรก็ตามที่มีตัว slash อยู่ข้างใน เวลาที่เราจะต้องทำการ install หรือว่าติดตั้ง Type ของเรา เราจะต้องเปลี่ยน slash เป็นตัว underscore 2ครั้ง    
<img width="358" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/0ba4367a-3a17-4d7a-8776-2f503519a42d">     

<img width="292" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/230c423c-0967-4962-b0c3-ec02cf5ccce6">    

 
เพราะฉนั้น package นี้มี slash อยู่ตรงกลางก็เลยถูกเปลี่ยนเป็น underscore 2ครั้งแล้วติดตั้งด้วยด้วยคำสั่งนี้    

<img width="473" alt="image" src="https://github.com/pok9/TypeScript-Overview/assets/47868032/629baaa2-fe10-4dcc-8a1b-f2e1a4a3d553">      

   
เมื่อทำการติดตั้งเสร็จ ก็จะสามารถใช้งานควบคู่กับ TypeScript ได้เป็นที่เรียบร้อย     


## การประกาศชนิดข้อมูลให้กับ library ด้วยตนเอง

```typescript
```

```typescript
```
