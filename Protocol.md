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

```ts
function b64_decode(char: string): string {
    let code = 0
    for (let i = 0; i < char.length; i++) {
        code += 64 ** (char.length - 1 - i) * BASE64.indexOf(char[i])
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

## Emitting & Listening

### Constants

```ts
const FRAG_MAX = 2048
```

### Types

```ts
type Payload =
    | [channel: string, id: string]
    | [channel: string, id: string, index: number]
    | [channel: string, id: string, index: number, final: number]
```

### Emitting

```ts
function generate_id(): string {
    const r = (Math.random() * 0x100000000) >>> 0
    return (
        (r & 0xff).toString(16).padStart(2, '0') +
        ((r >> 8) & 0xff).toString(16).padStart(2, '0') +
        ((r >> 16) & 0xff).toString(16).padStart(2, '0') +
        ((r >> 24) & 0xff).toString(16).padStart(2, '0')
    ).toUpperCase()
}

export function emit(namespace: string, channel: string, args: any) {
    // generate a random id (used for the listener's buffer)
    // it doesn't have to be small, but also not too big
    // most importantly, it has to be random,
    // otherwise multiple events will overwrite
    // and everything will pretty much just break
    const id = generate_id()
    
    // serialize the namespace
    const encoded_namespace = SERDE.encode(namespace)
    
    // serialize the arguments
    const encoded_args_string = SERDE.encode(JSON.stringify(args))
    
    // helper function for sending payloads
    const SEND = function (payload: Payload, data_str: string) {
        // serialize the payload
        const encoded_payload = SERDE.encode(JSON.stringify(payload))
        
        // send the payload
        world.getDimension('overworld').runCommand(`scriptevent ${encoded_namespace}:${encoded_payload} ${data_str}`)
    }
    
    // this section is responsible for fragmenting 
    // the encoded_args_string into multiple scriptevents 
    // (if it's too long to fit into one)
    
    // number of scriptevents sent
    let len = 0
    
    // accumulated string for the next scriptevent
    let str = ''
    
    // byte size of the accumulated string for the next scriptevent
    let str_size = 0
    
    // iterate over each character in the encoded_args_string
    for (let i = 0; i < encoded_args_string.length; i++) {
        const char = encoded_args_string[i]
        const code = char.charCodeAt(0)
        
        // calcualate the character's size (in bytes) based on it's code
        const char_size = code <= 0x7f ? 1 : code <= 0x7ff ? 2 : code <= 0xffff ? 3 : 4
        
        // if there is still space in the scriptevent
        if (str_size + char_size < FRAG_MAX) {
            // add the character
            str += char
            
            // and update the size of the string (in bytes)
            str_size += char_size
        } 
        // otherwise, if the scriptevent is full
        else {
            // send the current string
            SEND([channel, id, len], str)
            
            // increment the number of scriptevents
            len++
            
            // set the current string to the character 
            // (same as resetting and then adding the character)
            str = char
            
            // and do the same for the string size and character size (in bytes)
            str_size = char_size
        }
    }
    
    // this will either be the final string, 
    // or the first string (if it fits entirely inside one scriptevent)
    
    // if the number of scriptevents sent is 0, then this is the first one
    const is_first = (len === 0)
    if (is_first) {
        // we send a payload WITHOUT the index, length, or final, 
        // since it's the only one being sent
        SEND([channel, id], str)
    }
    // otherwise, this must be the final scriptevent
    else {
        // so we send a payload with everything, and 1 for final
        SEND([channel, id, len, 1], str)
    }
}
```

### Listening

```ts
export function listen(
    namespace: string,
    channel: string,
    callback: (args: any) => void
    ) {
    // initialize the buffer for this event
    const buffer = new Map<string, { size: number; data_strs: string[]; data_size: number }>()
    
    // create a scritpevent listener for this event
    system.afterEvents.scriptEventRecieve.subscribe(event => {
        const [encoded_namespace, encoded_payload] = event.id.split(':')
        
        // decode the namespace
        const decoded_namespace = SERDE.decode(encoded_namespace)
        
        // make sure we have the correct namespace
        if (decoded_namespace !== namespace) return
        
        // decode the payload
        const decoded_payload = SERDE.decode(encoded_payload)
        
        // parse the payload, and get the values
        const [p_channel, p_id, p_index, p_final] = JSON.parse(decoded_payload)

        // make sure we have the correct channel
        if (p_channel !== channel) return 
        
        // decode the scriptevent's message, this holds all the data being sent
        const decoded_data = SERDE.decode(event.message)
        
        // if the index of the payload is undefined, 
        // then it must be a single event
        if (p_index === undefined) {
            // parse the data, it should be a valid JSON string
            const args = JSON.parse(decoded_data)
            
            // run the callback
            callback(args)
        } 
        // otherwise, the index is defined, so this must be fragmented event
        else {
            // get the fragment so far from the buffer (using the random id)
            let fragment = buffer.get(p_id)
            
            // if we don't have a fragment, initialize it
            if (!fragment) {
                // create a new fragment, set the size to -1,
                // because the size is determined when the final payload is recieved
                // everything else is just empty
                fragment = { size: -1, data_strs: [], data_size: 0 }
                
                // set the fragment
                buffer.set(p_id, fragment)
            }
            
            // if this is the final payload,
            // set the fragment's size to it's index + 1
            if (p_final === 1) fragment.size = p_index + 1

            // put the data into the fragment
            fragment.data_strs[p_index] = data
            
            // add this payload's size to the fragment's
            fragment.data_size += p_index + 1

            // if the final was recieved then the fragment's size won't be -1
            const final_recieved = (fragment.size !== -1)
            
            // we can efficiently test if all the fragments have been recieved
            // by using the Gaussian Sum formula.
            // it's too much to explain here but it works great
            const all_recieved = fragment.data_size === (fragment.size * (fragment.size + 1)) / 2
            
            if (final_recieved && all_recieved) {
                // now we just reconstruct the full data string
                
                let full_str = ''
                for (let i = 0; i < fragment.data_strs.length; i++) {
                    // append each data fragment onto the full string
                    full_str += fragment.data_strs[i]
                }
                
                // deserialize the full string
                const decoded_string = SERDE.decode(full_str)
                
                // parse the decoded string
                const args = JSON.parse(decoded_string)
                
                // run the callback
                callback(args)
                
                // clear up the buffer
                buffer.delete(p_id)
            }
        }
    })
}
```