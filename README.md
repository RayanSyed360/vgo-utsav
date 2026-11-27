# Science with Scientists by V Go Germany

Vgo Utsav’s science website for schools and families in Mysuru. The junior scientist portraits are original artistic interpretations of six scientists at Class 5–6 age. The gallery pairs each portrait with a classroom activity and a reference about the scientist.

[Open the live demo](https://rayansyed360.github.io/vgo-utsav/)

[Download the editable source project](https://github.com/RayanSyed360/vgo-utsav/raw/refs/heads/main/Vgo-Utsav-Source.zip)

## Running the website

Open `dist/index.html` to view the multipage site. On the live GitHub Pages site, the root `index.html` is a single-file edition. It includes the pages, styles, scripts, images, fonts and ten PDFs. Its hash links can be shared directly.

The editable Python templates and JSON data are in `source/`. Styles and interactions are in `dist/site.css` and `dist/site.js`. Keep the photographs, logo, fonts and brochures in `dist/assets/` and `dist/downloads/`.

With Python 3.9 or newer, run this command from the extracted source directory to rebuild the pages and the single-file site.

```sh
python3 -B source/build.py --standalone index.html
```

The enquiry form prepares an editable email. Catalogue choices, grade bands and learner counts carry over to the form. Font licences are included in `dist/assets/`.
