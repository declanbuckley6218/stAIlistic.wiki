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
1. Spandan Khadka - User authentication (signin,signup, & logout) and adding a shared layout(sidebar) to all the pages. Issue #36 & #40 PR #37 & 41.
2. Rahul Sharma - Patriot AI Integration and creating outfit generator - Issue #42 PR #43
3. Declan Buckley - Created outfitter page, revamped dashboard to look like other pages and major appearances change. Issue #38 PR #39& 44

### Design Decisions (In /docs):

https://github.com/declanbuckley6218/stAIlistic/blob/main/docs/diagrams/ai-outfit.md

# Software Reuse

If you have reused code (methods, classes, components, etc.), provide details of the
elements that have been reused and include attributions to the original author(s) [if you
followed tutorials, stack overflow posts, etc., include links to those as well]. Also discuss if
reuse was beneficial (why/why not).

# Agreement minutes with the GTA

We agreed that our main feature for this sprint will be a AI generation feature, issue #42. This was successfully implemented in this sprint.

# Takeaways from UX design, software design and implementation

Provide details on how UX design refined your product. You must indicate and justify at
least three in screenshots of your product.
Additionally, provide two examples where your team identified a problem during design
rather than implementation. Include documentation screenshots.