Markdown
# AI Image Generation Workflow

## Step 1 — Reference Images

- **Collect reference visuals:** Gather reference designs, logos, and layout examples that match the style you want.

### Example

<img src="https://github.com/user-attachments/assets/5e3f964c-ac61-4814-ae72-26a1e8c65b1a" alt="Reference image example" width="400" height="450" />

---

## Step 2 — Prompting & Detailing

- **Build the prompt:** Focus on **prompt architecture and detail**, specifying layout consistency, brand replacements, and target platform constraints.

```text
I need to create a Travel Agency Advertisement Design for Meta ads. I have attached a logo and images for reference. Keep the same overall design layout, but update the logo, set the location to Kerala, and use the phone number 888999889.
Step 3 — Critique & Refine
Run an audit: Review your generated output using an audit checklist.

Iterate and polish: Refine the images until they meet your quality standard.

Flyer Analysis Prompt (Remove an AI-Generated Look)
Copy and use this prompt to audit a flyer and spot generic or AI-looking flaws before making edits:

Plaintext
Analyze this flyer as a senior graphic designer and art director. Evaluate the design based on:
- Visual hierarchy
- Composition and balance
- Typography
- Spacing and alignment
- Color usage
- Image treatment
- Readability
- Overall visual impact

Identify the biggest problems that make the design feel generic or AI-generated, and give specific recommendations to improve each one.

Note: Do not redesign it yet. First, explain what needs to be improved.
Flyer Redesign Prompt (Apply Critique)
Copy and use this prompt after the analysis to generate the updated design:

Plaintext
Now redesign the flyer based on your critique.
- Keep all event information accurate while improving composition, visual hierarchy, typography, spacing, imagery, and overall art direction.
- Make the result feel intentional, polished, and professionally designed rather than like a generic AI-generated flyer.
- Remove unwanted text.

<ElicitationsGroup message="Would you like to refine this README further?">
  <Elicitation label="Expand the Step 3 audit checklist" query="Expand the Step 3 audit checklist in this GitHub README with concrete checks for text rendering, layout alignment, and brand consistency."/>
  <Elicitation label="Add a Table of Contents and usage tips" query="Add a Table of Contents and quick usage instructions at the top of this GitHub README for AI image generation."/>
</ElicitationsGroup>
