## Serialization & Deserialization

### Constants

```ts
const INVALID_START_CODES = [48, 49, 50, 51, 52, 53, 54, 55, 56, 57]
const INVALID_CODES = [
   0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30,
   31, 32, 33, 34, 35, 36, 37, 38, 39, 42, 43, 44, 47, 58, 59, 60, 61, 62, 63, 64, 91, 92, 93, 94, 96, 123, 124, 125, 
   126, 127
]

const encoded_regex = /\?[0-9a-zA-Z.\-]{2}|[^?]+/g
const sequence_regex = /^\?[0-9a-zA-Z.\-]{2}$/

const BASE64 = '0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ.-'
```

### Serialization

**Step 1:** JSON.stringify

**Step 2:** SERDE.encode

```ts
function b64_encode(char: string): string {
    let encoded = ''
    for (let code = char.charCodeAt(0); code > 0; code = Math.floor(code / 64)) {
        encoded = BASE64[code % 64] + encoded
    }
    return encoded
}

export function encode(str: string): string {
    let result = ''
    
    // iterate over every character in the string
    for (let i = 0; i < str.length; i++) {
        const char = str.charAt(i)
        const char_code = str.charCodeAt(i)
        
        const is_start = (i === 0)
        const is_invalid = INVALID_CODES.includes(char_code)
        const is_invalid_start = INVALID_START_CODES.includes(char_code)
        
        // if it's an invalid character
        if ((is_start && is_invalid_start) || is_invalid) {
            // encode it to base-64
            const encoded = b64_encode(char)
            
            // pad it
            const padded = encoded.padStart(2, '0')
            
            // and then prefix it with `?`
            const sequence = '?' + padded
                
            // Example: 
            // 1. '?' is encoded to '-' (encoded)
            // 2. '-' is padded to '0-' (padded)
            // 3. '0-' is prefixed to '?0-' (sequence)
            
            // then add that sequence to the ouput
            result += sequence
        } 
        // otherwise, just add the character to the output
        else result += char
    }
    // return the serialized string
    return result
}

// Example:
// '[0, "help?", true]' is serialized to '?1r0?0I?0w?0yhelp?0-?0y?0I?0wtrue?1t'
//
// | Character | Sequence |
// |-----------|----------|
// |    '['    |  '?1r'   |
// |    ','    |  '?0I'   |
// |    ' '    |  '?0w'   |
// |    '"'    |  '?0y'   |
// |    '?'    |  '?0-'   |
// |    ']'    |  '?1t'   |
```

### Deserialization

**Step 1:** SERDE.decode

```ts
function b64_decode(char: string): string {
    let code = 0
    for (let i = 0; i < enc.length; i++) {
        code += 64 ** (enc.length - 1 - i) * BASE64.indexOf(enc[i])
    }
    return String.fromCharCode(code)
}

export function decode(str: string): string {
    let result = ''
    
    // split the string into each encoded character
    const characters = str.match(encoded_regex) ?? []
    
    // iterate over each "character" in the encoded string (characters can be sequences, such as '?0-')
    for (let i = 0; i < characters.length; i++) {
        const character = characters[i]
        
        // test if the encoded character is a sequence (has the form '?XX')
        const is_sequence = character.startsWith('?') && sequence_regex.test(character)
        
        if (is_sequence) {
            // remove the '?' from the start of the sequence
            const encoded_character = character.slice(1)
            
            // decode the base-64 encoded character
            const decoded_character = b64_decode(character)

            // Example: 
            // 1. '?0-' is sliced to '0-' (encoded_character)
            // 2. '0-' is decoded to '?' (decoded_character)
            
            // add that character to the output
            result += decoded_character
        }
        // otherwise, the character is not encoded, so add it to the output
        else result += character
    }
    // return the deserialized string
    return result
}

// Example:
// '?1r0?0I?0w?0yhelp?0-?0y?0I?0wtrue?1t' is deserialized to '[0, "help?", true]'
//
// | Sequence | Character |
// |----------|-----------|
// |  '?1r'   |    '['    |
// |  '?0I'   |    ','    |
// |  '?0w'   |    ' '    |
// |  '?0y'   |    '"'    |
// |  '?0-'   |    '?'    |
// |  '?1t'   |    ']'    |
```

**Step 2:** JSON.parse

