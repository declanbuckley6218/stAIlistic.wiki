# Change Log

We changed how we handled the AI calls, rather then each call sending a images of all the clothes, it instead just sends a array that contains information about a user wardrobe. We identified this change when testing with PatriotAI and we realized sending images were too inefficient.  This change,from images to a array, makes the calls be faster and cheaper to run.  

# Technology used

* Next.js, React, TypeScript, Tailwind, bun
* SQLDeveloper
* Oracle database with the oracledb driver, called through Next.js server actions
* PatriotAI for AI generation.
* Mermaid & Lucid for the design diagrams
* GitHub for version control and merging work
* Patterns: service layer (wardrobeService.ts), repository (wardrobeRepository.ts), controller (WardrobeController.ts)

# Contributions and Design Decisions

Work was split on based on previous sprint and what each person help create mock ups for.
1. Spandan Khadka - User authentication (signin,signup, & logout) and adding a shared layout(sidebar) to all the pages. Issue #36 & #40 PR #37 & 41. Also completed GitHub updating.
2. Rahul Sharma - Patriot AI Integration for outfit generator - Issue #42 PR #43
3. Declan Buckley - Created outfitter page and manual outfit creation, revamped dashboard to look like other pages and major appearances change. Issue #38 PR #39, #44

### Design Decisions (In /docs):

https://github.com/declanbuckley6218/stAIlistic/blob/main/docs/diagrams/ai-outfit.md

# Software Reuse
There were several components and pieces of code reused to make the development easier. 
To name a few:
* The button for all wardrobe and outfit uploading and creating are the same reused <Button> component
* The search bars on the pages and in the dashboard
* The page column headers 
* The search logic is almost identical wherever implemented
* The search bars and filters are all one component

  Code reuse made the progression of coding exponentially increase in speed as it was far easier to get things done not only understanding what needed to happen but also just being abele to rinse and repeat without starting form scratch. There were sometimes issues when it came to making things apply accurately were reused but a much simpler issue than having nothing to start with.

# Agreement minutes with the GTA

We agreed that our main feature for this sprint will be a AI generation feature and the outfit page, issue #42. This was successfully implemented in this sprint.

# Takeaways from UX design, software design and implementation

Provide details on how UX design refined your product. You must indicate and justify at
least three in screenshots of your product.
Additionally, provide two examples where your team identified a problem during design
rather than implementation. Include documentation screenshots.

# Next for our product

The next step to our product isrefining the AI feature we currently have. The outfitter generator currently relies on the user providing good information about their clothing item, this could be made easier for the user by making it so every time a user uploads a clothing, a AI provides details about the clothing so the user doesn't have to worry about it.