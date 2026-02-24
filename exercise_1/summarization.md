# Exercise 1: Summarization Pattern
Objective: Create a structured, reusable summary template.
## Weak Prompt for news article on Economics: 
Summarize this text.  
Growth in the US slowed at the end of last year, as consumer spending slackened and the federal government shut down.  

The world's largest economy grew at an annual pace of 1.4%% in the three months to December, falling back from a robust 4.4% in the prior quarter.  

It capped a turbulent year for the US economy, which has been buffeted by new tariffs, a crackdown on immigration, cuts to government spending and persistent inflation.  

Overall the economy grew 2.2% in 2025, performing better than many had anticipated in the face of those pressures.
"The core of the economy is resilient," Michael Pearce, chief US economist at Oxford Economics wrote on Friday, adding that he expected growth to pick up again this year.  

Despite the underlying momentum, sharp swings in trade policy last year sent the economic data on a roller coaster ride.  

The year started in a mild contraction, fuelled in part by a jump in imports - which subtract from growth in calculations of gross domestic product (GDP) - as firms rushed goods into the country ahead of anticipated tariffs.

Growth bounced back in the spring and summer, as foreign imports slowed, before decelerating again in the final months of the year, as imports started to recover.

The release of trade data on Thursday - which showed the trade deficit widening in December - had prompted a flurry of last-minute, downward revisions to growth forecasts for the October-December period.

But the slowdown was still more severe than many economists had anticipated.

While private investment picked up, it remained largely concentrated in intellectual property and IT-related equipment.

Consumer spending rose 2.4%, cooling from 3.5% in the prior quarter.

Government spending plunged more than 16%.

"The government shutdown ended up being a much bigger drag on the economy" than other data had suggested, Paul Ashworth, chief North America economist at Capital Economics wrote in a note. He said he expected that decline to be reversed in the months ahead.  

Before publication of the report, US President Donald Trump tried to temper expectations, pointing to the shutdown, which he blamed on Democrats. He said it "cost the USA at least two points in GDP".  

In its report, the Commerce Department estimated that losses from the suspension of federal government services had subtracted one percentage point from GDP in the fourth quarter, while noting that the full impact was likely larger.  

A separate report showed an uptick in the measure of inflation preferred by the US central bank - the Personal Consumption Expenditures (PCE) price index. It hit 2.9% in December, up from 2.8% in the prior month.  

While analysts said the fourth quarter slowdown was unlikely to cause significant alarm, given the role of the shutdown, they said the inflation figure could give Federal Reserve officials pause.  

"This PCE report is a reality check," Olu Sonola, head of US economics at Fitch Ratings wrote in a note. He added that the figures could undercut arguments for the bank to start lowering interest rates again this year.  

"The market may be pricing multiple cuts this year—but the Fed's preferred inflation gauge is telling policymakers, 'not yet'," he said.  



## Weak Prompt Output for news article on Economics  
US economic growth slowed to an annual rate of 1.4% in the fourth quarter, down from 4.4%, as consumer spending cooled and a government shutdown sharply reduced public spending.  
Despite trade volatility, tariffs, inflation, and policy shifts, the economy grew 2.2% for the year, showing underlying resilience.  
However, rising inflation—measured by the PCE index at 2.9%—may make the Federal Reserve cautious about cutting interest rates. 


## Weak Prompt for Technical Blog on API  
summarize this text.  

API stands for Application Programming Interface.

At its core, an API is a bunch of code that takes an input and gives you predictable outputs.


Think of an API as a middleman that enables applications to interact without needing direct access to each other's code or database.

Almost every digital service you use today—social media, e-commerce, online banking, ride-hailing apps—all of them are a bunch of APIs working together.

Examples:

Weather API – If you provide a city name as input ("New York"), the API returns the current temperature, humidity, and weather conditions.

Uber Ride API – If you provide a pickup and destination address, the API finds the nearest available driver and calculates the estimated fare.

Python's sorted() API – If you provide a list of numbers ([5, 3, 8, 1]), the API returns the sorted list ([1, 3, 5, 8]).

When engineers build APIs, they clearly define what inputs the API accepts and what outputs it produces, ensuring consistent behavior across different applications.

APIs follow a simple request-response model:


A client (such as a web app or mobile app) makes a request to an API.

The API (hosted on an API server) processes the request, interacts with the necessary databases or services, and prepares a response.

The API sends the response back to the client in a structured format (usually JSON or XML).

Inputs
Every API requires specific types of inputs, and passing incorrect data can result in errors.

For example: If you tried putting your name into the Google Maps API as an input, that wouldn’t work very well.

Some APIs also require inputs in a specific format.

Example: The Currency Exchange API might need the input as "USD_TO_EUR" instead of "usd to euro".

APIs often validate inputs to ensure they are correct before processing them, which helps maintain accuracy and security.

Outputs
Just as APIs require specific inputs, they also return well-structured outputs.

For example, the Google Maps API always returns coordinates in the same format.

{   
  "latitude": 40.6892,   
  "longitude": -74.0445 
}
If the API can’t find the location, it provides an error response explaining why.

{
  "error": "Invalid address format",
  "code": 400 
}
If you’re enjoying this newsletter and want to get even more value, consider becoming a paid subscriber.

As a paid subscriber, you'll unlock all premium articles and gain full access to all premium courses on algomaster.io.

Unlock Full Access

1. How APIs Power Modern Applications
The apps you use every day—whether it's Gmail, Instagram, Uber, or Spotify—are essentially a collection of APIs with a polished user interface (UI) on top.

Most applications follow the frontend/backend architecture, where:

The backend consists of APIs that handle data processing, business logic, and communication with databases.

The frontend is a graphical user interface (GUI) that interacts with these APIs, making applications user-friendly and accessible without requiring users to write code.




Let’s break this down with a real-world example: Uber.

The Backend
Before the Uber app existed as a sleek, user-friendly experience, the company first built the core APIs that power ride-hailing services:

Finding Nearby Drivers

Calculating Fares & Routes

Process Payment

Real-Time Tracking

Matching Riders & Drivers

These APIs run on Uber’s servers, forming the backend infrastructure. Every time you request a ride, track your driver, or make a payment, these backend APIs handle the request.

Backend engineers are responsible for optimizing these APIs, improving ride-matching algorithms, securing transactions, and ensuring a smooth experience for millions of users.

The Frontend
The backend APIs handle all the complex logic, but they only work through code—which isn't practical for everyday users. That’s why companies build a frontend (user interface) on top of these APIs, allowing users to interact with the system visually and intuitively.

Example: When you enter your pickup & destination address, the frontend sends an API request to find nearby drivers and displays available cars.

Once the trip is complete, the frontend may call the process payment API to display the receipt.

Share

2. Types of APIs
APIs come in different forms depending on who can access them, how they are used, and what purpose they serve.

1. Open APIs (Public APIs)
Open APIs, also known as Public APIs, are accessible to external developers with minimal restrictions.

Companies provide these APIs to encourage third-party developers to integrate their services and build new applications on top of them.

Example: YouTube Data API
Normally, when you use the YouTube app, it makes internal API calls to fetch your video feed, search for content, or post comments. However, YouTube also provides a public API that allows developers to access some of this functionality outside of the app.

For example, the YouTube Search API allows developers to fetch video results based on a keyword. If you send a request to the API with "machine learning tutorial" as the search term, it will return a structured response (JSON format) containing a list of relevant videos, including titles, descriptions, thumbnails, and video links.

This is incredibly useful because it enables developers to build custom applications on top of YouTube.

2. Internal APIs (Private APIs)
Internal APIs, also known as Private APIs, are designed exclusively for internal use within an organization. Unlike Open APIs, these are not accessible to external developers and are used to facilitate seamless communication between different internal systems within a company.

Let’s take Amazon as an example. When you place an order, you might assume that a single system processes your request. In reality, multiple internal APIs (order processing, inventory, payment, logistics etc..) work together behind the scenes to fulfill your order efficiently.

Each of these APIs operates independently, but they communicate through well-defined protocols to ensure a smooth and efficient process.

Internal APIs allow companies to break down their applications into smaller, manageable services, making it easier to scale. Developers can reuse internal APIs across different projects, reducing duplication and speeding up development.

3. Code Interfaces
The first two types of APIs we discussed—Open APIs and Internal APIs—are functional and serve real-world use cases like fetching weather data or booking a ride.

But there’s another category of APIs that developers use daily: Code Interfaces (also called Library APIs or Programming APIs).

These APIs don’t connect different applications; instead, they provide predefined functions within a programming language or framework to make development easier.

Example: Python’s built-in list API

When working with lists, Python provides a set of built-in functions (methods) to manipulate data.

numbers = [5, 3, 8, 1, 4] numbers.sort()  # API call to sort the list  
fruits = ["apple", "banana"]
fruits.append("orange")  # API call to add an element
fruits.pop()  # API call to remove the last element
Instead of writing sorting algorithms from scratch, developers can use sort() or sorted() in Python.

Code APIs are not just limited to built-in programming language functions. Take TensorFlow, an AI/ML library. It provides a high-level API for training machine learning models without needing to implement complex mathematical operations from scratch.

For example, creating a neural network using TensorFlow's API is as simple as:

import tensorflow as tf model = tf.keras.Sequential([tf.keras.layers.Dense(64, activation="relu")])
Programming APIs abstract away complexity so that developers can focus on building solutions rather than reinventing the wheel.

3. API Communication Methods
APIs communicate using different protocols and architectures that define how requests are sent, how responses are formatted, and how data is exchanged between systems.

1. REST (Representational State Transfer)
REST is the most widely used API communication method today. It is lightweight, stateless, and scalable, making it perfect for web services and mobile applications.

REST APIs follow a set of design principles and use HTTP methods (GET, POST, PUT, DELETE) to perform operations.

REST APIs are based on resources, and each resource is accessed through a URL (endpoint). The API follows the client-server model, meaning the client sends a request, and the server processes it and sends a response.

Example: REST API for a Bookstore
Retrieve a list of books (GET Request):

GET https://api.bookstore.com/books
Response (JSON):

[
  {
    "id": 1,
    "title": "Clean Code",
    "author": "Robert C. Martin"
  },
  {
    "id": 2,
    "title": "The Pragmatic Programmer",
    "author": "Andrew Hunt"
  }
]
2. SOAP (Simple Object Access Protocol)
SOAP is an older API communication method that relies on XML-based messaging.

Unlike REST, which is lightweight, SOAP is more structured and secure, making it ideal for banking, healthcare, and enterprise applications.

SOAP messages are sent using XML format and require a WSDL (Web Services Description Language) file, which defines the API's available functions and request structure.

Example: SOAP API for a Banking Service
Request: Fetching account balance

<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:bank="http://bank.example.com/">
  <soapenv:Header/>
  <soapenv:Body>
    <bank:GetAccountBalance>
      <bank:accountNumber>123456</bank:accountNumber>
    </bank:GetAccountBalance>
  </soapenv:Body>
</soapenv:Envelope>
Response:

<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:bank="http://bank.example.com/">
  <soapenv:Body>
    <bank:GetAccountBalanceResponse>
      <bank:balance>5000.00</bank:balance>
    </bank:GetAccountBalanceResponse>
  </soapenv:Body>
</soapenv:Envelope>
3. GraphQL
GraphQL is an alternative to REST that allows clients to request exactly the data they need, making it more efficient for modern applications. Unlike REST, which requires multiple API calls to fetch related data, GraphQL can fetch all necessary data in a single request.

Instead of predefined endpoints, GraphQL exposes a single API endpoint, and the client sends queries to request specific fields.

Example: Fetching a user's profile and their recent posts in a single request.
{
  user(id: 123) {
    name
    email
    posts {
      title
      likes
    }
  }
}
Response:

{
  "data": {
    "user": {
      "name": "Alice",
      "email": "alice@example.com",
      "posts": [
        {
          "title": "Hello World",
          "likes": 100
        },
        {
          "title": "GraphQL is Amazing!",
          "likes": 200
        }
      ]
    }
  }
}
4. gRPC
gRPC (Google Remote Procedure Call) is a high-performance API communication method that uses Protocol Buffers (Protobuf) instead of JSON or XML, making it faster and more efficient.

gRPC uses binary data format instead of text-based formats, reducing payload size and it supports bidirectional streaming, meaning the client and server can send data at the same time.

4. How to Use an API (Step-by-Step Guide)
Using an API might seem complex at first, but it follows a simple request-response pattern.

Here’s a guide on how to find, access, and interact with an API step by step:

Step 1: Find an API to Use
Before using an API, you need to identify the right API for your needs. APIs are available for different services like weather data, finance, social media, etc.

Where to Find APIs?
Public API directories:

RapidAPI – A marketplace for APIs with free & paid options.

Postman API Network – A collection of public APIs.

API List – A fun list of free public APIs.

GitHub’s Public API List – Open-source API collection.

Official API Documentation:

Google APIs

X API

OpenWeather API

Step 2: Read the API Documentation
API documentation explains how to use the API, available endpoints, authentication, and response formats.

Example: The OpenWeatherMap API

The OpenWeatherMap API allows users to fetch real-time weather data. Here's a breakdown of its key components:

API URL

https://api.openweathermap.org/data/3.0/weather?q=city_name&appid=YOUR_API_KEY
Required Parameters:

q: City name (e.g., London)

appid: API Key (required for access)

Step 3: Get API Access (API Key / Authentication)
Most APIs require authentication to prevent unauthorized access and manage usage limits.

Common Authentication Methods:
API Key - A unique key provided by the API service

OAuth 2.0 - Secure login via Google, Github, etc.

JWT (JSON Web Token): Token-based authentication

Basic Authentication: Username + password (Base64 encoded)

Example: Getting an API Key (OpenWeather API)

Sign up at https://home.openweathermap.org/users/sign_up.

Go to the API keys section and generate a key.

Use the API key in requests:

GET https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_API_KEY
Step 4: Test the API Using Postman or cURL
Before writing code, test the API to see how it responds.

Option 1: Using Postman (Recommended for Beginners)
Download & install Postman.

Click "New Request", enter the API endpoint URL (https://api.openweathermap.org/data/3.0/weather?q=London&appid=YOUR_API_KEY).

Select GET as the HTTP method.

Click "Send" and view the response in JSON format.

Option 2: Using cURL (For Command Line Users)
You can also test APIs directly from the command line using cURL.

curl -X GET "https://api.openweathermap.org/data/3.0/weather?q=New+York&appid=YOUR_API_KEY"
Step 5: Write Code to Call the API
Now that you’ve tested the API, it’s time to integrate it into your application.

Example: Calling an API in Python
import requests

API_KEY = "YOUR_API_KEY"
CITY = "New York"

url = f"https://api.openweathermap.org/data/3.0/weather?q={CITY}&appid={API_KEY}"

response = requests.get(url)

if response.status_code == 200:
    data = response.json()
    temperature = data['main']['temp']
    print(f"Current temperature in {CITY}: {temperature}°C")
else:
    print(f"Error retrieving data: Status code {response.status_code}")
requests.get(url) – Sends an API request.

response.json() – Converts response to JSON.

if response.status_code == 200 – Checks if the request was successful.

Step 6: Handle Errors & Rate Limits
APIs don’t always return perfect responses. You should handle:

Invalid inputs (e.g., wrong city name).

Authentication errors (e.g., expired API keys).

Rate limits (e.g., exceeding request limits).

Example: Handling API Errors in Python
import requests

API_KEY = "YOUR_API_KEY"
CITY = "New York"

url = f"https://api.openweathermap.org/data/3.0/weather?q={CITY}&appid={API_KEY}"

response = requests.get(url)

if response.status_code == 200:
    data = response.json()
    weather_description = data['weather'][0]['description']
    print(f"Current weather in {CITY}: {weather_description}")
elif response.status_code == 401:
    print("Error: Invalid API key")
elif response.status_code == 404:
    print("Error: City not found")
else:
    print(f"Unexpected error occurred: Status code {response.status_code}")
Step 7: Use API Responses in Your Application
Once you fetch data from an API, you can display it dynamically in a web or mobile app.

Example: You can build a weather dashboard using the OpenWeatherMap API.

Fetch live weather data from the API.

Parse and extract relevant details (temperature, humidity, condition).

Display the weather report in a user-friendly format.

Thank you for reading!




## Weak Prompt Output for Technical Blog on API  
An API (Application Programming Interface) is a system that allows applications to communicate through a structured request-response model, accepting defined inputs and returning predictable outputs. APIs power modern software by connecting frontends and backends, and they come in various forms such as public APIs, private/internal APIs, and programming library APIs. They use communication methods like REST, SOAP, GraphQL, and gRPC, and developers interact with them by reading documentation, authenticating with API keys, testing requests, handling errors, and integrating responses into applications.  

## Revised Pattern prompt for news article on Economics
 Summarize the following text in 3-5 bullet points, focusing on the main arguments and ignoring examples.  
 [News Article on Economics]

 ## Revised Pattern prompt Output for news article on Economics
- US economic growth slowed to 1.4% in the fourth quarter, down from 4.4%, largely due to weaker consumer spending and a government shutdown.

- Despite volatility from tariffs, trade policy shifts, and inflation, the economy grew 2.2% overall in 2025, showing underlying resilience.

- Government spending fell sharply, and trade fluctuations significantly impacted quarterly GDP performance.

- Inflation rose to 2.9% in December, potentially complicating expectations for Federal Reserve interest rate cuts.

## Revised Pattern Prompt for Technical Blog on API
 Summarize the following text in 3-5 bullet points, focusing on the main arguments and ignoring examples.  
 [Technical Blog on API]


## Revised Pattern Prompt Output for Technical Blog on API  
- An API (Application Programming Interface) enables applications to communicate through a structured request-response model with defined inputs and predictable outputs.

- APIs power modern applications by connecting frontends (user interfaces) to backend systems that handle business logic, data processing, and database interactions.

- APIs require specific input formats, validate requests, and return structured outputs, including standardized error responses when needed.

- There are different types of APIs—public (open), private (internal), and programming/library APIs—each serving different access and development purposes.

- APIs communicate using methods such as REST, SOAP, GraphQL, and gRPC, and developers use documentation, authentication, testing tools, and error handling to integrate them into applications.

## Analysis:  
The weak prompt often lets the ai summarize the text as it wills.  
The revised pattern ensures a consistent format (bullets) and a specific range of size (3-5 points), which helps the AI draft out more concise and relevant information.


