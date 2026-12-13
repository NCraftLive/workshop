# Front end: brand book first

Every front end starts with its brand book, not with pages.

1. **Brand book.** Colours, typefaces, the scale of sizes, spacing, radii, shadows, icon style and tone, written once as design tokens (CSS custom properties or the token file of the design system of the project).
2. **A limited set of UI components** built only from those tokens: buttons, fields, cards, lists, tables, tabs, dialogs, navigation, notices. A new component appears only when no existing one fits, and it joins the set, not a page.
3. **One stylesheet per product.** Every page links the same tokens and components. No per-page CSS: a page only arranges components. A need the set cannot express is a change of the set.
4. **Copying an existing look** (a new instance that must match an existing site) means extracting its brand book and components first, then building pages from them. An old site often mixes near-identical values: collect the computed styles of all its pages, group values that differ by about 1px or a quarter of a tone, replace each group with one average value snapped to the scale, and keep a "was → became" table with the number of uses.
5. **A 1:1 copy** of a reference site means its structure and behaviour, with our normalized styles.
   - Structure: the same blocks, their order, layout, sizes and placement at every width.
   - Behaviour: every state of every component (menu open and closed, hover, focus, pressed, expanded, empty, loading, error) looks and works as on the reference; a full-width menu panel stays a full-width panel, not a dropdown.
   - Styles: always the brand book tokens obtained by normalization (point 4); values differ from the reference only within that normalization. Content may differ (our data, language, country).
   - Any other deviation is listed and agreed with the owner of the project before it is built; the executor does not decide it alone.
   - Start with an inventory of the reference's components and their states, measured automatically (computed styles of each state), and build shared components (header, menu, footer) before pages. "1:1" applies to the whole site, never only to the page named in a task.

## Visual checks

Visual checks are done by a shared visual-check bot (a bot that takes screenshots and compares them with references), not by a model: a session gives it a job (what to compare with what, where to return the result) and reviews only the disputed cases it reports.

Shoot only what a change touches:
- a page changed: that page;
- a component changed: every page that uses it;
- a shared style or design token changed: one representative page per component that depends on that token, plus the home page;
- no UI in the change (server, tests, docs): no shooting.

The visual-check bot computes this itself from a commit range and the dependency map of the site (page → templates and components → styles and tokens) and reports what it shot and why (direct or indirect). A full run only by an explicit command or before a release.

A comparison with a reference covers states, not only the first view: for each component of the inventory the bot opens, hovers, focuses or expands it by a scenario and compares that state too. Against a 1:1 reference a deviation of structure or behaviour is an error, not a disputed case; only content differences and differences within the normalization are disputed.
