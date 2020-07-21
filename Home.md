Welcome to the deforestation-game wiki!

TODO: create another page for these brainstorming notes and link to it here
TODO: fix formatting!

# Brainstorming Sesh!

1. Homelessness
     1. Map of local food banks (targeted toward those in need)
     2. Forum
     3. Map of local food banks (targeted toward those who want to help)
     4. Locator to connect people in need with people who want to help
     5. Survival / resource mgmt game 
         1. Play as someone who is struggling - goal is to generate more empathy
         2. Also gives statistics periodically
2. Dangers of non-car transportation
    1. Game: something like Subway Surfers
        1. Every level shares a fact relating to bike safety
    2. Game: reverse Subway Surfers (car trying to avoid cyclists)
    3. Reporting service for cycling accidents (targeting bystanders)
3. Deforestation
    1. Informational app/game - e.g., rain that you tap and get info
    2. Game: protect forest from corporations coming to cut it down
    3. Resource mgmt game (wood/paper)
        1. Keep forest functioning but also supply the economy (e.g. civilization)
        2. Goal: to educate how to use resources responsibly (sustainability)
        3. Show the repercussions of user decisions
        4. Important: keep balanced
        5. Introduce random events like forest fires

Homework!
    - pick a game to all try to get on the same page in terms of expectations/
      model for our game
        - Civilization 6!!!!!!!

# Minimum Viable Product (MVP)

Game ideas
1. Items involved
    1. 3-4 resources 
    2. forest resources
    3. people's happiness
2. Actions
    1. The games throws out random events
    2. The player makes a decision (e.g. benefit environment, benefit corporation)
3. Player Identity
    1. Non-eco-minded corporation?
    2. Evo-minded corporation?
4. Win conditions
    1. Corporation -> making more $ than competitors
    2. Criteria by a certain time
        1. Achieve equilibrium by a certain time
5. Lose conditions
    1. Forest gone (or 75% gone etc)
    2. Corporation goes bankrupt
    3. Lose investor/stakeholder(/public?) support
6. UI
    1. 3d top-down 
    2. text-based
    3. 2d w/shapes
    4. stationary user who is sitting in an office making decisions 
    5. focus on story over graphics

# Gameplay: stationary user making decisions
1. Feedback
    1. Bars at the top (a la health bar)
        1. public opinion
        2. funding/finances
        3. available resources
        4. staff
        5. CO2 gauge
    2. Speech bubbles
    3. Newspaper headlines
    4. Social media feed w/public opinion
2. Player Type
    1. Paper manufacturing company X (can choose to be eco friendly or not)
3. Game Play
    1. Episode-like prompts (daily)
        1. Make choices 
        2. See repercussions
            1. Bars - underlying values for each category that get updated
        3. Core: better for company = worse for environment & vice versa, need to balance
    2. Display facts about deforestation periodically
    3. Turn = series of decisions made (in a day) 
        1. After that turn, you can see the repercussions from your decisions
    4. In-app "purchases" or something you earn periodically that helps you in the game?
4. Win/Lose conditions  
    1. 1 year => business is considered successful
    2. If fail miserably you can be stopped 
        1. bankrupt
        2. resign due to public disgrace
    3. Indefinite mode (no win condition)

# Technology
1. Unity (unanimous) 

# Parts of the game
1. Models (things in the game UI)
2. Data
    1. Acres of trees cut down
    2. Acres of trees in forest
    3. $ that the company happiness
    4. Approval rating (as percentage)
    5. Number of followers
3. Logic acting on that data
4. State management / state machine
    1. Menu
        1. play game
        2. play saved game
        3. settings (change size of text, disable sounds, etc)
    2. "Episode" state
    3. Newspaper view
    4. Social media feed view
    5. Win/Lose screen
5. Write the prompts & associate the decisions with value adjustments
    1. Company goal approaching - do you cut down trees at higher rate to reach it?
    2. Union strike
    3. New law that limits amount of trees you can cut down / where you can cut trees down
6. Write facts to display while game is loading
    1. Lack of trees -> more CO2
7. Some way to save game state

# Game Name Ideas:
1. Collecting Paper
2. Papeles Por Favor

# Game Slogans
1. "We have to TREEt the environment better"

# UI Brainstorming
1. Text-based game lets us focus on the meat of the game instead of the visuals - can potentially do more
2. Mix - both visuals and text (maybe text in between the batches of decisions)
3. Simple visuals that convey the context of what is happening in the game - e.g., light day/dark night
4. People with chat boxes that have dialog bubbles

# What do people want to work on?
1. Backend - Adi, Ryland
2. UI (menus/controls) - Cindy, Ryland, Kevin
3. Graphics/Art - Nadia, Kevin

# Approaches to starting
1. Separate projects -> combine later
2. Boilerplate project (Unity template?) -> everyone works off of that