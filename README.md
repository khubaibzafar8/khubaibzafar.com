# Khubaib Zafar — Professional Website

A static website hosted on Netlify. Each public page is a separate HTML file; no CMS or local build is required to make content changes.

## Editing the website

1. Open the `khubaibzafar8/khubaibzafar.com` repository on GitHub and sign in with an account that has write access.
2. Open the page file below and select the pencil icon (**Edit this file**). Use GitHub’s search in the editor to find the text you want to change.
3. Select **Commit changes**. Changes merged into `main` are published by Netlify. If you work in a branch, preview the changes before merging.

| To change | Open |
| --- | --- |
| Homepage, biography, research, or social links | `index.html` |
| Speaking events and booking | `speaking.html` |
| UPG fellowship and projects | `upg.html` |
| KB Hortica services, project photos, or membership | `kb-hortica.html` |
| Climate Change Combat or volunteering | `climate-change-combat.html` |
| Pakistan Ideological Civilization or volunteering | `pic.html` |
| Jhang Youth Alliance or signups | `jhang-youth-alliance.html` |
| EduWisers services or destinations | `the-eduwisers.html` |
| News and announcements | `news.html` — find `news-posts` |
| Scholarships, deadlines, and special calls | `scholarships.html` — find `scholarship-posts` |
| Confirmation after submitting a form | `thank-you.html` |
| Colours, layout, and typography | `assets/style.css` |

### Adding photos

1. On GitHub, open `assets` and choose **Add file → Upload files**. Use a short, lowercase filename such as `rooftop-garden.webp`. Use JPG or WebP for photographs, and upload only images you have permission to publish.
2. In the page file, place a `<figure>` inside the appropriate `photo-grid` element: `profile-photos` in `index.html`, `speaking-photos` in `speaking.html`, or the grid inside `project-photos` in `kb-hortica.html`. The empty photo areas stay hidden until populated. For another page, add a `<div class="photo-grid">` around its figures inside a section’s `.wrap`.
3. Copy the example below and update the filename, alternative text, and caption. Repeat the figure for each photo. For the homepage portrait, omit `loading="lazy"` because it appears at the top of the page.

```html
<figure>
  <img src="/assets/rooftop-garden.webp" alt="Raised planters on a finished rooftop garden" loading="lazy">
  <figcaption>Rooftop gardening project</figcaption>
</figure>
```

### Posting news or scholarships

In `news.html` or `scholarships.html`, replace the empty-state text inside `news-posts` or `scholarship-posts` with an `<article>` for each entry. Include a heading, summary, and a link to the official announcement. For scholarships, include the application deadline and its time zone, if known. Remove expired calls or clearly mark them closed.

### Enquiries and submissions

Forms are managed in the project's **Forms** tab in Netlify, not in GitHub. After a new deployment, test an enquiry and check that it appears there as well as opening the thank-you page. Use **Submission notifications** if you want alerts by email.
