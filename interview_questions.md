
Interview Questions & Answers

### 1. **What is Fetch API?**
The Fetch API is a modern JavaScript interface used to make HTTP requests to servers. It returns a Promise and is commonly used to retrieve data from APIs.

### 2. **How do promises work?**
A Promise represents a value that may be available now, later, or never. It has three states:  
- **Pending**: initial state  
- **Fulfilled**: operation completed successfully  
- **Rejected**: operation failed  
You use `.then()` to handle success and `.catch()` to handle errors.

### 3. **Difference between synchronous and asynchronous code?**
- **Synchronous** code runs sequentially, blocking further execution until the current task finishes.  
- **Asynchronous** code allows tasks to run in the background, enabling other operations to continue without waiting.

### 4. **How to handle errors in Fetch?**
Use a `.catch()` block to catch network or parsing errors. Also check `response.ok` to handle HTTP errors manually.

```javascript
fetch(url)
  .then(response => {
    if (!response.ok) throw new Error('Network response was not ok');
    return response.json();
  })
  .catch(error => console.error('Fetch error:', error));
```

### 5. **What is JSON?**
JSON (JavaScript Object Notation) is a lightweight data format used for storing and exchanging data. It’s easy to read and write for both humans and machines.

### 6. **What is CORS?**
CORS (Cross-Origin Resource Sharing) is a security feature that restricts web pages from making requests to a different domain than the one that served the page. Servers must explicitly allow cross-origin requests.

### 7. **How to parse JSON?**
Use `JSON.parse()` to convert a JSON string into a JavaScript object.  
When using Fetch, you typically call `.json()` on the response object:

```javascript
fetch(url)
  .then(response => response.json())
  .then(data => console.log(data));
```

### 8. **Explain async/await.**
`async/await` is syntactic sugar over Promises that makes asynchronous code look synchronous.  
- `async` marks a function that returns a Promise.  
- `await` pauses the function until the Promise resolves.

```javascript
async function getData() {
  try {
    const response = await fetch(url);
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}
```

### 9. **What are HTTP status codes?**
HTTP status codes indicate the result of a request:
- `200 OK`: Success  
- `404 Not Found`: Resource not found  
- `500 Internal Server Error`: Server-side issue  
- `403 Forbidden`: Access denied  
- `401 Unauthorized`: Authentication required

### 10. **What is REST API?**
REST (Representational State Transfer) is an architectural style for designing networked applications. REST APIs use HTTP methods (GET, POST, PUT, DELETE) to perform operations on resources identified by URLs.