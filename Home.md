Rationale for building the system   

The members of the group all connected on the struggles of building outfits when discussing potential projects to build for the class. After one member suggested an outfit picker, everyone was onboard. The solution to struggling with making outfits is an AI powered outfit-picking web app which uses clothing you have and tailors outfits towards events you need them for.  

While there are several resources out there to help you garner inspiration and guide outfit choices, such as Pinterest and other AI powered solutions, Stailistic differs and is unique in that its goal is to not only create outfits, but to teach you how to as well. Another distinct feature is the custom event creations and scheduling to automatically provide users with new outfits for scheduled events, custom defined by the user for their tailored needs. 

 

Methodology used    

The process used to gather, analyze, and validate the requirements for the system was based on the struggles we had on building an outfit every day. We looked at what we struggled at, what worked currently, and what we hoped for an AI system could help solve. This resulted in us coming up with the main requirements this system must have: An AI Outfit picker, clothing storage system, and our favorite outfits. We landed on this requirement based on the struggle we had and what we hoped to solve and based on what other apps currently have and what they lack. We evaluate each requirement based on three criteria. It had to be valid, meaning it solved a real struggle. The requirements together had to cover the full problem from storing clothes to picking and saving each outfit. Each requirement had to be feasible to build within our timeframe. To validate them, plan to write each requirement as user stories and review them with feedback after each sprint. 

 

Our development process is based on Feature-Driven Development (FDD), so we can deliver our main features in a quicker timeframe and have users give feedback based on the features they see and what they would like to see. Extreme Programming practices like pair programming and frequent testing also help keep our code quality high and each to maintain. Scrum organizes our work into sprints. 

We are focusing on features because of the Agile value of working software over comprehensive documentation: users can try real features instead of just reading plans. User stories are also being used to refine each feature because they reflect the value of the customer, and each story will describe a feature from the user’s point of view. This will help the team be more focused on the needs of the user and make building large features easier to break down and test. We are also developing in two week sprints, where each sprint will deliver a working piece of the app, starting with the clothing storage system. 

 

Requirements Engineering as addressing user needs 

People struggle with making outfits and understanding what looks good and works for them. They also forget items in their closet and end up leaving clothes unused and wasted. Here’s how our features help: 

‘Outfitter’: Outfit Picking powered by AI 

Is the main goal for the website, creating outfits for users to wear and learn from. 

As the main feature, the target user is all of them, and it is the main, overarching system used. 

Hypothetical User Stories:  

WITHOUT feature: “I went onto Stailistic hoping to have cool outfits made for me but instead it just made random comments and didn’t really help at all. There was no real use in the site.” 

WITH feature: “I was having a lot of difficulties not only creating outfits but understanding the sciences behind them. When I used Stailisting for outfit creation, I was able to see wonderful outfits and learn about how they were created, in terms of colors, layers, fits, proportions and more!”  

 

‘Educator’: Informational and Educational breakdowns on style choices 

The second priority of the website and a standout feature is empowering users to make their own design decisions without assistance for the app. 

Targets users hoping to increase their own understandings and learn about styling. Uses the created outfits to provide explanations into the outfit choices. Is a higher priority because it is one of the most beneficial components to the user directly, both on and off the app. 

‘Wardrobe’: Database storage of user clothing 

While not directly seeable to the user, its functionality enables rapid personalized outfit solutions for the user, even though it is a primarily backend feature. Crucial to add because without, the app would be slow and difficult to use. It enables users to use their own clothing and manage their own clothes and wardrobes. 

Targets all users and enables them to use their own clothing for outfits and manage their wardrobe. Connects to all components of the system. 

‘Scheduler’: Customized scheduling and event creation. 

Another defining feature for the web app; allows the users outfit creations to directly apply to their needs and be automatically scheduled to help manage time and save stress. 

The target user for this feature is anyone with several scheduled events they need to have outfits for, and it will be super easy to schedule the events needed. Once scheduled, a backend Cron scheduled job will trigger and create solutions based on what they need for the event. Will take stress off for users as it is automated. 