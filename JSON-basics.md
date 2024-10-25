JSON (JavaScript Object Notation) is a lightweight data interchange format that is easy for humans to read and write and easy for machines to parse and generate. It is often used for transmitting data in web applications between a server and a client.

## Key Features of JSON

1. **Lightweight**: JSON is a simple text format that is easy to read and write.
2. **Language Independent**: Although it is based on JavaScript, JSON is supported by many programming languages, including Python, Java, C#, and more.
3. **Structured Data**: JSON allows you to represent complex data structures, including objects and arrays.

## JSON Syntax

### Basic Structure

- **Objects**: An unordered collection of key/value pairs enclosed in curly braces `{}`.
- **Arrays**: An ordered list of values enclosed in square brackets `[]`.

### Example

```json
{
  "name": "John Doe",
  "age": 30,
  "isStudent": false,
  "courses": ["Math", "Science", "History"],
  "address": {
    "street": "123 Main St",
    "city": "Anytown",
    "zip": "12345"
  }
}