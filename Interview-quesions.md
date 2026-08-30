1. Brief about your self
		1. Check communication
	2. At least explain project architecture
	3. OOPS
		1. What are the pillars of OOP, and how does C# support them?
		2. What is abstract class? Where you have used abstract class in my current project?
		3. Where you have used interface in your current projects?
	4. Design
		1. What are design patterns? and why are they important in software development?
		2. Solid principals (explain any one)
	5. C#
		1. What is Collection in C#?
			1. What are the types? (Ex. Generic & Non-generic)
		2. Difference between Constants and Read-only, Static?
			1. Can we use any not-static member in a static class?
			2. Can we define a static constructor? When it gets called.
		3. Explain the difference between ref and out parameters
		4. What is type-casting and type-conversion?
		5. What is the async and await keywords used for in C#? How do they work?
		6. What is Exception Handling in C#?
			1. Can we use multiple catch blocks and what will be the order of execution when there are multiple catch blocks?
		7. What are Extension methods?
	6. ASP.NET MVC:
		1. What is ASP.NET MVC? Explain the Model-View-Controller (MVC) architectural pattern.
		2. What are the main components of an MVC application?
		3. What are the different types of state management in ASP.NET?
		4. TempData Vs ViewBag
	7. ASP.NET Core & API
		1. What is .NET Core, and how it is differ from the .NET Framework?
		2. Explain the concept of RESTful services.
		3. What is ASP.NET Web API?
			1. What are HTTP Status Codes? (100, 200, 300…)
			2. What is the difference in 401, 403 (Unauthorized & Forbidden)
		4. What is Dependency injection? (singleton, transient, scoped)
		5. What is middleware in ASP.NET Core?
		6. What are the various authentication and authorization mechanisms available in ASP.NET Web API.
		7. Security
			1. What is CORS (Cross Origin Resource Sharing)
		8. Explain the concept of Cross-Site Scripting (XSS) and Cross-Site Request Forgery (CSRF).
	8. Testing
		1. What is unit testing? What unit test framework you used?
	9. Performance Optimization
		1. What techniques you used for improving the performance of .NET applications?
		2. How you can achieve caching in your application & improve performance?
	10. JavaScript
		1. How do you declare variables in JavaScript?
			1. What are the differences between var, let, and const?
		2. What are the different ways to create objects in JavaScript?
		3. What is a callback function?
		4. What is promises? What is the difference between promises & callbacks?
		5. What is asynchronous programming in JavaScript?
			1. How do you handle errors in asynchronous JavaScript code?
		6. What is the difference between setTimeout and setInterval?
		7.  
	11. SQL & Entity Framework
		1. What is the difference between index & keys?
			1. Why we need them? (Ans. Candidate, Primary, Unique, foreign key)
			2. Explain the difference between clustered and non-clustered indexes?
		2. What is the database normalization?
		3. What are the different types of joins in SQL?
			1. Explain the differences between INNER JOIN, LEFT JOIN, RIGHT JOIN, and FULL OUTER JOIN.
		4. What is Entity Framework, and what are its advantages?
			1. Explain the differences between Code-First, Database-First, and Model-First approaches in EF.4
		5. Database
			1. Describe the differences between ADO.NET, Entity Framework, and Dapper for data access in .NET.
			2. What is LINQ, and how is it used for querying data?
			3. Discuss the advantages and disadvantages of using an ORM (Object-Relational Mapping) framework like Entity Framework.
	12. Angular
		1. What is Directives
		2. What is Angular component & modules?
	13. Write Program
		1. Write a C# method that takes an array of integers as input and returns the second largest number in the array
		2. Write a C# method that takes a string as input and returns true if the string is a palindrome
		3. Given a list of numbers, find the sum of all even numbers using LINQ.
		
		
		[OOPS Interview Questions - C# (c-sharpcorner.com)](https://www.c-sharpcorner.com/article/oops-interview-questions-c-sharp/)
		
		
		
		   Public class A {
				public A()
				{
					console.writeLine('Default constructor of A')
				}
				public static A()
				{
					console.writeLine('static constructor of A')
				}
		   }
		    
			Public class B: A {
				public B()
				{
					console.writeLine('Default constructor of B')
				}
				public static B()
				{
					console.writeLine('static constructor of B')
				}
		   }
		   
		   Public class C:B {
				public C()
				{
					console.writeLine('Default constructor of C')
				}
				public static C()
				{
					console.writeLine('static constructor of C')
				}
		   }
		   
		   
		static constructor of C
		static constructor of B
		static constructor of A
		Default constructor of A
		Default constructor of B
		Default constructor of C
		


Question
 
	1. Draw a high level system diagram for insurance domain.  
		1. Design multi tenant application
		2. you application will call multiple external insurance provides to fetch quotes
		3. the response should be in 3sec
		4. There will be tenant specific rule on top of the quotes 
		5. Rate limit
		6. Resilience, reliability, retry, polly, caching
	2. Interview question 
		1. What is async design?
		2. How to authorize microservice communication
		3. What is openid + duendo
		4. How you manage sequential picking the messages form service bus
		5. Can you use websocket for quotes fetching
		6. how you handle aggregator of multiple API calls
       3. what is distributed caching


        OOPS
 Microservice pattern and style
 retry
 ceruit breaker 
 CQRS
 strangles 
 SAGA- coeriography
 dotnet core middleware 
 custome middle 
 scope of dontet

 dotnet 8 with c# 12 feature

 middleware and custom 

 web api versioning 
 security=> authentication authorizations
 JWT- client credentailsm auth 2.0 
 open id

 sql injectionsm, xss,   
 input valations
 hardcoded sql query

 api response => gzip how to increase api response 


 sql indexing, sql store procedure performance 
 sql, query optimization


 CI/CD=> pipeline 
 owasp top 10 


 security
 performance
 confidance
 commnunication