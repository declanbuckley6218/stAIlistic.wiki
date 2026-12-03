# Change Log

1. AI request: we first planned to send a photo of every clothing item to the AI. Now we send a list with each item's name, type, color, material and tags. The text list is much faster and cheaper, while using images would be slow and would use too many tokens on Patriot AI. We identified this at the start of this sprint while testing with Patriot AI.

# Technology used

* Next.js, React, TypeScript, Tailwind, bun
* Oracle database with the oracledb driver, called through Next.js server actions
* SQLDeveloper
* Patriot AI API project (gpt-4.1) for outfit generation
* shadcn/ui components and lucide-react icons
* Mermaid & Lucid for the design diagrams
* GitHub for version control, issues, the project board and pull requests
* Patterns:
  * Service layer (wardrobeService.ts, outfitterService.ts, outfitAiService.ts)
  * Repository (wardrobeRepository.ts)
  * Controller (WardrobeController.ts)
  * Shared layout for the sidebar ((main)/layout.tsx)
  * One shared database connection pool (oracleConnectionCreator.ts)

# Contributions and Design Decisions

Work was split on based on previous sprint and what each person help create mock ups for.
1. Spandan Khadka - User authentication (signin,signup, & logout) and adding a shared layout(sidebar) to all the pages. Issues #36, #40. PRs #37, #41. Also GitHub updating. 100%
2. Rahul Sharma - Patriot AI integration for the outfit generator: outfitAiService.ts, generateOutfit in outfitterActions.ts, the Ask AI box in the outfit form. Issue #42, PR #43 (reviewed and approved by Declan). 100%
3. Declan Buckley - Created outfitter page and manual outfit creation, revamped dashboard to look like other pages and major appearances change. Issue #38. PRs #39, #44. 100%

### Design Decisions (In /docs):

https://github.com/declanbuckley6218/stAIlistic/tree/main/docs/diagrams
- AI outfit generation (Rahul): ai-outfit.md - reviewed in PR #43
- Login, sign up and logout (Spandan): AuthDiagram.md - PR #46
- Outfitter page (Declan): FinalSprintDiagramsDeclan.md - PR #45

# Software Reuse
There were several components and pieces of code reused to make the development easier. 
To name a few:
* The button for all wardrobe and outfit uploading and creating are the same reused <Button> component
* The search bars on the pages and in the dashboard
* The page column headers 
* The search logic is almost identical wherever implemented
* The search bars and filters are all one component

  Code reuse made the progression of coding exponentially increase in speed as it was far easier to get things done not only understanding what needed to happen but also just being abele to rinse and repeat without starting form scratch. There were sometimes issues when it came to making things apply accurately were reused but a much simpler issue than having nothing to start with.

AI outfit generation (Rahul):
- Declan's CreateOutfitDialogue form and his createOutfit action. The AI answer fills the same form, so saving needed no new code.
- getWardrobeItems to load the wardrobe sent to the AI.
- Buttons and the SaveOutfitInput type.
- Reuse was beneficial: the feature is one new file and small changes to existing ones.

Outside code:
- components/ui is from shadcn/ui (https://ui.shadcn.com). Icons are from lucide-react (https://lucide.dev).

# Agreement minutes with the GTA

We showed the GTA the pending work from the last sprint during the last meeting (November 20), and also showed the more detailed wardrobe card and delete button.
For this final sprint, we agreed that our main feature will be AI outfit generation on the outfits page (issue #42), together with the outfit page (#38). 
- All data comes from the database, nothing hard coded. Clothes and outfits can be changed by the user and are saved.
- AI through Patriot AI.

# Takeaways from UX design, software design and implementation
UX design Take: 

UX (the Ask AI box in the outfit form)
The Generate button first did nothing. Now it opens the form with one extra box that asks "what should I wear for this occasion?". The user only picks an occasion. The question and the AI answer are shown as text, and the user can still change anything before saving. This keeps the user in control and does not add a new page to learn.
<img width="2600" height="1440" alt="1-ux-sidebar-navigation" src="https://github.com/user-attachments/assets/85509c13-3334-418c-a76f-a6fd89f2b1f6" />
<img width="2600" height="1440" alt="2-ux-ask-ai-box" src="https://github.com/user-attachments/assets/e3afdab0-09b7-479b-96ba-bf409809fea9" />

Software Design Takeaway:
* Splitting the app into the Ul, the controllers and services, and the database kept things organized as we added more features.
* Each layer had its own job, so it was easier to divide work across the team
* We could change one layer without breaking the others, like adding real user accounts without rewriting every page
* It took more classes and setup at the start, but adding features later was a lot easier

Software Implementation Takeaway:
* Building reusable components early kept the app consistent and saved us from writing the same code twice
* Connecting the frontend to the database was where most of our bugs came from, so we tested those parts the most
* Retesting the main features after big changes caught bugs we wouldn't have noticed.
* Shortcuts like hardcoding "user 1" helped us move fast early, but we had to go back and clean them up

Problems found during design -
1. An outfit needs at least 3 items. The second sequence diagram (ai-outfit.md) covers a wardrobe with fewer than 3 items, so the AI is never called and the form shows a message instead.

# Next for our product

The next step to our product is refining the AI feature we currently have. The outfitter generator currently relies on the user providing good information about their clothing item, this could be made easier for the user by making it so every time a user uploads a clothing, a AI provides details about the clothing so the user doesn't have to worry about it.