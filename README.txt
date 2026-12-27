We Handle It Media — Cloudflare Pages deployment

Option 1 (easiest, Direct Upload):
1. Go to dash.cloudflare.com and open Workers & Pages.
2. Create application > Pages > Upload assets.
3. Name the project (for example: we-handle-it-media).
4. Upload the ZIP file we-handle-it-media-cloudflare-pages.zip
   (or drag in the index.html file from this folder).
5. Deploy. Cloudflare will give you a *.pages.dev address.
6. Optional: add your custom domain under the project's Custom domains tab.

Notes:
- index.html is fully self-contained (logo and images are embedded),
  so no build command or framework preset is needed.
- If you connect a Git repository instead, set the build command to
  blank/none and the output directory to the folder containing index.html.
