**Data Structures/Algorithms/AI Cheat Sheet:**


**Python data structures**

**Structure  |  Description  |  Example use**

**List  |  Ordered, mutable collection  |  Storing multiple tickets**

**Tuple  |  Ordered, immutable collection  |  Coordinates or fixed settings**

**Dictionary  |  Key-value pairs  |  Finding tickets by ID**

**Set  |  Unique values, unordered  |  Checking authorized users**

**Lists**

users = ["Cam", "John", "Sarah"]

users.append("Mike")

users.remove("John")

print(users)

OUTPUT: ["Cam", "Sarah", "Mike"]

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

**KEY: VALUE: PAIR,**

employees = {

101: {"Name": "John", "DEP": "HR"}

102: {"Name": "Sarah", "DEP": "Nurse"}

103: {"Name": "Mike", "DEP": "Sales"}

print(employees[101][Name])

print(employees[103][DEP])

Output: "John" "Sales"

}

- vs.

employees = {

- {“101”, “John”}

- {“102”, “Sarah”}

- {“103”, “Mike”}

- This is a LIST of dictionaries, to put it into an actual usable dictionary you would have to make a key searchable:

- sort_employees{

101: {“John”}

102: {“Sarah”}

103: {“Mike”}

}

- sort_employees[id]: employee

for employee in sort_employees

print(employees[102])

- output: Sarah

- Stores key-value pairs.

- Keys must be unique.

- Average lookup: O(1), assuming typical hash-table behavior.

- Useful for fast lookups using an ID.

**Sets**

authorized_users = {"Cam", "John", "Sarah"}

if "Cam" in authorized_users:

print("Authorized")

- Stores unique values.

- Useful for removing duplicates.

- Average membership checking: O(1), because sets use hashing. Worst-case behavior can be slower.

**Stack vs. Queue**

**Stack  |  Queue**

**LIFO  |  FIFO**

**Last In, First Out  |  First In, First Out**

**Undo history  |  Support ticket processing**

**append() and pop()  |  append() and popleft()**

**Python queue example:**

from collections import deque

tasks = deque()

tasks.append("Task A")

tasks.append("Task B")

print(tasks.popleft())

**Hash tables**

- A hash table is a data structure that uses a hash function to organize data for efficient retrieval.

- Python dictionaries use hash tables.

- Python sets use hash tables.

- Average lookup and membership: O(1).

- Collisions can require additional comparisons.

- A dictionary stores key-value pairs, while a set stores unique values.

- Big O describes how an algorithm's time or memory requirements grow as input size increases.

**Complexity  |  Name  |  Example**

**O(1)  |  Constant  |  Dictionary lookup, average case**

**O(log n)  |  Logarithmic  |  Binary search**

**O(n)  |  Linear  |  Loop through a list**

**O(n log n)  |  Linearithmic  |  Typical efficient sorting**

**O(n²)  |  Quadratic  |  Nested loops**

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

**If there are five users:**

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

**Big O rules to remember**

- Ignore constants: O(2n) becomes O(n).

- Keep the fastest-growing term: O(n² + n) becomes O(n²).

- A nested loop commonly produces O(n²).

- A loop that repeatedly halves the search space commonly produces O(log n).

**Linear search**

- Checks elements one at a time until it finds the target.

numbers = [10, 20, 30, 40, 50]

for number in numbers:

if number == 40:

print("Found")

break

- Average/worst-case complexity: O(n).

- Works on unsorted data.

- Can stop early if it finds the target.

**Binary search**

- Repeatedly divides a sorted collection in half.

- Requires sorted data. 

- Time complexity: O(log n). If sorts before then O(n^2).

- Eliminates half the remaining search space after each comparison.

**Example:**

- 1024 items → 512 → 256 → 128 → 64 → 32 → 16 → 8 → 4 → 2 → 1.

- That is 10 divisions because 2¹⁰ = 1024.

**Sorting**

**Python provides two common sorting approaches:**

numbers.sort()

- Modifies the original list.

- new_numbers = sorted(numbers)

- Creates a new sorted list.

**Python uses Timsort:**

- Best case: O(n).

- Average case: O(n log n).

- Worst case: O(n log n).

**What is an API?**

- API stands for Application Programming Interface.

- An API defines how different software components communicate and interact with one another.

**Example:**

- My Python SOC application communicates with Cohere through its API to send prompts and receive AI-generated responses.

- Remember: An API is not the same thing as a library. A library is reusable code; an API is an interface for interacting with functionality.

**HTTP methods**

**Method  |  Purpose**

**GET  |  Retrieve information**

**POST  |  Send or create information**

**PUT  |  Replace an existing resource**

**PATCH  |  Partially update a resource**

**DELETE  |  Delete a resource**

**HTTP headers**

- Headers provide additional information about a request or response.

**Header  |  Purpose**

**Authorization  |  Authentication credentials**

**Content-Type  |  Format of the request body**

**Accept  |  Preferred response format**

**User-Agent  |  Identifies the requesting application**

**Example:**

headers = {

"Authorization": "Bearer MY\API\KEY",

"Content-Type": "application/json",

"Accept": "application/json"

}


**JSON**

- JSON stands for JavaScript Object Notation.

- It's a structured format used to exchange information between applications.

- {

- "ticket\_id": 105,

"username": "Cam",

"priority": "high"

}

**Python JSON functions:**

import json

- Python dictionary -> JSON string

json_data = json.dumps(ticket)

- JSON string -> Python dictionary

ticket = json.loads(json_data)

- Open JSON File

with open("Json.file") as f:
    data = json.load(f)

- Write To JSON File

with open ("Json.file", "w") as f:
    json.dump(data, f)


**Authentication**

**Authentication verifies the identity of the user or application making a request. Authorization determines what that identity is allowed to access.**

**Common approaches:**

- API keys.

- Bearer tokens.

- OAuth 2.0.

- Basic authentication.

- Keep API keys out of source code and use environment variables or a secure secrets manager.

**HTTP status codes**

**Code  |  Meaning**

**200  |  Successful request**

**201  |  Resource created**

**204  |  Successful, no response body**

**400  |  Bad request**

**401  |  Authentication missing or invalid**

**403  |  Access forbidden**

**404  |  Resource not found**

**429  |  Too many requests**

**500  |  Internal server error**

**503  |  Service unavailable**


**Python Requests example**


import requests

url = "https://api.example.com/tickets"

try:

- response = requests.get(url, timeout=10)

response.raise\_for\_status()

data = response.json()

print(data)

except requests.exceptions.RequestException as error:
    - print(f"API error: {error}")

**What is a webhook?**

- A webhook is an event-driven mechanism that sends information to another application, often in an HTTP POST request, when a particular event occurs. The sending and receiving systems must be configured to work together.

**Example:**

- Wazuh detects a security alert and sends an HTTP POST request to an endpoint in your Flask application.

**What is REST?**

- REST stands for Representational State Transfer.

- It's an architectural style for designing networked APIs. RESTful APIs commonly use HTTP methods and resources to exchange information.

**What is an LLM?**

- An LLM is a Large Language Model.

- It's an AI model trained on large datasets to recognize patterns in language and generate responses based on input.

**At a high level:**

**1. The model is trained on large amounts of data.**

**2. Text is converted into tokens.**

**3. The model processes the input and its learned parameters.**

**4. It predicts the next token.**

**5. It continues generating tokens until the response is complete.**

**What are tokens?**

- Tokens are the units of text that an LLM processes.

**A token can be:**

- An entire word.

- Part of a word.

- Punctuation.

- A number or other text fragment.

**Example:**

- "Programming is interesting!"

**A tokenizer might split this into:**

- "Program"

- "ming"

- " is"

- " interesting"

- "!"

- Actual tokenization depends on the model.

**Input vs. output tokens**

- Input tokens: Prompt, instructions, and supplied context.

- Output tokens: The response generated by the model.

- Token usage affects API costs and context limits.

**Context window**

- The context window is the amount of information (usually measured in tokens) the model can process in a single interaction.

- Large inputs can exceed the context window, requiring techniques such as chunking or retrieval.

**What is an AI hallucination?**

- A hallucination occurs when an AI generates information that sounds convincing but is incorrect, fabricated, or unsupported.

**Ways to reduce hallucinations:**

- RAG.

- Better prompts.

- Validating outputs.

- Testing and evaluations.

- Guardrails and constraints.

**RAG — Retrieval-Augmented Generation**

- RAG retrieves relevant information from a source (such as documents or a database) and provides it to an LLM as context before generating an answer.

**Basic process:**

**1. User asks a question.**

**2. System retrieves relevant information from a knowledge source.**

**3. Retrieved information is added to the prompt.**

**4. LLM generates a response using that context.**

**Example:**

- A company chatbot retrieves the latest company policies before answering an employee's question.

**Why use RAG?**

- Provides relevant external information.

- Can incorporate updated information.

- Can reduce unsupported answers.

- Allows an LLM to work with private organizational knowledge.

**Embeddings**

- Embeddings are numerical representations of information that capture semantic meaning.

- They allow systems to compare how similar two pieces of information are.

**Example:**

- "How do I reset my password?" and "I forgot my login password" may have similar embeddings.

- Embeddings are commonly used in semantic search and RAG.

**Vector databases**

- Vector databases store and search embeddings.

- They can help applications find information based on semantic similarity rather than relying only on exact keyword matches. Results depend on the embedding model and search method.

**AI agents**

- An AI agent can use tools, APIs, and external systems to accomplish tasks.

**Example:**

**An AI agent:**

**1. Receives a request for tomorrow's weather.**

**2. Calls a weather API.**

**3. Processes the response.**

**4. Uses an email API to send the forecast.**

**Chatbot vs. AI agent**

- Chatbot: Primarily responds to user messages.

- AI agent: Can use tools and take actions to accomplish a task.

**Tool calling**

- Tool calling allows an LLM to request that an application execute an external function or tool.

**Important distinction:**

- The LLM can select a tool and provide arguments, but the application executes the tool and returns the result.

**Local vs. cloud LLMs**

**Local LLM  |  Cloud LLM**

**Runs on your hardware  |  Runs on provider infrastructure**

**More control over data processing  |  Depends on provider data policies**

**No provider per-token API charge  |  May charge based on usage**

**Limited by local hardware  |  Can use larger hosted models**

**User manages setup and updates  |  Provider manages infrastructure**

- Ollama is an example of software for running local LLMs.

**How do you debug a Python application?**

**A good answer:**

**1. Reproduce the issue.**

**2. Read the error message and logs.**

**3. Identify where the issue occurs.**

**4. Isolate the problematic code.**

**5. Research or test possible solutions.**

**6. Implement a fix.**

**7. Test again to verify the problem is resolved.**

**What is unit testing?**

- Testing individual functions or components independently to verify they work correctly.

**Example:**

- def add\_numbers(a, b):

- return a + b

- def test\_add\_numbers():

assert add\_numbers(2, 3) == 5

**What is integration testing?**

- Testing whether multiple components work correctly together.

**Example:**

- Testing whether your Flask application successfully sends information to an external API and processes the response.

**What are AI evaluations?**

- AI evaluations measure how well an AI system performs against defined expectations.

**You can evaluate:**

- Accuracy.

- Relevance.

- Consistency.

- Response time.

- Reliability.

- Whether outputs follow the required format.

**How would you handle an API failure?**

**A good answer:**

- "I would use error handling to catch exceptions, check HTTP status codes, and log failures. I would also implement timeouts and potentially retry temporary failures. If the API remains unavailable, the application should fail gracefully rather than generating an unreliable response."

**How would you handle incomplete AI responses?**

**A good answer:**

- "I would validate the AI response before using it. For example, if I'm expecting JSON, I would attempt to parse it and verify the required fields exist. If the response is incomplete or invalid, I could log the issue, retry a limited number of times, or return a safe error message."

**11. SQL FUNDAMENTALS**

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

**Git is a version control system used to track code changes and collaborate with other developers.**

**Common commands:**

1. git init
Purpose: Initializes a new Git repository in your current project folder.
- Starts tracking your project with Git.
- Creates a hidden .git folder that stores version history and repository information.
- Used when starting a new project that you want to manage with Git.
Example: You create a new Python AI project and run git init to begin tracking it.

2. git status
Purpose: Shows the current state of your Git repository.
- Shows which files have been modified, added, or deleted.
- Tells you which changes are staged and ready to commit.
- Helps you see what changes Git is tracking.
Example: You modify your Python code and run git status to see which files have changed.

3. git add .
Purpose: Stages all changes in the current directory and its subdirectories for the next commit.
- Tells Git which changes you want to include in your next commit.
- The period . means the current directory.
- Does not permanently save the changes to Git history yet.
Example: You modify three Python files and run git add . to stage all three.

4. git commit -m "Initial commit"
Purpose: Saves your staged changes as a snapshot in your local Git history.
- Records the changes you staged with git add.
- The -m flag lets you add a message describing the commit.
- "Initial commit" is simply the message describing your first commit.
Example: You finish the first version of your AI program and commit it with a message describing the changes.

5. git push
Purpose: Uploads your local commits to a remote repository, such as GitHub.
- Sends your committed changes to the remote server.
- Allows other developers to access your work.
- Typically requires a remote repository and an upstream branch to be configured.
Example: You commit your AI project locally and push it to GitHub so your team can review it.

6. git pull
Purpose: Downloads and integrates changes from a remote repository into your local branch.
- Retrieves the latest changes from the remote repository.
- Usually performs a fetch followed by a merge.
- Helps keep your local project up to date with your team's work.
Example: Your coworker updates a Python file on GitHub, and you run git pull to bring their changes into your local project.

7. git clone
Purpose: Creates a local copy of an existing remote Git repository.
- Downloads the repository and its version history.
- Creates a local project folder.
- Sets up the remote connection, usually named origin.
Example: Your company has an AI project on GitHub, and you run git clone to download it to your computer so you can work on it.

8. git branch
Purpose: Lists, creates, or manages Git branches.
- Running git branch by itself lists your local branches.
- Running git branch feature-ai creates a new branch named feature-ai.
- Branches allow you to work on new features without directly modifying the main branch.
Example: You create a separate branch to develop a new AI chatbot feature without affecting the stable version of the application.

9. git checkout
Purpose: Switches between branches or restores files, depending on how it's used.
- git checkout main switches to the main branch.
- git checkout feature-ai switches to your feature branch.
- git checkout -b feature-ai creates a new branch and switches to it.
Example: You finish developing an AI feature on your own branch and switch back to main.


**12. Pydantic Library usage to organize and format AI response.**


from pydantic import BaseModel, ValidationError

- class Employee(BaseModel):

    - name: str

    - department: str

    - employee\_id: int

- \\# Simulated AI response

ai_response = {

    - "name": "John Smith",

    - "department": "IT",

    - "employee\_id": 1234

}

try:

    - employee = Employee.model_validate(ai_response)

    - print("Valid employee!")

    - print(employee.name)

    - print(employee.employee_id)

except ValidationError as e:

    - print("Invalid AI response!")

    - print(e)
