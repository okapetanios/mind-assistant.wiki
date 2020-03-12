# Heroku Link

https://infinite-badlands-23294.herokuapp.com/

# Overview

The icanhazdadjoke API serves as a collection of dad jokes to be displayed. The system provides a means to fetch a random joke, a specific joke or jokes in a variety of formats.

# API Response

text/html – HTML response (default)

application/json – JSON response

text/plain – Plain text response

# User Manual

icanhazdadjoke Documentation

**GET** https://icanhazdadjoke.com/

This is the default fetch for the API and will return a random dad joke.

For example:

https://icanhazdadjoke.com/

Will return: 

    {
    "id": "R7UfaahVfFd", 
    "joke": "My dog used to chase people on a bike a lot. It got so bad I had to take his bike away.", 
    "status": 200
    }


**GET** https://icanhazdadjoke.com/j/<joke_id>

This will return a specific dad joke.

For example:

https://icanhazdadjoke.com/R7UfaahVfFd

Will return:

    {
    "id": "R7UfaahVfFd", 
    "joke": "My dog used to chase people on a bike a lot. It got so bad I had to take his bike away.", 
    "status": 200
    } 

**GET** https://icanhazdadjoke.com/search

This will search for dad jokes and return 20 results.

For example:

https://icanhazdadjoke.com/search

Will return:

    { 
    "current_page": 1,
    "limit": 20, 
    "next_page": 2,
    "previous_page": 1, 
    "results":[{ 
        "id": "M7wPC5wPKBd", 
        "joke": "Did you hear the one about the guy with the broken hearing aid? Neither did he."
        },
        { 
        "id": "MRZ0LJtHQCd", 
        "joke": "What do you call a fly without wings? A walk."
        }, 
        ...
        { 
        "id": "usrcaMuszd", 
        "joke": "What's the worst thing about ancient history class? The teachers tend to Babylon."
        }], 
    "search_term": "", 
    "status": 200, 
    "total_jokes": 307, 
    "total_pages": 15 
    }

**GET** https://icanhazdadjoke.com/search?term=<search_term>

This will search through the jokes and return jokes that match the search term.

For example:

https://icanhazdadjoke.com/search?term=hipster

Will return:

    { 
    "current_page": 1, 
    "limit": 20, 
    "next_page": 1, 
    "previous_page": 1, 
    "results": [{ 
        "id": "GlGBIY0wAAd", 
        "joke": "How much does a hipster weigh? An instagram."
        },
        { 
        "id": "xc21Lmbxcib", 
        "joke": "How did the hipster burn the roof of his mouth? He ate the pizza before it was cool."
        }], 
    "search_term": "hipster", 
    "status": 200, 
    "total_jokes": 2, 
    "total_pages": 1
    }