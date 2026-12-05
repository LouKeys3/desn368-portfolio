# DESN 368 portfolio · Louis Keys

**Live site:** `https://loukeys3.github.io/desn368-portfolio/` (put your own address here once Pages is on)

This repository holds your homepage and every project it links to. CodePen takes a deployed Pen offline when a PRO plan ends, so anything your portfolio links to has to live here before the quarter ends.

## What is in here

| Folder or file | Holds |
| --- | --- |
| `index.html` | your homepage |
| `css/` | stylesheets |
| `images/` | images |
| `js/` | scripts |
| `projects/` | one folder for each project, each with its own `index.html` |
| `.github/workflows/` | the file that publishes the site every time a commit reaches GitHub. Leave it alone. |
| `.devcontainer/` | the Codespace's setup. It installs the preview. Leave it alone. |

## Move-in checklist

Tick a box by changing `[ ]` to `[x]` in this file. Then commit.

- [x] **1. Import your CodePen 2.0 export.** Your homepage Pen, `desn368-home`, becomes `index.html` here.
- [x] **2. Put each file in its folder.** `style.css` goes in `css/`, images in `images/`, scripts in `js/`. Update every `href` and `src` to match.
- [x] **3. Switch Pages on.** Settings, then Pages, then Source: GitHub Actions. Put your live address at the top of this file.
- [x] **4. Check the live site.** Your homepage opens at the live address with its styles and every image.
- [x] **5. Move your recipe in:** `projects/recipe/`.
- [x] **6. Move your tribute in:** `projects/tribute/`.
- [x] **7. Build your field guide here:** `projects/field-guide/`.
- [x] **8. Move in any other CodePen project you want to keep.** It can go in any folder you choose inside `projects/`. Not sure what to move? Ask Professor Masingale.
- [x] **9. Make your homepage link only to your projects.** Take the old links off the homepage. Link each project by its folder: `projects/recipe/`, not a `codepen.app` address.
- [x] **10. Cut the last ties to CodePen.** Search the repository for `codepen` and `cdpn`. No page, stylesheet or script loads anything from those addresses. Then save a copy: Code, then Download ZIP.

## AI use
I used AI in in this page design and especially for code debugging and helping me understand where i need to correct more so in CSS rules. I used the Copilot AI chat integrated in the codespace together with gemini to help me correct code/write some parts of the code. Ai was heavily used to debug and correct my code in this page building. below are some prompts i used:

1. i want you to help me in this about me section. the title appears to have a very long space bettween it and content. here is a screenshot which i need to make them look better when on desktop. this is my css code for about as well. where am i going wrong.

/* about*/
.about-grid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 2rem;
  align-items: center;
}
.about-grid figure {
  margin: 0;
}

.about-grid img {
  border-radius: 10px;
  border: 2px solid var(--secondary);
}
2. now the about me title and text seem good but not the profile picture seems far away from the content  and isolated. also when frame is in mobile view it looks not centered?? how do i solve this??

3. my links are still changing color after I click them because of :visited—how do I style :link,:visited, :hover, and :active properly so they don't look broken

4. my GitHub Pages deploy keeps failing with an error about multiple github-pages artifacts even after I made a small change—how do I fix it?

5. now how do i upload a code i downloaded from my codepens to folders i have created without losing the connection between the pages in te downloaded code from the codepen for exaample index.html and case-study.html together with their styling style.css.

6. i want to include favicon to this page i have already downloaded it from favicon generator into folder named assets.?
