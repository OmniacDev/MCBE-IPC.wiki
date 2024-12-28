## Serialization & Deserialization

### Constants

```ts
const INVALID_START_CODES = [48, 49, 50, 51, 52, 53, 54, 55, 56, 57]
const INVALID_CODES = [
   0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30,
   31, 32, 33, 34, 35, 36, 37, 38, 39, 42, 43, 44, 47, 58, 59, 60, 61, 62, 63, 64, 91, 92, 93, 94, 96, 123, 124, 125, 
   126, 127
]

const sequence_regex = /\?[0-9a-zA-Z.\-]{2}|[^?]+/g
const encoded_regex = /^\?[0-9a-zA-Z.\-]{2}$/

const BASE64 = '0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ.-'
```

### Serialization

**Step 1:** JSON.stringify

Serializable argument is converted to a string using JSON.stringify

**Step 2:** SERDE.encode

```ts
export function encode(str: string): string {
    let result = ''
    for (let i = 0; i < str.length; i++) {
        const char = str.charAt(i)
        const char_code = str.charCodeAt(i)
        
        const is_start = (i === 0)
        const is_invalid = INVALID_CODES.includes(char_code)
        const is_invalid_start = INVALID_START_CODES.includes(char_code)
        
        if ((is_start && is_invalid_start) || is_invalid) {
            const encoded = b64_encode(char)
            const padded = encoded.padStart(2, '0')
            const sequence = '?' + padded
            
            result += sequence
        } 
        else result += char
    }
    return result
}
```

1. Iterate over each character in the string

2. If character is in the list of invalid characters, encode it to base-64, padded with `0` to a max length of 2, and prefixed by `?`

    After encoding, these `?XX` strings are called **sequences**.

    <details>
    <summary>b64_encode</summary>
   
    ```ts
    function b64_encode(char: string): string {
       let encoded = ''
       for (let code = char.charCodeAt(0); code > 0; code = Math.floor(code / 64)) {
          encoded = BASE64[code % 64] + encoded
       }
       return encoded
    }
    ```
    </details>

    **Example:**
    1. `?` is encoded to `-` **(encoded)**
    2. `-` is padded to `0-` **(padded)**
    3. `0-` is prefixed to `?0-` **(sequence)**

3. Return the serialized string

**Example:**

`[0, "help?", true]` is serialized to `?1r0?0I?0w?0yhelp?0-?0y?0I?0wtrue?1t`

*Sequence Table:*

| Character | Sequence |
|:---------:|:--------:|
|    `[`    |  `?1r`   |
|    `,`    |  `?0I`   |
|    ` `    |  `?0w`   |
|    `"`    |  `?0y`   |
|    `?`    |  `?0-`   |
|    `]`    |  `?1t`   |

