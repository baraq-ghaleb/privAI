# PrivAI

A public website for the PrivAI healthcare research prototype at Edinburgh Napier University. It presents federated training and protected prediction as separate workflows.

## Run the site

Open `index.html` directly or serve the extracted directory with any static web server. The home page sits at the root of the archive. Relative paths allow the same files to run under a project path such as `/privai/`. No installation, build, keys or backend are required.

## Source guide

| File | Purpose |
| --- | --- |
| `index.html` | Main content, SVG icons, navigation, use cases, FAQ and enquiry forms |
| `style.css` | Brand colours, typography, responsive layout and reduced-motion styles |
| `site.js` | Workspace switcher, interactive walkthroughs, navigation, email drafts and use-case tabs |
| `previews/` | Read-only HTML views of the Hub, local Agent and protected prediction service, with their own stylesheet and prototype mark |
| `assets/` | Optimised WebP photography, scalable illustrations and logo, local font files and licence notices |
| `assets/PrivAI-Architecture.pdf` | One-page architecture and test overview for visitors |
| `source-images/` | Original high-resolution AI-generated PNGs used to create the website photography. These originals are optional for hosting. |
| `.nojekyll` | Static publishing marker |

## Editing

Change the contact address in both `index.html` and `site.js`. The copy and mail buttons prepare an email on the visitor’s device. The visitor reviews and sends it. The site has no form submission service or tracking scripts.

The platform previews use the PrivAI v6 frontend with illustrative workspace states. Controls inside the example screens are disabled. Visitors can switch views, enlarge them and play the separate step-by-step walkthroughs on the main page. No prototype services run in this website.

The training figures come from the PrivAI v6 verification report dated 16 December 2026. The three participating sites are example workspaces in a synthetic test on one computer. The research scenarios are proposed uses. The figures do not establish clinical performance.

Keep the Inter and DM Sans licence notices with their fonts. If you move or rename files, update the relative paths in the page, stylesheets and scripts.
