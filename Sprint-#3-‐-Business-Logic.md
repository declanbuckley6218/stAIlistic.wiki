Change logs:
- Work split changed from one layer per person to one button per person, each with all three layers.


Technology used:
- Next.js, React, TypeScript, Tailwind
- FastAPI for the POST /items endpoint
- Mermaid for the design diagrams
- Patterns: service layer (wardrobeService.ts holds the rules), repository (wardrobeRepository.ts holds the logic of how an item is saved)


Contributions and Design Decisions:
1. Rahul Sharma - Add button (Upload Clothing Item), issue #26, PR #27, 100%.
   - Design: docs/diagrams/add-button.md (conceptual class, detailed class, two sequence diagrams)
   - Verified by Spandan in PR #27.


Software Reuse:
1. Add button (Rahul):
   - Button and Input from components/ui
   - FastAPI CORSMiddleware (https://fastapi.tiangolo.com/tutorial/cors/)
   - The ClothingItem interface from types/wardrobe.ts and the existing WardrobeGrid to show the new item
   - How reuse helped: the form matches the page and the grid needed no change.