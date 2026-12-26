# Beach-Programm

## Validate the hero's reading order before adding controls

The current [index.html](index.html) has an empty `.hero` div with no heading or landmark. When adapting this scaffold into a landing page, put a real heading and meaningful call to action inside a semantic main region and keep decorative video separate from that content. Check the browser accessibility tree for the main region and heading before treating the layout as a complete page; no such content exists yet.
