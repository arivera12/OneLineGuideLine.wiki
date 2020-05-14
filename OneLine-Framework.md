# What we will be talking about
- What is OneLine Framework?
- What is OneLine principles?
- What is OneLine architecture?
- What is OneLine goal and how this framework differs from the others frameworks?
- Which are OneLine benefits and how this helps development?
- Which languages or technologies are supported?
- What is OneLine road map?
- How can I contribute to this project?

- In summary.

## What is OneLine Framework?

OneLine is an abstraction standardized redefined framework.

## What are OneLine principles?

OneLine follows the same principles that we already know

- Abstraction
- Inheritance
- Composition
- Divide and Conquer
- Single Responsibility
- Separation of Concerns
- KISS (Keep It Simple, Stupid)
- DRY (Don't Repeat Yourself)
- YAGNI (You Aren't Gonna Need It)
- DNA (Do Not Assume)

Seems funny isn't? 

But yes this principles even if we are talking about programming world this principles can be applied to our daily lives. 

We don't need to be religious or even believe in god to be a good person but we need to have principles. 

Principles are what define us as a person. 

On top of our principles we have standards.

On top of our standards we give definition/meaning to our standards and principles.

Never forget about this 3 things:

1. Principles
2. Standards
3. Definitions 

This are the keywords to design and develop successful software.

Now believe me, if you are developing without any principles/standards/definitions you are doing it wrong

It took 10 years to realize than I were developing the wrong way since I started.

There are even developers that never realize this.

## What is OneLine architecture?

Well this is a hard question to maintain this answer over time.

Technology changes so drastically over the time that seems hard to be updated to what is new on development world.

OneLine uses a Redefined way to work and develop on top on web API (Application Programming Interface) and SPA (Single Page Application) architectures.

### Client Side

Client side seems to be the most hard thing on the development on every project.

But OneLine on top of [Blazor](https://www.google.com/search?q=blazor) which is a SPA framework seems to tackle this in a very nice, simple and easy way using componentization (component-based development) principles.

OneLine manages every component using base classes to manage forms and views.

This base classes gives a high level of abstraction and resolve the basic patterns of a form or view.

This base classes principles can be reused on other types of applications (CLI (command line interface), tools, desktop, tablet, mobile apps) and even re-implemented or ported to other languages. 

### Server side

- Data is exchanged in JSON (Input and Output) and/or binary (blobs) formats.
- Database transaction excluding search operation are auto audited.
- Exception that may occur are recorded.
- Search of record list is always paged.
- Response from the server have a base API response structure.
- Data list model is capable to download/upload on *.csv format 
  - Not sure of this but as far as I know .csv files format are the lightest weight format.
- _Redefined Repository/Service Design Pattern_ as **Database Context Extended As Repository Service**

Take note that a *.csv format file are lightweight and can be parsed and read by Excel or any like Excel software.  

### Common/Shared

OneLine with the help of Blazor we can share our models, services, validations on client side and server side as well.

This is one of the biggest plus on any framework developed on top web assembly, we can share everything.

This should be the heart of our application apart from the database transactions.

## What is OneLine goal and how this framework differs from the others frameworks?

OneLine tries to abstract development efforts breaking common development patterns in a redefined way.

### But how? 

Just by starting off from general and specific applications behaviors.

### How this can be achieve? 

1. Defining generic interfaces/headers.
2. Applying the appropriate implementations.
3. Use actions and/or events callbacks between a task.
4. Use actions before and/or after any specific task execution inside a task.
5. Everything should be overridable.

### What are this action and/or events?

This action and/or events are just callbacks that can be listened to perform derived actions or Tasks.
 
This is were we decide what actions and/or Tasks to perform Before, On, or After any Task.

All actions and/or events should be classified as a general or particular case use.

Take note that OneLine may use open source libraries to achieve resolving tasks more easier and faster.

### What is the key?

The key are callbacks and overridable methods/functions.

## Which are OneLine benefits and how this helps development?

- Extreme fast, optimized and high level development
- Reduces development bugs or errors margin to almost 0%.
- Increase developers productivity starting from 500% to 1200%.
- The development from scratch application real estimated time will be cut from 62% to 84%.
- Less coding to resolve general or specific software patterns.
- Less code is easier and less hard to maintain.

Take note that this approximate percents have been calculated based on my development experience based hard data management applications nature and also comparing real scratch application development vs going on top of OneLine.

## Which languages or technologies are supported?

OneLine was originated developed on 2014 on top of PHP but I left using PHP years ago for various reasons.

OneLine is on top of c# using net standard.

## What is OneLine road map?

Please follow this [link](https://github.com/arivera12/OneLine) for details.
 
## How can I contribute to this project?

Please follow this [link](https://github.com/arivera12/OneLine) for details.

## In summary

- OneLine have principles, standards and definitions.
- OneLine is a framework that tries to resolve real problems in a standardized redefined way.
- OneLine will be adding new standards and definitions over time but maintaining the same principles.
- OneLine should be used on brand new application development.
  - On migrating existing application we will provide a guideline for this.
- What is from or should stay on the server side stays in the server.
- What is from or should stay on the client side stays in the client.
- OneLine is recyclable, what should be common or shared on both sides is already shared on both sides server and client.
