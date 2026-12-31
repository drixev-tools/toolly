# toolly

Lightweight wrappers around functions and promises to:
- Retry functions
- Join functions and run them together

## Install

```bash
npm i @drixev-tools/toolly
```
## Usage
## API Reference

#### # retryFn

##### Description

Retry executing your functions as many times as you want before displaying the error to the user.

```bash
  await retryFn({
    fn: function1, // your function
    retry: 3,
    delay: 1000, // milliseconds
    fnError: (err: any) => { /* handle the error */ }
  })
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `fn` | `function` | **Required**. Your function that will be wrapped to be executes |
| `retry` | `number` | **optional**. number of attempts **by default** 3 times |
| `delay` | `number` | **optional**. ms to wait before continue with the next execution  **by default** 500 ms|
| `fnError` | `function` | **optional**. async function to catch the error and customize it. **Must return a value** |

Result when retryFn is OK

| Result (object) | Type     | Description                |
| :-------- | :------- | :------------------------- |
|`success`|`boolean`| status of the execution **True**
|`result`|`any`| result of your fn

Result when retryFn throw an Error

| Result (object) | Type     | Description                |
| :-------- | :------- | :------------------------- |
|`success`|`boolean`| status of the execution **False**
|`message`|`string`| message of the error **Customizable**
|`code`|`string`| code error "RETRY_ERROR" **Customizable**
|`originalError`|`any`| original error caught

#### # joinFns

##### Description

Join your functions in a container, share args and control the execution.

```bash

    const fn1 = async (shared) => { /* your code */ }
    const fn2 = async (shared) => { /* your code */ }

    await joinFns({
        fns: [fn1, fn2, ...],
        args_shared: {
            arsg1: "A",
            arsg2: "B",
            arsg3: "C",
        },
    })
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `fns` | `functions` | **Required**. Array of functions that will be wrapped to be executes |
| `args_shared` | `number` | **optional**. args to be passed into all functions |

| Result (object) | SubProp | Type     | Description                |
| :-------- | :-------- | :------- | :------------------------- |
| `execute`| | `function` | execute function
| `status` | `isCompleted`|`boolean`| status of the container, true when all functions were executed
| |`isError`|`boolean`| status error, true if joinFns throw error
| |`message`|`string`| original message error caught
| |`fnsStatus`|`any`| status of the all functions

## Usage/Examples

#### # retryFn
```javascript
const { retryFn } = require('@drixev-tools/toolly');

const fn1 = async () => {
    // your code
    throw { code: "NETWORK", message: "cancel" }
}

const fn2 = async () => {
    try {
        // your code
        throw new Error("Something was wrong in test2");
    }
    catch (e) {
        throw e;
    }
}

const fn3 = () => async () => {
    // your code
    throw new Error("Something was wrong in test3");
}

const result = await retryFn({
        fn: fn1,
        retry: 4, // four times
        delay: 1000, // 1 second
        fnError: async (e) => {
            // "Error callback executed";
            await new Promise(resolve => setTimeout(resolve, 1000));
            return { customProp: true };
        }
    });

```

#### # joinFns
```javascript

const { joinFns } = require('@drixev-tools/toolly');

const fn1 = async (arg_shared) => { 
    // your code
};

const fn2 = async (arg_shared) => {
    // your code
    throw Error("Don't start middleware 3");
};

const fn3 = async (arg_shared) => {
    // your code
    throw { code: "01", message: "Don't start middleware 3" } ;
};

const run = joinFns({
        fns: [fn1, fn2, fn3],
        args_shared: {
            arsg1: "A",
            arsg2: "B",
            arsg3: "C",
        }
    });

// EXECUTE
run.execute();

// CHECK
run.status;

```
## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## 📄 License
This project is licensed under the [MIT License](LICENSE) © [drixev](https://github.com/drixev)
