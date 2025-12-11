We integrated agents to enhance our ML search component (#5).

Agent 1: Search Agent
* Creates queries out of the users question/query to better suit semantic KNN searches.
* Searches our PostgreSQL database with pgvector for attractions matching the user's natural language query using KNN. 
* Returns relevant attractions with descriptions, ratings, addresses, and types.

Agent 2: Planner Agent
* Receives the search results from Agent 1
* Uses research to create a organized response to the users query. 
* Includes suggestions based on researched data and information given in the query (for example suggesting a time to visit). 

This enhances user experience because, unlike our discovery page (just semantic querying), the user does not just receive information about events, but our Planner Agent also filters through the semantically similar attractions and gives suggestions based on the user query and the attractions. The Planner Agent serves as a filter for irrelevant semantic query results and a way to better organize the data the user receives that better answers more complex queries. Our Search Agent is also able to extract the intent of the user from the query and search phrases that better suit a KNN search.

To integrate this component, we added a chat button on the discovery page so the user still has the option of semantically searching themselves or opening the chat and asking a more complex query/question. We implemented the agent using Google's genai Python package to prompt gemini-2.0-flash.

We create a prompt for the search agent, then parse its response. This response contains two queries which we use to perform KNN and gather possible attractions from the database. 
Then we use these results and a second prompt for the Planner Agent to look at the users query, and the results to format and stream back a response. 
[Implementation File](https://github.com/CSCI-40500-Fall-2025/project-project-13/blob/main/backend/app/services/agents.py)
