Change logs:
- Work split changed from one layer per person to one button per person, each with all three layers. Nov 11, we renamed issues #8 and #26 and created #28.
- The Add button first saved through FastAPI. After the Oracle DB was connected, it was changed to Next.js

Technology used:
- Next.js, React, TypeScript, Tailwind, bun
- SQLDeveloper
- Oracle database with the oracledb driver, called through Next.js server actions
- Mermaid & Lucid for the design diagrams
- GitHub for version control and merging work
- Patterns: service layer (wardrobeService.ts), repository (wardrobeRepository.ts), controller (WardrobeController.ts)


Contributions and Design Decisions:
Work was split on based on previous sprint and what each person help create mock ups for.
1. Rahul Sharma - Add button (Upload Clothing Item), issue #26, PR #27, 100%.
2. Spandan Khadka - Edit Button (Edit Clothing Item) 100%
3. Declan Buckley - Creation of DB, Retrieval from DB, Search and Filtering - Issue #8, PR #28, 100%


Design Decisions (In /docs):

https://github.com/declanbuckley6218/stAIlistic/tree/main/docs/diagrams


Software Reuse:
1. Add button (Rahul):
   - Button and Input from components/ui
   - Spandan's update function in WardrobeDatabaseService.ts, used as the model for the insert
   - The ClothingItem interface from types/wardrobe.ts and the existing WardrobeGrid to show the new item
   - How reuse helped: the form matches the page and the grid needed no change.
2. Edit Button (Spandan):
   - Button and Input from components/ui
   - The UploadDialog layout, reused for EditDialog
   - The ClothingItem interface from types/wardrobe.ts and the existing WardrobeGrid to show the updated item
   - Reuse was beneficial because we already had the foundation, so we could build this feature with few code changes.
3. Retrieval from DB & Filtering (Declan)
   - UI Components.
   - Existing filter toggles (adapted to work)
   - ClothingItem Interface
   - Wardrobe grid to serve the items from DB.
   - Reuse helped not having spend too much on the frontend and rather focus on the actually DB connection and implementation of logic to enable         searching since we already the UI that could be reused. One struggle was trying to implement the same search bar into a different page as it didn't align as well, so a similar, adjusted version was used.
