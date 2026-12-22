**Interview Questions**

- For my capstone project, I worked on developing an AI-enhanced SOC and Help-desk system designed to help prioritize security alerts and IT support tickets.

- The system integrated Wazuh, which generated security alerts, and osTicket, which handled incoming help-desk tickets. These systems sent information to our Flask application through HTTP web-hook requests.

- The Flask application received the incoming JSON data and processed it using the Cohere API and the priority-scoring logic. The system evaluated the information and assigned priority scores to help determine which alerts and tickets required the most immediate attention.

- Flask also managed the application's SQLite database, which stored user login information as well as the categorized and prioritized alerts and help-desk tickets. The application then organized these tickets into a queue so developers could focus on the most urgent issues first.

- My primary contributions included developing the priority-scoring algorithm and handling the AI input and output so the Flask application could properly parse and organize the information returned by Cohere. I also helped on some of the SQLite parsing.

- The overall goal was to improve how security alerts and help-desk tickets were evaluated and organized, helping ensure that the most demanding issues received attention first.

- "An API is an interface that allows different software applications to communicate with each other. For example, my project used APIs to connect Wazuh, osTicket, and Cohere AI to our Flask application.

- HTTP requests are how these systems communicate over the web. They use methods such as GET to retrieve information and POST to send information. The receiving server processes the request and returns a response, often containing JSON data.

- Hello, I'm Cameron, but you can call me Cam. I have a bachelor's degree in Cybersecurity and hold a CompTIA certification. I've always had a passion for technology and enjoy continuously learning and exploring new tools. I bring over five years of customer service experience at Meijer, along with hands-on technical experience developing a couple of AI projects, the main one being an AI-enhanced SOC and Helpdesk system using Python, Flask, and Cohere. What sets me apart as an entry-level developer is my cybersecurity background. I naturally think about how applications can fail, what vulnerabilities they might have, and how to make them more secure and reliable. I prioritize error handling, logging, and testing early in development. I'm excited to bring that combination of programming, cybersecurity, and problem-solving skills into an AI Engineering role and continue growing as a developer while building secure, reliable applications.

employee =

101: {“name”: “Mike”, “department”: “HR”}

print(employee[101][name])

output: Mike

**Python data structures**

****Structure  |  Description  |  Example use****

****List  |  Ordered, mutable collection  |  Storing multiple tickets****

****Tuple  |  Ordered, immutable collection  |  Coordinates or fixed settings****

****Dictionary  |  Key-value pairs  |  Finding tickets by ID****

****Set  |  Unique values, unordered  |  Checking authorized users****

**Lists**

users = ["Cam", "John", "Sarah"]

users.append("Mike")

users.remove("John")

print(users)

- Ordered.

- Mutable.

- Allows duplicates.

- Average membership search: O(n).

**Tuples**

coordinates = (41.589, -88.057)

- Ordered.

- Immutable.

- Allows duplicates.

- Useful for fixed collections of values.

**Dictionaries**

employees = {

101: "John",

102: "Sarah",

103: "Mike"

}

- vs.

employees = {

- {“101”, “John”}

- {“102”, “Sarah”}

- {“103”, “Mike”}

- This is a LIST of dictionaries, to put it into an actual usable dictionary you would have to make a key searchable:

- sort\_employees{

101: {“John”}

102: {“Sarah”}

103: {“Mike”}

}

- sort\_employees[id]: employee

for employee in sort\_employees

print(employees[102])

- output: Sarah

- Stores key-value pairs.

- Keys must be unique.

- Average lookup: O(1), assuming typical hash-table behavior.

- Useful for fast lookups using an ID.

**Sets**

authorized\_users = {"Cam", "John", "Sarah"}

if "Cam" in authorized\_users:

print("Authorized")

- Stores unique values.

- Useful for removing duplicates.

- Average membership checking: O(1), because sets use hashing. Worst-case behavior can be slower.

****Stack vs. Queue****

****Stack  |  Queue****

****LIFO  |  FIFO****

****Last In, First Out  |  First In, First Out****

****Undo history  |  Support ticket processing****

****append() and pop()  |  append() and popleft()****

****Python queue example:****

from collections import deque

tasks = deque()

tasks.append("Task A")

tasks.append("Task B")

print(tasks.popleft())

****Hash tables****

- A hash table is a data structure that uses a hash function to organize data for efficient retrieval.

- Python dictionaries use hash tables.

- Python sets use hash tables.

- Average lookup and membership: O(1).

- Collisions can require additional comparisons.

- A dictionary stores key-value pairs, while a set stores unique values.

- Big O describes how an algorithm's time or memory requirements grow as input size increases.

****Complexity  |  Name  |  Example****

****O(1)  |  Constant  |  Dictionary lookup, average case****

****O(log n)  |  Logarithmic  |  Binary search****

****O(n)  |  Linear  |  Loop through a list****

****O(n log n)  |  Linearithmic  |  Typical efficient sorting****

****O(n²)  |  Quadratic  |  Nested loops****

**Examples**

- O(1)

print(users[0])

- Accessing an element by index takes constant time.

- O(n)

for user in users:

print(user)

- The loop processes each item once.

- O(n²)

for user in users:

for other\_user in users:

print(user, other\_user)

****If there are five users:****

- Outer loop: 5 executions.

- Inner loop: 5 executions for every outer execution.

- Total: 5 × 5 = 25 executions.

- Two separate loops

for x in users:

print(x)

for x in users:

print(x)

- This is O(n + n), which simplifies to O(n).

- Nested loops

for x in users:

for y in users:

print(x, y)

- This is O(n²).

****Big O rules to remember****

- Ignore constants: O(2n) becomes O(n).

- Keep the fastest-growing term: O(n² + n) becomes O(n²).

- A nested loop commonly produces O(n²).

- A loop that repeatedly halves the search space commonly produces O(log n).

****Linear search****

- Checks elements one at a time until it finds the target.

numbers = [10, 20, 30, 40, 50]

for number in numbers:

if number == 40:

print("Found")

break

- Average/worst-case complexity: O(n).

- Works on unsorted data.

- Can stop early if it finds the target.

****Binary search****

- Repeatedly divides a sorted collection in half.

- Requires sorted data.

- Time complexity: O(log n).

- Eliminates half the remaining search space after each comparison.

****Example:****

- 1024 items → 512 → 256 → 128 → 64 → 32 → 16 → 8 → 4 → 2 → 1.

- That is 10 divisions because 2¹⁰ = 1024.

****Sorting****

****Python provides two common sorting approaches:****

numbers.sort()

- Modifies the original list.

- new\_numbers = sorted(numbers)

- Creates a new sorted list.

****Python uses Timsort:****

- Best case: O(n).

- Average case: O(n log n).

- Worst case: O(n log n).

****What is an API?****

- API stands for Application Programming Interface.

- An API defines how different software components communicate and interact with one another.

****Example:****

- Your Python application communicates with Cohere through its API to send prompts and receive AI-generated responses.

- Remember: An API is not the same thing as a library. A library is reusable code; an API is an interface for interacting with functionality.

****HTTP methods****

****Method  |  Purpose****

****GET  |  Retrieve information****

****POST  |  Send or create information****

****PUT  |  Replace an existing resource****

****PATCH  |  Partially update a resource****

****DELETE  |  Delete a resource****

****HTTP headers****

- Headers provide additional information about a request or response.

****Header  |  Purpose****

****Authorization  |  Authentication credentials****

****Content-Type  |  Format of the request body****

****Accept  |  Preferred response format****

****User-Agent  |  Identifies the requesting application****

****Example:****

headers = {

"Authorization": "Bearer YOUR\_API\_KEY",

"Content-Type": "application/json",

"Accept": "application/json"

}

****JSON****

- JSON stands for JavaScript Object Notation.

- It's a structured format used to exchange information between applications.

- {

- "ticket\_id": 105,

"username": "Cam",

"priority": "high"

}

****Python JSON functions:****

import json

- \\# Python dictionary -\> JSON string

- json\_data = json.dumps(ticket)

- \\# JSON string -\> Python dictionary

ticket = json.loads(json\_data)

****Authentication****

**Authentication verifies the identity of the user or application making a request. Authorization determines what that identity is allowed to access.**

****Common approaches:****

- API keys.

- Bearer tokens.

- OAuth 2.0.

- Basic authentication.

- Keep API keys out of source code and use environment variables or a secure secrets manager.

****HTTP status codes****

****Code  |  Meaning****

****200  |  Successful request****

****201  |  Resource created****

****204  |  Successful, no response body****

****400  |  Bad request****

****401  |  Authentication missing or invalid****

****403  |  Access forbidden****

****404  |  Resource not found****

****429  |  Too many requests****

****500  |  Internal server error****

****503  |  Service unavailable****

****Python Requests example****

import requests

url = "https://api.example.com/tickets"

try:

- response = requests.get(url, timeout=10)

response.raise\_for\_status()

data = response.json()

print(data)

except requests.exceptions.RequestException as error:
    - print(f"API error: {error}")

****What is a webhook?****

- A webhook is an event-driven mechanism that sends information to another application, often in an HTTP POST request, when a particular event occurs. The sending and receiving systems must be configured to work together.

****Example:****

- Wazuh detects a security alert and sends an HTTP POST request to an endpoint in your Flask application.

****What is REST?****

- REST stands for Representational State Transfer.

- It's an architectural style for designing networked APIs. RESTful APIs commonly use HTTP methods and resources to exchange information.

****What is an LLM?****

- An LLM is a Large Language Model.

- It's an AI model trained on large datasets to recognize patterns in language and generate responses based on input.

****At a high level:****

****1. The model is trained on large amounts of data.****

****2. Text is converted into tokens.****

****3. The model processes the input and its learned parameters.****

****4. It predicts the next token.****

****5. It continues generating tokens until the response is complete.****

****What are tokens?****

- Tokens are the units of text that an LLM processes.

****A token can be:****

- An entire word.

- Part of a word.

- Punctuation.

- A number or other text fragment.

****Example:****

- "Programming is interesting!"

****A tokenizer might split this into:****

- "Program"

- "ming"

- " is"

- " interesting"

- "!"

- Actual tokenization depends on the model.

****Input vs. output tokens****

- Input tokens: Prompt, instructions, and supplied context.

- Output tokens: The response generated by the model.

- Token usage affects API costs and context limits.

****Context window****

- The context window is the amount of information (usually measured in tokens) the model can process in a single interaction.

- Large inputs can exceed the context window, requiring techniques such as chunking or retrieval.

****What is an AI hallucination?****

- A hallucination occurs when an AI generates information that sounds convincing but is incorrect, fabricated, or unsupported.

****Ways to reduce hallucinations:****

- RAG.

- Better prompts.

- Validating outputs.

- Testing and evaluations.

- Guardrails and constraints.

****RAG — Retrieval-Augmented Generation****

- RAG retrieves relevant information from a source (such as documents or a database) and provides it to an LLM as context before generating an answer.

****Basic process:****

****1. User asks a question.****

****2. System retrieves relevant information from a knowledge source.****

****3. Retrieved information is added to the prompt.****

****4. LLM generates a response using that context.****

****Example:****

- A company chatbot retrieves the latest company policies before answering an employee's question.

**Why use RAG?**

- Provides relevant external information.

- Can incorporate updated information.

- Can reduce unsupported answers.

- Allows an LLM to work with private organizational knowledge.

****Embeddings****

- Embeddings are numerical representations of information that capture semantic meaning.

- They allow systems to compare how similar two pieces of information are.

****Example:****

- "How do I reset my password?" and "I forgot my login password" may have similar embeddings.

- Embeddings are commonly used in semantic search and RAG.

****Vector databases****

- Vector databases store and search embeddings.

- They can help applications find information based on semantic similarity rather than relying only on exact keyword matches. Results depend on the embedding model and search method.

****AI agents****

- An AI agent can use tools, APIs, and external systems to accomplish tasks.

****Example:****

****An AI agent:****

****1. Receives a request for tomorrow's weather.****

****2. Calls a weather API.****

****3. Processes the response.****

****4. Uses an email API to send the forecast.****

****Chatbot vs. AI agent****

- Chatbot: Primarily responds to user messages.

- AI agent: Can use tools and take actions to accomplish a task.

****Tool calling****

- Tool calling allows an LLM to request that an application execute an external function or tool.

****Important distinction:****

- The LLM can select a tool and provide arguments, but the application executes the tool and returns the result.

****Local vs. cloud LLMs****

****Local LLM  |  Cloud LLM****

****Runs on your hardware  |  Runs on provider infrastructure****

****More control over data processing  |  Depends on provider data policies****

****No provider per-token API charge  |  May charge based on usage****

****Limited by local hardware  |  Can use larger hosted models****

****User manages setup and updates  |  Provider manages infrastructure****

- Ollama is an example of software for running local LLMs.

****How do you debug a Python application?****

****A good answer:****

****1. Reproduce the issue.****

****2. Read the error message and logs.****

****3. Identify where the issue occurs.****

****4. Isolate the problematic code.****

****5. Research or test possible solutions.****

****6. Implement a fix.****

****7. Test again to verify the problem is resolved.****

****What is unit testing?****

- Testing individual functions or components independently to verify they work correctly.

****Example:****

- def add\_numbers(a, b):

- return a + b

- def test\_add\_numbers():

assert add\_numbers(2, 3) == 5

****What is integration testing?****

- Testing whether multiple components work correctly together.

****Example:****

- Testing whether your Flask application successfully sends information to an external API and processes the response.

****What are AI evaluations?****

- AI evaluations measure how well an AI system performs against defined expectations.

****You can evaluate:****

- Accuracy.

- Relevance.

- Consistency.

- Response time.

- Reliability.

- Whether outputs follow the required format.

****How would you handle an API failure?****

****A good answer:****

- "I would use error handling to catch exceptions, check HTTP status codes, and log failures. I would also implement timeouts and potentially retry temporary failures. If the API remains unavailable, the application should fail gracefully rather than generating an unreliable response."

****How would you handle incomplete AI responses?****

****A good answer:****

- "I would validate the AI response before using it. For example, if I'm expecting JSON, I would attempt to parse it and verify the required fields exist. If the response is incomplete or invalid, I could log the issue, retry a limited number of times, or return a safe error message."

****11. SQL FUNDAMENTALS****

- SQL stands for Structured Query Language.

- It's used to communicate with relational databases.

**Common SQL commands**

- -- Retrieve records

- SELECT \\* FROM tickets;

- -- Filter records

- SELECT \\* FROM tickets WHERE priority = 'high';

- -- Insert a record

- INSERT INTO tickets (ticket\_id, priority)

- VALUES (105, 'high');

- -- Update a record

- UPDATE tickets

- SET priority = 'low'

- WHERE ticket\_id = 105;

- -- Delete a record

- DELETE FROM tickets

- WHERE ticket\_id = 105;

**Important terminology**

- Primary key: Uniquely identifies a record.

- Foreign key: References a record in another table.

- JOIN: Combines related records from multiple tables.

- WHERE: Filters records based on conditions.

****Git is a version control system used to track code changes and collaborate with other developers.****

****Common commands:****

- git init

- git status

- git add .

- git commit -m "Initial commit"

- git push

- git pull

- git clone

- git branch

- git checkout

from pydantic import BaseModel, ValidationError

- class Employee(BaseModel):

    - name: str

    - department: str

    - employee\_id: int

- \\# Simulated AI response

ai\_response = {

    - "name": "John Smith",

    - "department": "IT",

    - "employee\_id": 1234

}

try:

    - employee = Employee.model\_validate(ai\_response)

    - print("Valid employee!")

    - print(employee.name)

    - print(employee.employee\_id)

except ValidationError as e:

    - print("Invalid AI response!")

    - print(e)