# Sheikh Sadiul Islam — Portfolio

A responsive, dependency-free personal portfolio built as a static HTML page. All sections and interactions are in `index.html`.

## Personalise it

1. Open `index.html` and find the `PROFILE` object near the end of the file.
2. Add a verified email and public LinkedIn, GitHub, or Instagram URLs. The site only renders links that are filled in.
3. For a real portrait or personal travel / fitness photos, replace the clearly labelled placeholders in the hero and “Beyond work” section. No stock photos are presented as personal images.
4. Keep the Google Data Analytics entry marked planned / verify until its status is confirmed. Update the learning list as credentials change.
5. Add public repository URLs to the project cards when available. Their current links lead to Contact and do not pretend to be repository links.

## Contact form

The form validates the fields and uses a `mailto:` fallback after an email address is configured. To accept messages without relying on the visitor’s email app, configure a serverless endpoint and set `PROFILE.contactEndpoint` to its URL. The endpoint must accept a JSON `POST` with `name`, `email`, `subject`, and `message`; implement spam protection and server-side validation there. Never put private API keys in this static page.

## Deploy on Vercel

1. Put the `portfolio` folder in a GitHub repository, or import the repository that contains it.
2. In Vercel, import the repository. For this folder, set the project **Root Directory** to `outputs/portfolio`; leave the framework preset as **Other**, and leave build and output commands empty.
3. Deploy. Vercel provides a free `*.vercel.app` subdomain for the project.
4. To use a custom domain later, add it in the project’s **Settings → Domains**, then follow Vercel’s DNS instructions at your domain registrar.

The page uses Google Fonts when network access is available and falls back to system sans-serif fonts. It otherwise requires no runtime packages or build step.
