# Nate Gerber — personal website

This is a small static website: three HTML pages and one shared stylesheet. There are no frameworks, build steps, scripts, trackers, or image assets.

## Edit the site

Open the page you want to change in a text editor, or edit the file directly on GitHub:

- `index.html` — your name, one-line introduction, bio, and links to the other pages. Replace the text under `<!-- EDIT: your 2–3 sentence bio here -->`; update the name and introduction where marked if you want to change them.
- `work.html` — your projects and writing. Each project is one `<article class="work-item">` block, marked with an `EDIT` comment. Replace its title, description, and year. To add a project, copy the whole article block, paste it inside `<div class="work-list">`, and change those three details. To add an optional link, follow the instructions in the comment inside that project block.
- `inquiries.html` — what you are open to and your contact email. If you change the email, update both the `mailto:` address and the visible address in the marked contact section.
- `style.css` — the shared appearance, including spacing, colors, and mobile layout. The site follows the visitor’s light or dark system theme.
- `CNAME` — the custom domain for GitHub Pages. Leave this as `nate.fly`.

The HTML has `EDIT` comments beside the main pieces of content to help you find them. Keep the tags around the text in place; change the words between them.

## Preview

Open `index.html` in a browser. The Work and Inquiries links will open the other pages from the same folder. You do not need to install anything.

## Publish changes

The site publishes from the `main` branch of this repository. In GitHub, you can open a file, choose the pencil icon to edit it, and select **Commit changes**; GitHub Pages will publish the update automatically.

If you are working with Git on your computer, open a terminal in the website folder and run:

```text
git add index.html work.html inquiries.html style.css CNAME README.md
git commit -m "Update personal website"
git push origin main
```

In plain terms: `git add` selects the files you changed, `git commit` saves a named snapshot, and `git push` sends it to GitHub. GitHub Pages then publishes the changes, usually within a few minutes.

## Connect `nate.fly` to GitHub Pages

First, push the site to GitHub. In this repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and the `/ (root)` folder and save.

At your domain provider, open DNS settings for `nate.fly`. Remove conflicting records for the root domain, then add these records. For the host/name, use `@` (or the provider’s equivalent for the root domain):

| Type | Host/name | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |

DNS providers use different labels, so consult their help if they call the root host something other than `@`. Keep the `CNAME` file in the repository root; GitHub Pages uses it to associate this site with `nate.fly`.

Back in **Settings → Pages**, enter `nate.fly` under **Custom domain** and save. Wait for GitHub to confirm the DNS check and provision the HTTPS certificate. DNS changes and certificate setup can take time; allow up to 24 hours for them to finish.

**Important for `.fly`:** the domain is on the HSTS preload list, so browsers automatically require HTTPS and will not fall back to HTTP. Do not expect the site to load securely until GitHub has finished provisioning the certificate. Once the certificate is ready and **Enforce HTTPS** becomes available, turn it on. Visit `https://nate.fly` to confirm the site loads.
