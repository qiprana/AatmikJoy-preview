# Aatmik Joy — Preview

This repository hosts the **review-only** version of [Aatmik Joy](https://aatmikjoy.me/).

The website source is maintained in [qiprana/AatmikJoy](https://github.com/qiprana/AatmikJoy), currently on branch `feature/today-self-care-planner`.

A GitHub Actions workflow in this repository publishes that branch to GitHub Pages. This repository does **not** publish the production `main` branch or modify the live website.

## Preview update

The homepage visual refresh is available on the source feature branch. Preview branch includes approved bright header logo and separate symbol asset.

## Enable the preview

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **GitHub Actions** as the source.
3. Open **Actions → Deploy Aatmik Joy preview → Run workflow** if it hasn't run automatically.
4. Visit the deployment URL from the workflow or Settings → Pages.
5. To use `preview.aatmikjoy.me`, configure it as the Pages custom domain and create the DNS CNAME record `preview → qiprana.github.io` with your DNS provider.

The deployment workflow strips the production `CNAME` file and writes one for `preview.aatmikjoy.me`. It also adds `robots.txt` asking search engines not to index the preview.

**Warning:** This is a public preview site. It is not password protected. Avoid entering sensitive private information while testing. The self-care planner saves data in your browser.

Preview refresh: approved bright AatmikJoy branding assets integrated into feature branch.

Preview refresh: home copy refined to preserve 'space' only for the purpose statement.

Preview refresh: approved alternating sage (#E2ECDD) and warm ivory (#FFFCF6) homepage design; purpose and hero copy revised.

Preview refresh: reduced header branding scale and softened hero and sage/ivory transitions for visual review.

Preview refresh: original lightweight AatmikJoy text wordmark, no tagline or boxed artwork in the header.

Preview refresh: reverted text-only header experiment to previous image logo.

Preview refresh: wordmark with waves, smaller hero title, removed homepage 'Take a moment for yourself' button.

Preview refresh: reduced header wave mark and hero headline sizing across desktop, tablet and mobile.

Preview refresh: centered logo/waves with stacked, significantly smaller hero headline and tagline.

Preview refresh: refined tapered two-wave logo detail to match the supplied screenshot.

Preview Today page refined: suggested care and nature rhythms can be added to a personal plan; custom practices and self-reflection remain available.

Preview Today layout: compact inspiration, expandable example picker, custom self-care plan, single centering invitation, and private journal.

Today education preview: rotating Ayurvedic/Yogic daily insights and optional three-week pattern reflection, without changing the live site.

Today preview education: explain gradual adjustment, why abrupt change can be hard to sustain, and caution about medically risky withdrawal.

Preview layout repair: versioned Today CSS/JS URLs and a fallback for heading/cards to prevent stale unstyled page rendering.

Today preview studio (2026-11-11): private emotion flush, meditation/eye-rest/alternate-nostril practice timers with halfway nudges and end chime, opt-in emotional prompts, daily thought and saved journal.

Preview refresh (2026-11-18): merged approved editorial v7 experience from feature/today-self-care-planner. Homepage, Explore, voice/story content, transitions and navigation; retained Today and Reflections implementations.

Preview refresh (2026-11-18): Reflections and Products now share the full-width sage-and-ivory background transitions used by Home and Explore; card and search surfaces aligned.

Preview refresh (2026-11-18): original Grandmom wording restored verbatim, Reflections heading simplified, Products project count removed, and page-header ornaments switched to the approved AatmikJoy waves.

Preview refresh (2026-11-18): What is AatmikJoy is now a regular reflection article rather than a separate page; both article templates share the sage-and-ivory visual identity and updated navigation. Homepage wisdom and closing invitation copy refined.

Preview refresh (2026-11-18): centered Reflections page title, original AatmikJoy wave mark and introductory copy; unified Reflections and Connect hero spacing/typography with Explore.

Preview refresh (2026-11-18): softened the dark-green purpose section, unified AatmikJoy wave marks and editorial headings on Explore, Reflections, Connect and Products, and blended Reflections into the sage-and-ivory library background. Production unchanged.

Preview refresh (2026-11-18): Home watercolor-to-purpose transition now uses pale sage matching the rest of the site, with readable deep-green headings instead of a dark olive overlay.

Preview refinement (2026-11-18): Reflections topic filters moved beneath the centered introduction, enlarged for clearer navigation; search, presentation controls, card spacing and typography refined in the existing AatmikJoy palette, with original article links and JS behavior preserved.

Preview refinement (2026-11-18): simplified Reflections cards to one accessible full-card link, removed repetitive read/source labels and arrows, and added an expandable Show more control (8 at a time) while preserving topic filters and search.

Preview refinement (2026-11-18): reduced Reflections topic filter dimensions, font sizes, spacing and shadows to suit the understated editorial layout; functionality unchanged.

Preview refinement (2026-11-18): reduced excessive vertical space after reflection article introductions and tightened opening-to-content spacing consistently on Explore, Connect, Reflections, and Products, preserving visual gradients and copy.

Emergency preview fix (2026-11-18): resolved JavaScript startup crash in Reflections filter listeners by using the multi-element selector, restoring all site navigation and reflection filters.

Preview refresh (2026-11-18): versioned fixed app.js to force cache refresh after navigation hotfix; startup selector typo corrected.

Preview refinement (2026-11-18): restore home hero watercolor to unfiltered original color and brightness; preserve a narrow pale-sage gradient only at the bottom edge rather than washing over the full image.

Preview styling (2026-11-19): balanced homepage watercolor brightness to a gentle middle exposure and alternated white/pale-sage wellbeing cards while preserving the established soft chapter transitions.

Preview visual adjustment (2026-11-19): gently lightened the original watercolor hero, cropped the chalky left edge, preserved the AatmikJoy logo, and kept only a small pale-sage fade along the bottom.

Preview visual update (2026-11-19): raised the homepage watercolor brightness to 1.13 and softened contrast to 0.96 while retaining the established crop, text and short bottom blend.

Preview hero review (2026-11-19): settled watercolor between washed-out and overbright states with brightness 1.05, saturation .99, contrast 1.02, a modest crop, and a late soft bottom fade. Other page content unchanged.

Preview visual review (2026-11-19): softer AatmikJoy watercolor hero with restrained saturation and contrast, slight warm translucent veil and bottom-only fade. The existing hero art and other pages are unchanged.

Preview hero restore (2026-11-19): restored only the original homepage hero-image styling from the user-provided AatmikJoy_seamless_transitions_all_pages_v7.html. Other layout, text, logo, and page sections are unchanged.

Preview seam fix (2026-11-19): preserve uploaded-v7 homepage hero artwork and tone; extend only its lower transition so dark-green image tint blends smoothly into the following pale sage (#DEEADC) without a horizontal edge.

Preview content update (2026-11-19): published user-supplied original reflections 'Ayurveda - a pathway to healthy living' and 'Yoga - What are we identified with?' as styled AatmikJoy articles; library cards now link locally instead of Notion. Production untouched.

Preview visual refinement (2026-12-01): shared header tagline, smaller left-aligned wordmark, compact right-aligned navigation, gentle image-free homepage gradient, and consistent page-header scale from source review branch. Production unchanged.

Preview deployment refresh (2026-12-01): mobile navigation breakpoint corrected; image-free gradient and refreshed header CSS cache enabled.

Preview header refinement (2026-12-01): match the InnerDivine understated Georgia serif tabs, dark-green active-tab underline, and compact logo/tagline alignment throughout main site and reflection article headers. Production unchanged.

Preview header update (2026-12-01): AatmikJoy logo and green waves preserved; Exploring the Joy of Being moved to the right of the logo to keep the shared header compact, including reflection articles. Homepage hero content left unchanged pending further review. Production unchanged.

Preview header fix (2026-12-01): screenshot confirmed stacked tagline due to CSS; introduced explicit horizontal identity wrapper and versioned CSS v5 to ensure tagline stays beside the AatmikJoy wordmark, with responsive fallback. Production unchanged.

Preview visual system (2026-12-01): brighter sunshine/peach/sage gradients, readable dark-green side tagline, consistent compact editorial/page/article heroes and preserved wave motif. Explore's long preface moves into its chapter; Reflections filters move below its hero; Today retains existing functionality. The main source is feature/today-self-care-planner; production main is unchanged. Browser smoke test now checks side-by-side tagline visibility and image-free gradient.

Preview editorial hero refresh (2026-12-01): Inner Divine-inspired structural hierarchy, with AATMIKJOY small above each page's unique large Georgia italic title, a copper supporting line, and original green waves. Applied to Home, Explore, Reflections, Connect, Products, Today, Swaadhaya, BitbyBit, Vedini, Join and standalone reflection articles. Original bright sage/peach/ivory AatmikJoy colors retained. The oversized central homepage wordmark was removed to avoid repetition with the main navigation; production unchanged.

Preview refinement (2026-12-01): make the Exploring the Joy of Being homepage headline smaller, make all heroes more compact, change Explore title to What can we explore together?, and add six keyboard-friendly homepage section shortcuts for Purpose, Core Philosophy, Everyday Life, Wisdom, Glimpses of Joy and Where to Begin. Switch content after the homepage hero to airy ivory/light sage surfaces. Source feature/today-self-care-planner only; production unchanged.

Preview hero descriptions (2026-12-01): add a concise descriptive third line beneath the gold hero subtitle, using Georgia italic. Home gains a new explanation of the site; Explore/Reflections/Connect/Products/Today/product details and four article heroes place their existing descriptions immediately below the subtitle, with AatmikJoy waves afterwards. No production changes.

Preview layout update (2026-12-01): replaces Discover AatmikJoy horizontal strip with fixed right-edge On This Page section rail, relabels Why AatmikJoy and Whole-person wellbeing, uses mobile expandable edge rail, active section state and accurate offset scrolling. Alternates ivory / pale sage homepage chapters, respects existing page colors, and extends Playwright verification. Production unchanged.

Preview design refinement (2026-12-01): Home hero description changed to 'Everyday wisdom from ancient and modern sciences, inviting us to live with greater awareness.' Removed stripe-like alternating sage chapter blocks and divider borders: all pages now sit on ivory-white with diffused sage and peach blooms fading to white at chapter edges. Changed homepage scroll navigation to a lightweight borderless editorial rail with dots/current-section cue; tablet/mobile retain a smaller rounded expandable guide. Production site unchanged.

Preview adjustment (2026-12-01): updated home hero description to 'An invitation to connect more deeply with yourself, with nature, and with the life around you.' Restored distinct alternating sage and peach on homepage chapters, using layered gradients fading to ivory at section edges rather than solid color blocks. Main preview source branch only, production unchanged.

Preview navigation redesign (2026-12-01): replaced the always-expanded 'On this page' dot timeline with a small lower-right chapter selector showing current section and chapter number. Clicking opens a compact six-section menu, selection scrolls to the right chapter and closes the menu. Original sage/peach blended section washes are preserved; homepage remains production-safe on feature/today-self-care-planner.

Preview adjustment (2026-12-01): moved complete 'What we explore' overview and three cards from Home to Explore immediately after the hero, preserved their content and styled responsive cards. Home floating chapter switcher now has five targets, with 'Wellbeing' replacing 'Whole-person wellbeing'. Lightened cream base to near-white ivory and softened the peach/sage blends. Production unchanged.

Preview QA (2026-12-01): browser checks now use exact section-target selectors for the compact switcher instead of ambiguous button accessible names. What We Explore moved to Explore, five home chapters remain, Wellbeing shortcut renamed, and nearly white cream gradient lightened. Production unchanged.

Preview copy refinement (2026-12-01): homepage invitation now reads 'An invitation to deepen your connection to yourself, nature, and life itself.' Hero description and metadata updated in the review source branch; production unchanged.

Preview editorial refinement (2026-12-01): Rename Products to Expressions in header, footer, page hero, browser title and search while keeping #/products routes intact. Simplify Explore: one concise intro, three navigable Ayurveda/Yoga/Mind entry cards linked to existing deep-link accordion topics, remove repeated opening copy, preserve nine original detailed topic panels and inclusive modality language. Production unchanged.

Preview update (2026-12-01): removed numbers from home floating chapter switcher and Explore entry/accordion topics. Added Yoga as Dinacharya beside Yoga as Therapy (renamed from Yoga Therapy) and indexed both in search. Reflections now presents a planned Ayurvedic consultation guide series and four future education themes, each explicitly marked as unpublished, while preserving the existing searchable reflections. Source feature/today-self-care-planner, production unchanged.

Preview browser verification (2026-12-01): corrected Wellbeing locator syntax in the navigation smoke test and re-ran deployment checks for the unnumbered navigation, Yoga as Dinacharya/Yoga as Therapy, and Reflections education roadmap.

Preview content correction (2026-12-01): Music as Therapy belongs inside Mind Healing, alongside emotional and inner-life modalities, with no separate music top-level category. Removed comparative wording about clinical psychology, psychiatric care, mental-health treatment and energy work, replacing it with constructive descriptions. Ayurvedic consultation information moves to Connect; Reflections reading-room controls are restyled as one integrated area. Source branch feature/today-self-care-planner. Production untouched.

Preview Expressions redesign (2026-12-01): The Expressions page celebrates the joy of creating with a new hero, Made with curiosity introduction, four distinct SVG-illustrated editorial cards for Today/Vedini/BitbyBit/Swaadhaya, subtle sage/peach palettes, clear active versus developing status, responsive layout, and preserved hash routes. Production unchanged.

Preview Expressions update (2026-12-01): four gallery cards now feature Today, Ayurveda & Yoga as Therapy (Connect information), Vedini.stream linking directly to https://vedini.stream/, and InnerDivine linking directly to https://qiprana.github.io/InnerDivine/. Removed BitbyBit and Swaadhaya from the Expressions gallery, retaining existing legacy routes. Updated gallery styles, site search, and link QA. Production unchanged.

Mobile UX update (2026-12-02): redesigned primary header as two rows at <=930px, with five always-visible tabs Home/Explore/Reflections/Connect/Expressions (no hamburger tap), active underlines, compact brand identity/search. Normalize oversized gaps across site heroes, home chapters, Explore, Reflections, Connect, Expressions, Today, and four standalone articles. Anchored home chapter jumps account for actual mobile sticky header height. Smoke tests assert visible tabs and no horizontal overflow at 320, 375, 390, 430, 768 and 900px. Production unchanged.

Mobile spacing refinement (2026-12-02): removed the legacy 240-285px scenic image padding below the homepage hero on small phones. Versioned the shared mobile stylesheet across Home and four reflection articles. Primary tabs remain immediately visible in a compact two-row header. Production remains unchanged.

UX iteration (2026-12-02): rename Explore area Mind & Emotions and counselling topic Self-Enquiry & Inner Work; remove Music as Therapy from topics, future writing and search (legacy bookmark directs to Mind). Connect section now called Ayurvedic Consultations with a warm listening-focused introduction. Nine homepage wellbeing cards retain links but use denser desktop cards and compact mobile rows. Add discreet, unnumbered jump menus to Explore, Connect, Reflections, Expressions, and Today, with dynamic section labels and accessible open/close behavior. Production remains unchanged. Browser smoke tests cover topics, compact card geometry and section-guide navigation.

Preview UX refinement (2026-12-02): Unified floating section selectors to match the Home switcher (same styling, size, typography and expanded list), centered vertically on desktop and docked bottom-right for phone readability. Connect chapter label 'Our story' is now 'The Voice'; former Ayurvedic Consultations section is 'Personalized Ayurveda & Yoga', with copy about tailoring Ayurveda/Yoga practices to daily rhythms, goals, preferences and capacities, plus four concrete personalization pathways. Appointments remain unavailable through the preview. Search indexes new wording; production unchanged.

My Journey preview publication (2026-12-02): added a dedicated, responsive #/journey page linked from Connect -> The Voice. Kept the approved first-person story, including the search-for-healing introduction and 'Tylenol like candy' passage, and linked confirmed Dr. K. Basavaraj / Basava Acu Academy details. Shortened The Voice into an introduction with a one-click journey link. The new page has a centered expandable chapter guide, alternating soft sage/peach reading sections, and a collapsed Learning, Certifications & Continuing Studies list distinguishing completed training from ongoing exploration. Search and Connect nav state support the new route. Preview only; production unchanged. QA covers desktop link navigation, story content, accordion, and 320/390/768px phones.

The Voice restored on preview (2026-12-02): restored all six original narrative paragraphs verbatim (beginning 'Yes, AatmikJoy is a website...' through 'Joy Within together'), including reflections on our place among species, nature, and intelligence within and outside us. No shortening. Kept the separate, complete My Journey page and added only an understated link beneath the full Voice. QA now checks preservation of every essential paragraph. Production remains unchanged.

Consultation experience added to preview (2026-12-02): preserved Personalized Ayurveda & Yoga content and original The Voice verbatim. Added a separate, compact Understanding a Consultation section beneath personalization: preparation, first conversation, possible assessment considerations, and adapting recommendations to everyday life. Added a direct 'Consultations' jump in the Connect floating guide. Styled two-column on desktop and one-column on mobile with visible text and no extra clicks. Explicitly avoids claiming live bookings or fixed outcomes. QA covers all four topics and mobile overflow at 320/390/768px. Production unchanged.

Certifications layout update (2026-12-02): moved Ayurvedic Nutritionist (studies with Nidhi Pandya) and Advanced Ayurvedic Practitioner (Kerala Ayurveda Academy — currently pursuing) from Courses, Learning & Continuing Studies into Formal Training & Certifications on My Journey, preserving both links and the clearly marked in-progress status. Other story content and production unchanged. Browser QA confirms sections and placements.

Preview terminology update (2026-12-02): in My Journey, changed Acupuncture to Acupuncture & Acupressure in both opening story and Formal Training & Certifications, preserving Dr. K. Basavaraj, Basava Acu Academy and the original links. Production unchanged.

Preview editorial refinement (2026-12-02): removed 'from around the world' from the My Journey narrative and the Continuing Studies Ayurveda line, without altering other approved copy, qualification labels or links. Production unchanged.

Preview heading refinement (2026-12-02): renamed the Personalized Ayurveda & Yoga section heading to Personalized Wellbeing, and its eyebrow to 'Ayurveda · Yoga · Everyday Life' to avoid repetition. The adjacent 'Understanding a consultation' content is deliberately unchanged pending collaborative naming/layout review. Production unchanged.

Connect UX redesign (2026-12-02): kept The Voice and the Personalized Wellbeing introduction. Replaced the four-panel 'Understanding a consultation' section with 'How We Explore Together': three short stages (Your Story, Exploring Together, Finding Your Rhythm) plus accessible collapsed 'Preparing for Our Conversation' details. Updated the Connect floating section label to 'Explore together'. Adjusted the right-side Connect content gutter at mid-sized desktop widths to prevent the centered floating navigator from obscuring text, with a bottom-docked navigation control on tablets. Smoke tests cover stage content, accordion open/close, phone overflow, and floating-rail collision. Preview only; production unchanged.

Connect and Voice structure (2026-12-02): moved AN OPEN INVITATION to first Connect content section, keeping exact original invitation headline and lead sentence. Added direct mailto:aatmikjoy.me@gmail.com contact link, removing outdated 'Contact details will be added' and 'No message is sent from this preview' placeholder plus 'Appointments cannot be booked through this preview' notice. Moved complete six-paragraph original The Voice, unabridged, to dedicated #/voice (linked prominently from Connect and footer) rather than adding a sixth mobile top-level tab. #/voice links onward to My Journey; My Journey returns to The Voice. Preserved Personalized Wellbeing and How We Explore Together. Added responsive styling and navigation/search routing; production unchanged. QA validates contact placement, email, exact Voice paragraphs, page navigation and mobile width.

Connect de-duplication (2026-12-02): removed the three large 'How We Explore Together' cards that repeated Explore and Personalized Wellbeing. Replaced them with a compact 'Preparing for Our Conversation' section and one optional disclosure retaining the practical prompts and medication/supplement context. The floating chapter menu shortcut is now 'Preparing'. The open invitation, mailto contact, original Voice, and Personalized Wellbeing remain unchanged. Responsive CSS was simplified by removing obsolete stage-card styles. Browser QA checks absence of repetitive cards, accordion functionality and 320/390/768px overflow, plus centered guide clearance. Preview only; production unchanged.

Personalized Wellbeing reverence + spacing update (2026-12-02): beneath the existing two-column Personalized Wellbeing content on Connect, added an understated note honoring the sages, gurus and teachers who preserved and transmitted Ayurveda and Yoga, using 'students first and humble ambassadors.' Tightened the section's desktop/mobile spacing: reduced heading/paragraph and right-column row gaps, balanced column spacing, and preserved room for the centered floating navigator. Did not modify Explore, the complete original Voice, or the journey. QA protects note wording/location and checks that the section clears the guide at desktop widths. Production unchanged.


Preview deployment trigger (2026-12-02): publish latest feature/today-self-care-planner source updates including Voice header tab, consultation article, and Connect alignment adjustments. Production unchanged.

Preview publish trigger (2026-12-02): align the Connect page's contact label and personalization heading column on desktop.

Preview publish trigger (2026-12-02): publish consultation article in the shared Reflections format, add the article to the Reflections library, and sync article navigation with the Voice tab. Production unchanged.

Preview publish trigger (2026-12-02, Connect alignment): replace mismatched Connect section grids with one shared aligned grid; reserve space for the floating chapter guide at desktop widths; version the CSS URL to invalidate caches. Source branch feature/today-self-care-planner; production untouched.

Preview publish (2026-12-02, Home card experiment): show an in-page Reflection-style chapter guide on Home only, widen and center Connect reading columns, keep labels aligned and move the Connect chapter switcher to the lower edge. Source: feature/today-self-care-planner. Production unchanged.

Preview deployment 2026-12-02: replace Home in-flow chapter card with always-expanded floating Reflection-style sidebar at desktop widths; preserve compact mobile menu; no production changes.


Preview deployment (2026-12-04): unify compact floating menus (Home and Explore behavior; responsive), reorganize Reflections into clear topic groups with search/filter preserved, and split Expressions into Everyday Wellbeing and Ayurveda Enthusiasts using existing source-backed links. Production site unchanged.

Preview CSS refinement (2026-12-04): match the shared compact navigation radius and refresh the stylesheet URL after the editorial organization rollout.

Preview deployment (2026-12-04): reduce vertical space in the Reflections reading room on desktop only. Heading/search share a row, topic filters and view controls are compact, and topic/card gaps are reduced. Mobile layout intentionally unchanged.

Preview publish (2026-12-04): compact the Explore page into a three-pathway directory and side-by-side theme introductions with ten preserved expandable topics. Reduce excess vertical spacing on desktop and mobile; preserve deep links and the production site. Source: feature/today-self-care-planner.

Preview deployment (2026-12-04): Reflections editorial reading room, Option 1. Five AatmikJoy articles appear first in a quiet two-column grid, with collapsed search and compact Topics dropdown; three external links are separated as Further Reading. Browser QA checks responsive layout, search, topic filtering, original links, and resources. Source feature/today-self-care-planner; production unchanged.

Preview publish (2026-12-04): refine the new Reflections search to match actual article text rather than a shared source label; refresh JS and retest article-first layout and filters. Production unchanged.

Preview publish (2026-12-04): Home vertical compaction. Shorten oversized hero/section paddings, tighten the wholeness and glimpses reading rhythm, and reduce repeated spacing in nine wellbeing doorway cards. Preserve original five Home chapters, content, links, colors, artwork and shared compact floating menu. Test mobile/tablet/desktop. Production unchanged.

Preview publish (2026-12-04): consolidate hero title scale, gradient, waves and spacing across Explore, Connect, Reflections, Expressions, Today, Voice, Journey, Swaadhaya, BitbyBit, Vedini and Join. Compact section padding beneath those heroes; keep Home as approved reference, keep long-form reading legible, and apply the same hero style to five individual Reflection articles. Browser QA checks 390/768/1440 widths and all five articles. Production remains unchanged.

Preview publish (2026-12-04): scroll-aware Reflection contents, newest-first and grouped-by-theme views, and unnumbered clickable Home Glimpses. Fixed Reflections view button selection after browser QA caught an initialization error. Preview source branch feature/today-self-care-planner; production unchanged.

Preview QA (2026-12-04): fix article TOC highlighting lag and ensure Glimpses/deep-linked headings align just beneath the sticky header. Source article assets are cache-busted to v2; tests now measure heading and header positions rather than only checking URL presence. Production unchanged.

Preview publish (2026-12-04): rename Expressions to Spaces with the approved product-tile layout, honest project statuses and two collections; introduce #/spaces while preserving old #/products bookmarks. Preserve production-only Today's four-step pause and two-minute meditation in the source feature branch before production merge. Run responsive browser QA before merging.

Preview publish (2026-12-04): repair Spaces external project links. InnerDivine now uses its configured domain innerdivine.aatmikjoy.me, Vedini uses vedini.stream directly. Both open in the same tab rather than a new tab. Confirm targets, in-tab navigation, and check domain availability. Voice wording is only suggested in conversation and remains unchanged.

Preview publish (2026-12-04): reduce oversized desktop spacing between the Spaces hero and its Everyday Wellbeing section, preserving the original hero and mobile card layouts. Browser smoke test measures the vertical gap at desktop and checks no overlap. The Voice wording remains unchanged in source.

Preview publish (2026-12-04): finalize the two-paragraph The Voice opening exactly as approved, ending with 'the ancient wisdom and sciences.' without naming traditions. Preserve all subsequent writing and the approved compact Spaces spacing. Browser QA verifies both paragraphs and page navigation before production merge.

Preview publish (2026-12-04): Explore topic Energy Work becomes Energy & Subtle Awareness, adding distinct Ayurveda/Yoga prana perspectives, the five vata subtypes, pranamaya kosha, gentle Nadi Shodhana/Bhramari/breath awareness/meditation examples, and respectful context for other traditions. Keeps explore/energy deep link and all ten Explore topics, updates search. Browser QA verifies readability and mobile/desktop overflow.

Preview publish (2026-12-04): shorten Energy & Subtle Awareness to the neighboring Explore accordion pattern (two concise paragraphs and a reflection question), with plain body text and no contrasting inline emphasis. Keep Ayurveda and Yoga prana concepts plus gentle breath awareness, Nadi Shodhana, Bhramari and meditation. Preserve deep links and search. Responsive browser QA checks paragraph count, styling and overflow.

Preview publish (2026-12-04): expand Energy & Subtle Awareness without extra visual emphasis or paragraph length, adding Pranic Energization Technique (PET), EFT/tapping, ThetaHealing, Reiki, marma points, and acupressure alongside yoga and Ayurveda. Keep two body paragraphs plus question, preserve search and route. Run browser regression checks.
