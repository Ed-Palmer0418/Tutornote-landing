# TutorNote AI landing page

A four-page responsive website for TutorNote AI, a prototype that helps tutors
at small tuition centres turn lesson notes into parent progress reports.

Project for **BELLS Module 1: UX Design and User Interface Theory**, by Edward.
The TutorNote AI prototype shown in the screenshots was built earlier, for Module 8.

## Open it

Open `index.html` in a browser. There is nothing to install: Bootstrap 5.3.9 and
the fonts are included in the project.

## Pages

| File | Purpose |
|---|---|
| `index.html` | The problem, who it is for, and the main benefit |
| `how-it-works.html` | Four steps with screenshots, and the automatic checks |
| `sample-report.html` | A sample parent report and practice questions |
| `faq-contact.html` | FAQ and a demo contact form (nothing is sent) |

## Where each requirement is met

| Requirement | Where |
|---|---|
| Target user group and problem | `index.html`, hero and the section below it |
| Features that solve the problem | `how-it-works.html`, `sample-report.html` |
| Inner site navigation | Navbar and footer on every page |
| Other HTML elements | `nav`, `main`, `section`, `article`, `table`, `form`, `ul`, `img` and more |
| Semantic HTML and accessibility | Skip link, labelled `nav`, one `h1` per page, `ol` for the steps, table `caption` and `scope`, form labels, alt text, visible keyboard focus |
| Font properties | `css/style.css`, parts 1 and 2 |
| ID selector | `#hero`, `#contact-form` |
| Class selector | `.notebook`, `.report-preview`, `.step` and more |
| Padding and margin | `.section`, `.step-number` and more |
| Media queries | `css/style.css`, part 8 |
| Three framework components | Bootstrap navbar, cards, accordion (also alert and badge) |
| Framework layout tool | Bootstrap grid: `container`, `row`, `col-lg-*`, and `col-12 col-md-4` for the three cards on `index.html` |
| AI-generated responsive layout | `.notes-to-report` flexbox and the Bootstrap grid, see below |
| AI-generated hero image and logo | `images/hero.png`, `images/logo.png` |
| Public web address | <https://ed-palmer0418.github.io/Tutornote-landing/> ||

## Use of generative AI

| Item | Tool | Prompt |
|---|---|---|
| Page layouts, HTML, CSS, JavaScript and page text | Claude (Claude Opus 5.5) | "Build this as a new four-page Bootstrap site for TutorNote AI, with placeholders for your two images, and send it to you as a zip without publishing anything" (after sharing the assessment brief and the TutorNote AI repository) |
| Three-column cards from tablet width, and sub headers that resize | Claude (Claude Opus 5.5) | "we want this to have 3 columns AND the text in the sub header to reduce when i expand and reduce the page", then "can we incorporate all this with our project files" |
| Sample report text | Claude, through the TutorNote AI prototype | Notes shown on the home page |
| Hero image | OpenAI image generation (`image_gen.text2im`) | See "Hero image prompt" below |
| Logo | OpenAI image generation (`image_gen.text2im`) | See "Logo prompt" below |

### Hero image prompt

```text
Create a bright, modern, professional website hero banner
for an AI-powered platform called "TutorNote AI".

The platform helps private tutors quickly write clear,
personalized, and professional parent reports about
their students' learning progress.

DESIGN AND LAYOUT:

Use a clean white background with soft blue and purple
gradient accents, rounded UI elements, and subtle shadows.

LEFT SIDE:
- Brand logo: TutorNote AI with a graduation cap icon.
- Large headline: "Help Tutors Write Parent Reports"
- Highlight "Write Parent Reports" in a blue-purple gradient.
- Subtitle:
  "With TutorNote AI, quickly generate clear,
  personalized, and professional parent reports."

Include three feature highlights with icons:
1. Save Time
2. Highlight Key Insights
3. Communicate with Confidence

Add a prominent gradient CTA button:
"Start Writing Today →"

RIGHT SIDE:
Show a friendly, professional female tutor wearing glasses,
working on a laptop in a bright, comfortable study environment.

Beside her, display a floating AI-generated parent report
interface with the following content:

Title: Parent Report

Summary:
"Samantha has shown excellent progress in reading
and math this term."

Strengths:
- Strong problem-solving skills
- Good class participation
- Consistent effort

Include two interface buttons:
- Edit & Customize
- Download

VISUAL STYLE:
- Modern SaaS landing page aesthetic.
- Professional educational technology branding.
- Blue, purple, navy, and white color palette.
- Friendly and trustworthy atmosphere.
- Soft natural lighting.
- Clean typography and balanced spacing.
- High-quality realistic photography combined
  with polished UI mockups.

FORMAT:
Wide horizontal 16:9 website hero banner.
High resolution, suitable for a professional
AI education SaaS landing page.
```

Original file: `TutorNote_AI_Parent_Reports.png`. Cropped to the tutor and report panel,
because the page already has its own heading and buttons.

### Logo prompt

> Create a sleek, minimalist logo for an AI tutoring website named TutorAI.
>
> The logo should feature a friendly robot tutor wearing a graduation cap and holding an open book.
>
> Use smooth, rounded vector shapes with blue-to-purple gradient colors.
>
> The robot should have a cheerful expression and a modern educational technology aesthetic.
>
> Place the icon beside the brand name "TutorAI".
>
> Typography:
> - "Tutor" in dark navy blue.
> - "AI" in vibrant purple.
>
> Use a clean, professional horizontal layout with a transparent or white background.
>
> The design should be recognizable, memorable, friendly, and suitable for a modern AI education platform.

Original file: `a_clean_modern_logo_design_on_a_white_background.png`. Cropped to the robot icon,
because the site name is written as text beside it.

## Credits

Bootstrap 5.3.9 (MIT licence). Fonts: Bricolage Grotesque, Atkinson Hyperlegible
and Kalam (SIL Open Font License). Licence files are in `vendor/` and `fonts/`.

All student, parent and tutor names are fictional.
