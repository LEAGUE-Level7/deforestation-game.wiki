Welcome to the deforestation-game wiki!

TODO: create another page for these brainstorming notes and link to it here
TODO: fix formatting!

Brainstorming Sesh!

1. Homelessness
     a. Map of local food banks (targeted toward those in need)
     b. Forum
     c. Map of local food banks (targeted toward those who want to help)
     d. Locator to connect people in need with people who want to help
     e. Survival / resource mgmt game 
         i. Play as someone who is struggling - goal is to generate more empathy
         ii. Also gives statistics periodically
2. Dangers of non-car transportation
    a. Game: something like Subway Surfers
        i. Every level shares a fact relating to bike safety
    b. Game: reverse Subway Surfers (car trying to avoid cyclists)
    c. Reporting service for cycling accidents (targeting bystanders)
3. Deforestation
    a. Informational app/game - e.g., rain that you tap and get info
    b. Game: protect forest from corporations coming to cut it down
    c. Resource mgmt game (wood/paper)
        i. Keep forest functioning but also supply the economy (e.g. civilization)
        ii. Goal: to educate how to use resources responsibly (sustainability)
        iii. Show the repercussions of user decisions
        iv. Important: keep balanced
        v. Introduce random events like forest fires

Homework!
    - pick a game to all try to get on the same page in terms of expectations/
      model for our game
        - Civilization 6!!!!!!!

Minimum Viable Product (MVP)
============================
Game ideas
1. Items involved
    a. 3-4 resources 
    b. forest resources
    c. people's happiness
2. Actions
    a. The games throws out random events
    b. The player makes a decision (e.g. benefit environment, benefit corporation)
3. Player Identity
    a. Non-eco-minded corporation?
    b. Evo-minded corporation?
4. Win conditions
    a. Corporation -> making more $ than competitors
    b. Criteria by a certain time
        i. Achieve equilibrium by a certain time
5. Lose conditions
    a. Forest gone (or 75% gone etc)
    b. Corporation goes bankrupt
    c. Lose investor/stakeholder(/public?) support
6. UI
    a. 3d top-down 
    b. text-based
    c. 2d w/shapes
    d. stationary user who is sitting in an office making decisions 
    e. focus on story over graphics

Stationary user making decisions
1. Feedback
    a. Bars at the top (a la health bar but for public opinion)
        i. public opinion
        ii. funding/finances
        iii. available resources
        iv. staff?
        v. CO2 gauge
    b. Speech bubbles
    c. Newspaper headlines
    d. Social media feed w/public opinion
2. Player Type
    a. Paper manufacturing company X (can choose to be eco friendly or not)
3. Game Play
    a. Episode-like prompts (daily)
        i. Make choices 
        ii. See repercussions
            A. Bars - underlying values for each category that get updated
        iii. Core: better for company = worse for environment & vice versa, need to balance
    b. Display facts about deforestation periodically
    c. Turn = series of decisions made (in a day) 
        i. After that turn, you can see the repercussions from your decisions
    d. In-app "purchases" or something you earn periodically that helps you in the game?
4. Win/Lose conditions  
    a. 1 year => business is considered successful
    b. If fail miserably you can be stopped 
        i. bankrupt
        ii. resign due to public disgrace
    c. Indefinite mode (no win condition)

Technology
1. Unity

Parts of the game
1. Models (things in the game UI)
2. Data
    a. Acres of trees cut down
    b. Acres of trees in forest
    c. $ that the company happiness
    d. Approval rating (as percentage)
    e. # of followers
3. Logic acting on that data
4. State management / state machine
    a. Menu
        i. play game
        ii. play saved game
        iii. settings (change size of text, disable sounds, etc)
    b. "Episode" state
    c. Newspaper view
    d. Social media feed view
    e. Win/Lose screen
5. Write the prompts & associate the decisions with value adjustments
    a. Company goal approaching - do you cut down trees at higher rate to reach it?
    b. Union strike
    c. New law that limits amount of trees you can cut down / where you can cut trees down
6. Write facts to display while game is loading
    a. Lack of trees -> more CO2
7. Some way to save game state

Game Name Ideas:
1. Collecting Paper
2. Papeles Por Favor

Game Slogans
1. "We have to TREEt the environment better"

What type of UI
1. Text-based game lets us focus on the meat of the game instead of the visuals - can potentially do more
2. Mix - both visuals and text (maybe text in between the batches of decisions)
3. Simple visuals that convey the context of what is happening in the game - e.g., light day/dark night
4. People with chat boxes that have dialog bubbles

What do people want to work on?
1. Backend - Adi, Ryland
2. UI (menus/controls) - Cindy, Ryland, Kevin
3. Graphics/Art - Nadia, Kevin

Approaches to starting
1. Separate projects -> combine later
2. Boilerplate project (Unity template?) -> everyone works off of that

Next steps!
- Manage text since a lot of the game revolves around that
- Story at beginning (intro)
- Create a skeleton for the app
- Decide on the visual design of the game
    - Start with placeholder visuals
    - Pixel art later on
- Build a prototype so everyone is on the same page
    - proto.io / GIMP / InVisionApp.com
        - App flow / mock up (user interface)
    - Includes the core mechanics 
        - Core logic?
- First scrum master: Nadia!

- Next class:
    - Start prototype
    - Solidify what the game play will be like (core mechanics)
    - Pick some scenarios