# Multi-Agent Travel Planning System

I am Divyesh Jawkhede from IIT Kharagpur and I created this project to solve a problem that almost everyone faces which is the stress of planning a trip. Usually when people plan a vacation they have to open twenty different tabs for flights hotels and things to do and it takes hours or even days to finalize everything. I wanted to build a system where you can just describe your dream trip in a few sentences and the system handles all the heavy lifting for you.

To make this work I decided to use a multi-agent architecture. This is a bit different from normal programs because it uses several specialized AI agents that work together like a team. I programmed one agent to focus entirely on finding the best flight options and another one to look for accommodations that fit the user's budget and style. There is also a dedicated agent that plans out each day of the trip with interesting activities and another one that manages the overall budget and logistics. By breaking the problem down this way the results are much more detailed and accurate than what a single AI model could produce on its own.

On the technical side I used Python and FastAPI for the backend because they are very fast and reliable. I integrated the Agno framework to manage the communication between the agents and used Gemini as the main large language model to give them reasoning capabilities. To get real-world information I used Exa for searching the web and Firecrawl for extracting data from different travel websites. This ensures that the information provided is not just made up but is based on actual current data.

The frontend is built with Next.js and React which allowed me to create a smooth and responsive interface where users can easily input their preferences and view their personalized itineraries. I also used a PostgreSQL database to store all the trip information securely. Building this project taught me a lot about how AI agents can collaborate to solve complex real-world tasks and I am really proud of how it turned out.

Divyesh Jawkhede IIT Kharagpur
