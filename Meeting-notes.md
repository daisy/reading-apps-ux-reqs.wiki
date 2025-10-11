## Working group meeting 29 September 2025

### Welcome and agenda
Richard welcomed participants and noted this is planned to be the last Zoom meeting, aiming to get the group’s work published. He outlined the agenda: report the latest revisions, invite comments on the updated document, revisit the forward plan, and prepare a version for public comment with a view to finalizing it by the end of October.

### Latest revisions to the specification document
Since the prior meeting on bookmarks, notes, and highlights, the editors held a separate call and updated those sections, ensuring consistency (e.g., auto-save and synchronization) and aligning priorities where features overlap. Incorporating George’s guidance, they clarified semantics - bookmarks mark a point, highlights mark a range, and notes can attach to either - and reordered content to improve clarity for developers and evaluators. Richard added that all open GitHub issues were reviewed; leading to several adjustments in the requirements document, while some were added as items in “additional user requirements for future consideration,” providing a menu for future phases or for other organizations to take forward. The acknowledgements section now alphabetically lists contributors with their organizations (to be corrected during review if needed), a brief MoSCoW explanation was added, and consistency/formatting passes were done. He sought consent to move to a final review; George said it looks “really good.”
### Forward plan
Richard proposed a final review version with comments accepted via GitHub, mailing list, or directly; if all goes well, publishing by month-end. Kirsten set dates: release candidate before Oct 10, review to Oct 31, and a definitive version before Nov 11; Richard confirmed he will contact Matt Garrish to review editorial/MoSCoW nuances.

### Dissemination and realizing the benefits
On dissemination, Jason urged channeling unmet items into DAISY/standards fora and stressed the requirements suit mainstream apps; James agreed. George suggested outreach beyond DAISY and into research circles to influence studies of digital reading; Ioana recommended an executive summary for mainstream audiences and Sarah asked about news apps; Richard confirmed the scope includes serials/journals; Jason added many publishers’ web readers should be addressed and applicability clarified. John advised hosting on the DAISY site and promoting via DAISY channels; Charles urged polishing the document’s visual structure and waiting to contact mainstream developers until the version is “final,” and he plans to brief Amazon’s Accessibility Council in early November. 
#### Plan for dissemination: 
- Sharing with DAISY forums and other standards bodies.
- Reaching out to mainstream reading app developers (e.g., Google, Kobo, Kindle, Vital Source) with a tailored message and an executive summary or abstract.
- Considering outreach to news reading apps, online learning platforms, and journal publishers.
- Highlighting the specification on the DAISY website, in newsletters, and blogs.

#### Actions before dissemination: 
- Visual improvements: Suggestions were made to improve the document’s visual presentation (e.g., better navigation, section icons, and a table of contents) before wider dissemination. 
- Executive summary: Prepare a condensed version or summary for mainstream organizations to make the document more accessible and engaging.
Additional comments from the chat:
- Craig suggested the development of an elevator speech.
- Ioana opted to reach out to news reading apps, online learning platforms, and journal publishers. Furthermore, she mentioned the idea to reach screen reader developers, to extend in which they need to collaborate with app developers for features to work.
- Sean thinks it would be great to mention in the reading apps requirements documentation that students still find many publisher reading apps inaccessible or at least challenging to navigate and read in their proprietary reading solutions. Furthermore, he recognized that library journal database resources are often well-developed in terms of accessibility and advanced reading features; use these as benchmarks and examples.
- Tiffany thinks the specification will be great info for training and development specialists and instruction designers to use as a guidepost.

## Working group meeting 15 September 2025

Richard set the agenda to review bookmarks, notes, and highlights, plus attribution/recognition and the timeline toward a first edition; he referenced the editors’ working draft dated 11 September and clarified that bookmarks/notes/highlights are distinct but may overlap, with requirements expressed to avoid constraining implementations across text and audio.
Bookmarks

**The user must be able to create bookmarks**

Priority agreed as MUST HAVE.

**The user must be able to delete bookmarks**

Priority agreed as MUST HAVE.

**The user must be able to view an overview of all bookmarks and navigate from there**

Priority agreed as MUST HAVE.

The application must provide an overview of bookmarks sorted by their order of appearance in the book. This overview should be presented in a clear and navigable list, enabling users to identify bookmarked positions, select a bookmark to navigate directly to that point in the content. The application could allow the user to jump directly between bookmarks without going via the overview.

Charles asked for bookmark categorization; Richard said it’s not in the draft but could/should be added, noting categorization appears under highlights. George noted tagging effectively categorizes and requested a fast “go to next bookmark”; he urged upgrading direct-jump navigation from “could” to “should,” citing the slowness of menus. Jason proposed a global, cross-document bookmarks list; Richard liked it and, if not feasible now, would park it in future work. Hadrien said power-user readers support such features and Thorium Mobile is considering them; he described desktop/tablet UIs showing text alongside lists of highlights/bookmarks/search, while phones likely use a full-screen list then dismiss to the target; he also noted bookmarks and highlights often share annotations and needn’t be separated, with bookmarks being less precise. Richard confirmed the preamble captures this flexibility and agreed to keep “direct jump between bookmarks” as a “should,” leaving room for varied implementations.

**The user must be able to identify each bookmark**

Priority agreed as MUST HAVE.

**Users should have access to their bookmarks if they open their book on another device**

Priority agreed as SHOULD HAVE.

## Making notes

**The user must be able to create, review, edit and delete notes during reading**

Priority agreed as MUST HAVE.

**The user must be able to view notes in context, such as in a margin, overlay, or other adjacent display that maintains the user’s reading position**

Priority agreed as MUST HAVE.

**Screen reader users must be able to navigate from one note to another**

Priority agreed as MUST HAVE.

**The user must be able to save notes automatically, including during offline use**

Priority agreed as MUST HAVE.

**The user should be able to apply basic formatting to the content of a note**

Priority agreed as SHOULD HAVE.

**The user should be able to hide or show notes, either individually or all at once**

Priority agreed as SHOULD HAVE.

**The user should be able to have notes read aloud, either individually or all in sequence**

Priority agreed as SHOULD HAVE.

**The user should be able to access their notes across multiple devices through synchronization**

Priority agreed as SHOULD HAVE.

**The user should be able to export notes in a structured format**

Priority agreed as SHOULD HAVE.

**The user could organize notes using color coding or labels**

Priority agreed as COULD HAVE.

**The user could be able to create notes in formats beyond plain text, such as handwriting, math notation, or video**

Priority agreed as COULD HAVE.

## Highlighting

**The user must be able to create, review, edit and delete highlights**

Priority agreed as MUST HAVE.

**The user must be able to hide highlights**

Priority agreed as MUST HAVE.

**The user must be able to change the color or category of highlights**

Priority agreed as MUST HAVE.

**The user should be able to navigate from highlight to highlight**

Priority agreed as SHOULD HAVE.

**The user could be able to annotate highlights **

Priority agreed as COULD HAVE.

**The user could have their highlights synchronized across devices**

Priority agreed as SHOULD HAVE.

**The user should be able to export highlighted sections**

Priority agreed as SHOULD HAVE.

Jason raised a concern that highlights should be distinguishable (visually, in Read Aloud, and via screen readers) from the document’s native emphasis; Richard will review how Read Aloud should handle highlights. George suggested associating user-defined names with highlight colors so Read Aloud can announce them, noting export workflows where categorized highlights become study notes. Richard proposed requiring both color and category (as a user label) and strengthening the export requirement. Hadrien reported inconsistent color options across reading systems and weak tag support; he recommended treating color and tags independently (one color per highlight, multiple tags possible) and viewing bookmarks/highlights/notes as fragments with optional attributes. John asked to align synchronization priority across bookmarks, notes, and highlights; Richard agreed to make syncing a “should” for all.

Charles urged consistent auto-save requirements across the trio; Richard confirmed auto-save will be a “must” everywhere. George clarified semantics: a bookmark marks a point, a highlight marks a range, and notes can attach to either; Richard agreed and noted the section will be upgraded accordingly.

### Attribution and Recognition

The current acknowledgements thank DAISY members and note Dedicon’s support; Richard asked whether to also name individuals and their organizations. Jason was fine with the text but suggested the common practice of an alphabetical list of all contributors. Richard cautioned that compiling names from meetings, email, and GitHub is non-trivial and risks omissions; he proposed publishing a draft list for verification before finalizing. Charles endorsed listing individuals and affiliations for recognition and marketing/resumé value; Richard agreed (alphabetical, grouped with orgs, opt-out possible) and said this would go into the third public working draft.

### Forward plan

Richard outlined the forward plan: the group will reconvene on 29 September to review a candidate final public working draft, after which a release candidate will be issued for roughly a three-week comment period. The aim is to finalize by the end of October while minimizing full-group meetings; follow-ups will be handled individually. Jason supported the plan and recommended linking the issue tracker in the introduction and scheduling periodic post-publication reviews to decide on minor vs. major updates. Richard agreed, noting potential future work (e.g., AI features), and confirmed adding the tracker link and review process.

### Upcoming meetings

Next meeting will be on 29th of September (Richard will send a meeting invite)

## Working group meeting 8 September 2025

Richard outlined the progress made over the summer: a Second Public Working Draft (29 July) and ongoing Editor’s Working Draft; thanks to John for detailed feedback to be reviewed in an editors’ call later this week. 

Richard summarized new/updated sections from the Editor’s Working Draft. The Library and Bookshelf, Entering Answers and Embedded Audio sections were extensively discussed in previous meetings therefore these were reviewed on a high-level:

### Library and bookshelf

Requirements for login, search/browse, acquiring titles, adding titles from diverse sources, subscribing/unsubscribing, removing titles, downloading for offline use, managing/organizing (search within, categorize/tag, enrich metadata), cloud–local synchronization, and previews; George suggested adding side-loading and simple EPUB import (e.g., Thorium), which editors will capture.
Entering answers

Seen as technically feasible after developer outreach (Edmar, Avneesh, Kirsten); scope is directional rather than a full spec. Requirements include entering/editing/reviewing, saving and restoring when reopening  a book, navigating input fields, rich-text formatting, sharing answers, adding custom fields, cross-device synchronization, and optional auto-checking of answers.

Avneesh questioned pervasive “MUST” language for the optional “entering answers” feature. Richard proposed: the section is optional, but if implemented its requirements are MUSTs. Charles and Avneesh cited precedents (conformance statements; EPUB media overlays) to model the normative wording.

### Embedded audio

This section was introduced by Kirsten and is derived from the Read Aloud section but for pre-recorded (human or synthesized) audio; aims to support synchronized text and audio and, where applicable, audio-only. Requirements include play/position control, continuous reading, correct reading order, text view with optional highlighting, adjusting playback speed without pitch shift, alt-text and math playback, lock-screen/background listening, device media controls, honoring expandable/collapsible state, escaping/ skipping structures, range playback, stop-after paragraph/page/chapter, and adjustable pause lengths.

Discussion focused on collapsed/expandable content: John asked how listeners of embedded/recorded audio discover and expand collapsed content. Richard noted some read-aloud systems wrongly voice hidden content; notification hasn’t been addressed. George said an attribute to mark extended descriptions (in details or linked) is being discussed; treat as skippable with optional auto-expand, cross-file like footnotes. Richard summarized if users choose to skip collapsed content it’s bypassed; otherwise it should be announced. 

John emphasized an audio cue plus a pause/expand mechanism when not viewing text. George proposed configurable “skippable elements” (e.g., page numbers, extended descriptions) and respecting details’ open/closed state. Richard agreed to review inclusion of expandable items in skippable controls. 

Jason urged distinguishing audio-only vs synchronized text+audio requirements. Richard and Kirsten confirmed audio-only is in scope and will verify coverage.

Charles flagged education use cases where answers appear in details; some readers wrongly auto-expand them. Richard and George said readers should respect details’ open/closed state (default closed unless marked open). Jason recommended generic wording now that allows finer control as new attributes standardize.

The meeting continued with new sections that have been added since the publication of the Public Working Draft:

### Miscellaneous 

Kirsten outlined two items: user-friendly documentation and ensuring protected content (DRM) does not hinder readers. George noted DRM is typically applied by distributors, affirmed accessibility must not be impeded, and mentioned rising support for LCP. Richard cautioned against naming specific technologies in a user-requirements document; George agreed. Jason suggested phrasing that favors open, multi-implementation/standards-based protection to preserve user choice of apps/devices.

Consensus: keep implementation-agnostic language while emphasizing accessibility and interoperability.

### Future consideration 

Richard explained that a new section lists “additional user requirements for future consideration,” clarifying the project must deliver a first edition soon rather than keep meeting indefinitely. The team will publish what’s ready now and transparently park important but out-of-scope items that emerged from working groups, issue feedback, and developer discussions. He noted 2–3 more meetings are planned to review content, and the list helps participants flag anything essential to a minimum viable first edition before closing this phase.

Richard previewed “future consideration” items: dynamic content based on inputs, tactile/printable output, selective print/export, export for alternate formats, exposing text-run properties to assistive technologies, hyphenation controls, switching between synchronized text+audio and embedded audio, external links, focus/zen mode, reflow of fixed layout, AI inference, parallel views/dual cursor, word counts, clippings, recommendations, and borrowing history.

Jason urged moving “switching between text+audio and embedded audio” into the embedded-audio section now; Richard/Kirsten agreed to try. Charles asked to add citation tools (APA etc.). 

### Upcoming meetings

Next meeting will be on 15th of September

## Working group meeting 7 July 2025

The changes to the requirements for Library, Bookstore and Bookshelf
discussed in the last meeting have been added to the document. Richard
continued the discussion, first discussing the planning of the project
and then focusing on unresolved elements of the "Library, Bookstore and
Bookshelf" section.

### Planning

In the final pre-summer meeting, Richard Orme outlined plans to publish
a second public working draft within three weeks, based on recent
feedback and GitHub issues. After the summer, there will be three more
weekly meetings (starting September 1). The focus will be on reviewing
the draft rather than adding major content. Simpler GitHub issues will
be handled editorially, while complex ones may be discussed in September
or postponed. Topics like embedded audio and AI may be deferred, with a
section noting areas not yet addressed for a future version. The aim is
to finalize a version by the end of September.

### Library, Bookstore and Bookshelf

**The user must have a simple way to subscribe to subscription-based
products, and to end the subscription.**

Ioana Gandrabur questioned the use of \"must,\" noting that subscription
management often depends on the service and is commonly handled via a
web interface rather than directly in reading apps. Jason White
recommended clarifying what "subscribing" entails from the user's
perspective in the UR.

Jason raised a broader issue: some apps, like Bookshare Web Reader,
don't manage content discovery, so the guidelines should allow for such
models. Richard agreed, emphasizing flexibility in the requirements. Not
all sections of the user requirements will apply to every reading app.
An app may still meet high standards even if it lacks features like a
bookshelf or content discovery. The goal is to create flexible
guidelines usable by a wide range of app types. This general point will
be added to the introduction of the document.

Hadrien Gardeur added that the OPDS standard includes interactions like
buy, borrow, and subscribe, though \"subscribe\" is less defined. He
suggested framing it as an action enabling regular access to new
content, potentially shown in a user's bookshelf. George Kerscher
supported the idea of subscriptions and suggested an additional UR for
push notifications, where a teacher or content provider can push a title
to the user's bookshelf, and highlighted the usefulness in educational
settings to ensure students access the correct materials. Richard
connected this to feedback from Latin American organizations wanting
simpler user experiences, not having to search and acquire.

Hadrien cautioned against relying on true push notifications due to
technical challenges, suggesting pulling as a more practical solution.
Richard concluded that the language in the user requirement document
should focus on user experience rather than technical implementation.

**The user must be able to return titles (and remove them from the
bookshelf).**

Hadrien Gardeur noted that in most public library systems, titles are
automatically returned, and limits are set by the library system. He
added that the ability to return content is often a feature of the
reading system, not the catalog itself.

Jason White questioned whether \"return\" is essentially the same as
\"delete\" from a user perspective, suggesting it could be integrated
with the removal function. Ioana Gandrabur agreed, emphasizing that
users---especially those with cognitive limitations---need a simple way
to keep bookshelves uncluttered. She supported robust removal options,
especially when books are auto-selected based on preferences.

Hadrien clarified that returning and deleting are not equivalent:
returned items move from active loans to history, preserving access to
notes or enabling re-borrowing. Richard acknowledged that the draft may
conflate these actions and proposed reframing the requirement around
removing from the bookshelf, with the system handling specifics based on
context (loan, download, etc.). The aim is to keep the user experience
simple without exposing technical complexities.

Priority: for being able to delete titles: MUST-HAVE

**The user must be able to download titles and read them offline.**

Kirsten de Haan explained that some users strongly prefer downloading
books---for example, when traveling without internet---while others
prefer streaming. She emphasized the importance of allowing users to
choose between the two, including where downloads are stored (e.g.,
internal or external storage, such as SD card). Richard Orme noted that
streaming isn't currently listed as a requirement and questioned whether
both options should be. Jason White suggested that if a service offers
both, users should be able to select their preference ---either as a
default setting or per title--- similar to how music streaming apps
function.

**The user must be able to sort the bookshelf by multiple criteria
(e.g., title, author, date added, and last opened).**

Richard Orme raised whether sorting should be by multiple criteria or
just allow flexible options like title or last opened. Jason White
suggested listing common sorting options while keeping flexibility.
George Kerscher shared his method of organizing books using tags (e.g.,
GitHub, math), while Hadrien Gardeur noted that collections are more
common than tags in reading systems. Hadrien also emphasized the
importance of filtering over sorting and advised keeping requirements
broad. Sean Loraas proposed generalizing the requirement to include
standard sorting and user-defined grouping.

**The user must have access to the book covers of the titles on the
bookshelf.**

Jason White and Hadrien Gardeur questioned how to define this, noting
that most reading systems display covers but don't support zooming or
provide alt text for them. Hadrien explained that detailed metadata is
usually accessed via a separate view (details view). George Kerscher
agreed, adding that bibliographic and accessibility metadata should be
visible. Ioana Gandrabur suggested phrasing the requirement
conditionally: if the cover is available, it should be readable.

**The user must be able to see an up-to-date bookshelf that
automatically reflects changes made on other platforms, such as newly
added books via the website.**

It was generally agreed that bookshelf synchronization across
platforms---e.g., newly borrowed books on a website appearing
automatically in the app is important for user experience.

**The user must be able to view the general title information (metadata)
that is available.**

**The user must be able to view the accessibility metadata of a title
when available.**

There was consensus that users should be able to access detailed
bibliographic and accessibility metadata via a details view, without
opening the book itself.

**The user must be able to listen to an audio preview when available.**

The idea of listening to an audio preview from the bookshelf raised
debate. Hadrien Gardeur clarified that previews, whether audio or text
samples, typically belong to catalogue functionality rather than the
bookshelf. George Kerscher and Jason White supported this distinction,
noting that previews are often handled as separate entities. The group
concluded that metadata access should remain in scope for the bookshelf,
while preview features should be limited to the catalogue.

The meeting concluded with thanks and encouragement to submit further
feedback before work resumes in September.

### Upcoming meetings

Next meeting will be on September 1 (first meeting after Summer break).

## Working group meeting 30 June 2025

The changes to the requirements for Filling in Answers discussed in the
last meeting have been added to the document. Richard continued the
discussion, focusing on unresolved elements of the \"Filling in
answers\" feature and the session ended with the first requirements for
the "Library and Bookshelf" section.

### Filling in Answers

**The user must be able to see previously saved answers when reopening a
book.**

Priority agreed as MUST HAVE.

George agreed, noting that autosave functionality---such as saving every
few minutes---is critical to prevent data loss. Richard questioned
whether automatic saving could be problematic, but George supported the
approach, stating users can delete entries if needed. The group
confirmed that resuming answering sessions is a must-have feature.

**The user should be able to export answers.**

Priority agreed as SHOULD HAVE.

**The user could be able to share answers with others (e.g. teachers,
students).**

Priority agreed as COULD HAVE.

**The user should be able to add custom input fields where none exist.**

Priority agreed as SHOULD HAVE.

George emphasized including question context and enabling two-way
feedback between students and educators. Kirsten explained current
practices, where students use Word files with references or copied
questions, and raised copyright considerations. Ioana supported having
flexible methods of exporting, whether embedded or referenced.

In addition, Jason suggested the requirement should remain
high-level---users must be able to share saved responses, with
implementation details left open. He flagged the potential need for
unique identifiers and data format specifications if interoperability is
expected. Sean, in the chat, stressed that exported content must
preserve key accessibility features like formatting, alt text, and
emphasis. He also highlighted that export is important for alternative
format production, such as hard copy braille, and that this need extends
beyond education use cases, suggesting fillable forms may be relevant.

Gregorio suggested emulating the existing PDF annotation approach used
by sighted students. However, Hadrien warned against "magical thinking"
and pointing out the technical complexity and variability among
publishers' implementations. He argued reading systems alone can\'t
support such features without clear technical constraints or standards.
Richard acknowledged these concerns, noting the group is focused on
specialist providers, not mainstream standardization, but recognized
this area presents the biggest challenges in defining practical and
implementable requirements.

Jason suggested educational systems could automate permission handling
and that reading apps might only need minimal functionality unless
interfacing with larger systems. George raised privacy/security concerns
in schools and mentioned standards like QTI used in LMS environments.
Sean and Craig (via chat) observed that the discussion was now
stretching beyond reading systems into broader learning applications.
Gregorio shared a simpler model from Italy where HTML elements are used
for answers without validation. Avneesh Singh recommended keeping the
requirement as optional ("could" rather than "must") to encourage
experimentation and allow clearer use cases to emerge over time. Hadrien
warned that EPUB may not suit such interactivity and this might lead
toward web publications. John stressed the importance of accessibility
and a standard that supports broader, mainstream integration. Richard
concluded by acknowledging the complexity, but noting this is
exploratory and that user-centric thinking is still valuable to guide
future development.

**The user could be able to synchronize answers across multiple
devices.**

Priority agreed as COULD HAVE.

**The user could be able to have their answers automatically checked.**

Priority agreed as COULD HAVE.

Richard noted these should likely be treated as optional features due to
implementation challenges. He emphasized scenarios like switching
classrooms or continuing work from home. Jason raised a key distinction
between custom inputs and general annotations, asking for clearer
differentiation in documentation. Richard acknowledged the need for
clarification and committed to refining the draft accordingly.

### Library and Bookshelf

**The user must have a simple way to log in to the reading system**

Priority agreed as MUST HAVE.

Jason emphasized ensuring authentication methods are compatible with
modern standards like passkeys and cryptographic authenticators. Richard
agreed that user requirements should reflect current practices, not
outdated username/password models. Hadrien questioned the exclusive use
of the term "library," suggesting broader language like "catalogs,"
since interactions may also include buying or pre-ordering content. In
the chat, Craig suggested the term "Reading Materials provider" as a
more inclusive alternative. Hadrien also raised concerns about
accessibility barriers when tasks redirect users to external sites or
apps. Richard concurred, acknowledging issues like inaccessible
captchas.

Sean added that apps like Vital Source Bookshelf and Capti manage
bookshelves well, support multiple file types, and offer robust
text-to-speech features.

**The user could be able to read titles from multiple providers.**

Priority agreed as COULD HAVE. (originally listed as a must)

Jason noted that this depends on the app's scope---general reading apps
may need it as a must-have, but not specialized systems. George
suggested including libraries, bookstores, and learning management
systems (LMSs) as potential sources, noting the opportunity for LMS
integration. Richard acknowledged this adds complexity but agreed it\'s
worth including in the user requirements. John pointed out the need for
users to identify content sources to manage purchases, pre-orders, or
returns, suggesting metadata for each item. Richard recognized this as a
valuable requirement not yet captured. In the chat, Sean noted that
library integration is a \"must-have\", but connecting to purchasing
systems should be optional for developers. Ultimately, Richard proposed
categorizing multi-provider support as a "could-have" feature, as not
all implementations require it.

**The user must have be able to browse and search for titles in the
collection of the provider and add titles to the bookshelf.**

Priority agreed as MUST HAVE.

Ioana Gandrabur highlighted the importance of integration and
sideloading from external sources rather than relying solely on in-app
features, suggesting flexibility and web browser options as preferable.
Richard supported this idea, noting examples like Kindle and EasyReader.
Jason emphasized that researchers require more advanced search
capabilities beyond basic bibliographic data, such as chapter-level
search in anthologies, and proposed that sophisticated external search
with import functionality may be a better fit. Richard acknowledged
these needs and reiterated the value of open systems over closed ones.
George Kerscher advocated for the ability to search across platforms
(federated search) and read content from multiple providers in a single
reading system. In the chat, Hadrien emphasized the value of supporting
sideloading, web browsing, and API-based catalog browsing (e.g., OPDS).
Sean supported linking reading apps to external library accounts, and
endorsed George's federated search idea. Craig likened this to a
WorldCat-style search model.

### To be discussed next time:

- The user must have a simple way to subscribe to subscription-based
  products, and to end the subscription.
- The user must/should/could be able to add titles through
  sideloading.
- The user must be able to return titles (and remove them from the
  bookshelf).
- The user must be able to download titles and read them offline.
- The user must be able to sort the bookshelf by multiple criteria
  (e.g., title, author, date added, and last opened)
- The user must have a simple way to navigate the list of available
  publications and open a selected title.
- The user must have access to the book covers of the titles on the
  bookshelf.
- The user must be able to see an up-to-date bookshelf that
  automatically reflects changes made on other platforms, such as newly
  added books via the website.
- The user must be able to view the general title information
  (metadata) that is available.
- The user must be able to view the accessibility metadata of a title
  when available.
- The user must be able to listen to an audio preview when
  available.

### Upcoming meetings

Next meeting will be on 7th of July (Last meeting before Summer break)

## Working group meeting 23 June 2025

The session began with Richard welcoming new participants to the group and outlining the plan for the upcoming period. There will be three sessions before the summer break: on June 23, June 30, and July 7. After a longer summer break, the group will reconvene on September 1. The aim is to complete the 'Filling in Answers' and 'Library and Bookshelf' sections during the upcoming three sessions, allowing the editors to work on the second Public Working Draft over the summer.

### Filling in Answers Developer calls

Since the last discussion on the topic of answer completion, Avneesh,
Kirsten and Edmar Schut (IT Architect at Dedicon) had conversations with
several developers of accessible reading apps (Sensotec, Colibrio,
EDRLab, Dolphin) about the options and challenges for filling in
answers. Kirsten shared that all developers expressed willingness to
collaborate and agreed the requirements were relevant, though solutions
varied---some preferred storing data externally. Challenges remain
around syncing and standards like DODP and OPDS, which currently lack
support for answer saving. Avneesh emphasized feasibility within
limited, local scopes, while Hadrien noted that syncing via OPDS would
be simple if data representation is standardized. Richard concluded that
the focus should remain on user needs, not technical constraints, to
guide the group's next steps.

### Filling in Answers User Requirements

Answer completion is one of the more complex user requirements. The
topic had been discussed previously, including technical options and
challenges. In this session, we continued by reviewing the user
requirements for this topic already outlined in the user requirements
document. Avneesh cautioned against drifting into technical discussions
too early, urging the group to prioritize user experience first. Hadrien
acknowledged that, while avoiding technical terms is helpful,
distribution methods significantly impact the user experience. Richard
concluded by affirming the group's intention to remain focused on the
user requirement level for now and to revisit technical constraints
later.

**The user must be able to enter answers into input fields provided in a
publication.**

Priority agreed as MUST HAVE.

Richard clarified that text input is essential, and possibly audio and
rich content like MathML could be considered, though the latter may be
too complex. Jason raised concerns about excluding mathematical inputs,
advocating for flexibility, possibly via text-based math formats or
optional support for math editors. Richard suggested structuring
requirements with \"must,\" \"should,\" and \"could\" priorities. George
supported text input as essential and proposed support for linear math
formats like LaTeX or Unicode math. He emphasized not requiring MathML
processing in reading systems. Kirsten de Haan and Avneesh Singh
confirmed that MathML was not a major topic with developers,
highlighting the difference between math expressions and MathML. Richard
proposed allowing linear math and distinguishing it clearly from rich
math input.

On audio input, Kirsten noted no known use of audio responses in current
student workflows, which typically use text. Ioana suggested use cases
where learners listen to audio but input text responses. George proposed
speech-to-text for input, avoiding audio file storage. John mentioned
that file uploads, e.g., for music XML in exams, could increase
flexibility.

**The user must be able to enter different types of answers.**

Priority agreed as MUST HAVE.

**The user must be able to review and edit answers in the input
fields.**

Priority agreed as MUST HAVE.

Ioana suggested condensing the language to include entering and
subsequently editing answers more smoothly. Jason raised the idea that
preservation of state across sessions---like auto-saving---might warrant
its own distinct requirement due to its implementation complexity. He
also highlighted the need for flexibility in how saving is handled,
whether automatic or manual. Kirsten connected the discussion to an
existing requirement (Number 83) about viewing saved answers upon
reopening, suggesting it should also cover the ability to edit and
review, and that this wording might need strengthening from \"should\"
to \"must.\"

**The user must be able to save answers.**

Priority agreed as MUST HAVE.

**Screen reader users must be able to navigate between input fields.**

Priority agreed as MUST HAVE.

**The user should be able to format answers in text fields using a basic
rich text editor.**

Priority agreed as SHOULD HAVE.

Kirsten cited use cases where students may need to highlight or style
text. Hadrien argued that formatting capabilities lie with the content,
not the reading system, and emphasized that this falls under content
authoring, not reading system functionality. George suggested Markdown
as a lightweight formatting option, while Richard questioned whether
plain text is sufficient or if richer input is needed. Jason noted that
for complex tasks like essays, users may prefer external editors, but
simpler answers could be written directly in the reading environment.
George added that the system should at least support pasting formatted
text (e.g., from Word), avoiding the need for built-in grammar or spell
check. Kirsten concluded by noting that workbooks now increasingly
expect longer, more complex answers, even at primary school level.

To be discussed next time:

* The user should be able to add custom input fields where none exist.
* The user should be able to see previously saved answers when reopening
* a book.
* The user should be able to export answers.
* The user could be able to synchronize answers across multiple
* devices.
* The user could be able to share answers with others (e.g. teachers,
* students).
* The user could be able to have their answers automatically checked.

### Upcoming meetings

Next meeting will be on 30th of June

## Working group meeting 19 May 2025

### Screen Reader Support

The changes to the requirements for Screen Reader Support discussed in
the last meeting have been made in the document. We also
included the requirement discussed last week: letting apps offer
advanced navigation---like jumping between tables or images---even if
not defined in the table of contents. This forward-looking idea was
categorized as a "could have."

Other newly added "must have" user requirements included:

* Screen reader users must be able to navigate confidently between internal hyperlinks.
* Screen reader users must be able to activate actionable content.
* Screen reader users must be able to return to their previous reading position.
* Screen reader users must be able to determine their current location without losing their place.

Richard also noted that placeholders for notetaking and highlighting
remained in the document, marked "to do." These could be superseded by
the newly developed section on notes, which the meeting will be
discussing later in this meeting.

### Next steps for the document

Richard explained that the editors are preparing a public working draft of the
user requirements to gather feedback---especially from reading service providers and reading app
developers---on whether the direction and clarity are right. This
cleaner version, due within a week, will go to groups like Sensotec,
Dolphin, Colibrio, and EDRLab, who are already involved and well-placed
to offer input. Planned refinements include a stronger introduction, a
rebalanced table of contents, and a new section order. Detailed user stories
will be moved to an annex for clarity. Richard also recalled a point
raised by Rick Johnson from VitalSource about including browser vendors,
since many accessibility features depend on browsers. Encouragingly,
Google's research team, after a recent meeting with Richard in London,
is reviewing the document closely---signaling that the work could have a
broader industry impact beyond just reading apps.

### Users added content

Richard introduces this segment by clarifying that users want more than
just reading---they are asking for interactive features like annotations and
answering questions, though implementing these is complex. Kirsten
shared that despite EPUB's benefits, many users at Dedicon still prefer
Word due to its support for input fields, which EPUB lacks. Richard
emphasized that while EPUB is mentioned, the goal is a format-neutral,
user-focused approach.

### Notes

Richard read through the user requirements for adding notes that had been 
created by a working group at Dedicon.

Richard asked the group for initial reactions and George responded,
noting that in his experience, users typically just enter plain text
without formatting, raising the question of whether rich text is really
necessary.

Sean asked about toggling between notes and related text, prompting
Kirsten to clarify that notes must be anchored to text but toggling
isn't required. Avneesh confirmed it's technically feasible. Kirsten
added that notes can include text or audio with basic formatting, while
George suggested handwriting support, which Richard marked as a "could"
feature. Richard also proposed organizing notes by color or label, and
confirmed editing and deleting as essential. Sean highlighted the need
for accessible note-taking in higher education, echoed by George and
John, who stressed alerts for screen reader users. Kirsten mentioned
upcoming updates on highlighting features. Hadrien explained notes
usually follow text selection and can also be attached to bookmarks,
which mark general rather than exact positions. Richard thought that users
expect bookmarks to be precise, but Hadrien noted layout variations make
that hard. George suggested allowing math notation in notes,
and Hadrien added support for audio, handwriting, and even video
annotations. He warned that handwritten notes need screenshots for
accurate representation. Charles proposed markdown support.

The group agreed that highlights, bookmarks, and notes
are core, but future work must address accessibility, media types, and
structured export. In the meeting chat Cody remarked on the idea of
taking notes on a bookmark and that this could be extremely useful for
research. Sean flagged gaps around math notation, braille input, and
note export.

Avneesh recommended separating note taking from answering
questions, as the former is less complex and less controversial. He
suggested moving forward with another draft of the notes section now 
and discussing details like formatting later. 

### Entering answers

The group had another discussion about the trickier "answer entry" 
portion. A draft of user requirements was presented from the Dedicon 
working group.

George asked about the requirement for where no input field is provided, 
and Kirsten explained that while publishers try to add them, it's hard to predict
where students need them---users currently rely on notes instead.
Ideally, students should be able to embed answers in the text or create
their own fields. Richard likened this to adding fields in PDFs, and the
group agreed on the concept but saw technical hurdles.

Hadrien noted web views can support forms, but storing data locally is risky; app
developers have limited control. George suggested a controlled
environment with structured data, and Kirsten supported cloud sync as a
long-term goal, with local storage as a practical first step.

The filling in answers topic is challenging because it goes beyond what 
has been available up to now, and beyond the existing specifications. There 
are technical implementation issues to consider and data protection also.

## Working group meeting 12 May 2025

### Read Aloud

The changes to the requirements for Read Aloud discussed in the last
meeting have been added to the document.

In this meeting we discussed the initial draft of screen reader support 
requirements.

### Screen Reader Support

**The user must be able to use their screen reader in the user
interface**

Priority agreed as MUST HAVE.

**The user must be able to use their screen reader to leveraging
semantic markup in the content**

Priority agreed as MUST HAVE.

George recommended clarifying that requirements apply to environments
where screen readers are actually available. Avneesh emphasized shifting
the focus from content authorship to rendering practices, arguing for
clearer wording to avoid confusion. Richard agreed and committed to
refining the language. George and Avneesh also stressed the importance
of exposing link types (e.g., footnotes, bibliographic references)
through semantic markup, reinforcing that this enhances accessibility
without rewriting content standards.

**The user must be able to use their screen reader in a scrolling mode**

Priority agreed as MUST HAVE.

**Screen reader users must be able to navigate between internal
hyperlinks**

Priority agreed as MUST HAVE.

Richard stressed the importance of scrolling mode over paginated view
to enable screen reader features like navigation by headings or
landmarks. Ioana supported the idea but wondered if it is a
"should" rather than a "must," given complications with special screen
reader modes. Richard noted that scrolling mode benefits all users, not
just screen reader users. This is commonly offered, not really a screen 
reader mode.

The conversation shifted to hyperlink navigation and whether this
requires special support. Richard questioned if this is inherently
available or needs explicit implementation for screen readers. John
noted that while merging multiple documents into a single scrollable
view could improve usability, it presents technical challenges such as
rewriting link addresses and CSS conflicts. Hadrien clarified that
pagination requires altering content presentation, e.g., through
multi-column styles, which can disrupt screen reader navigation. He
proposed an alternative: allow reading systems to extract and present
lists of headings or other key elements, which would aid navigation
without modifying the source documents. Avneesh highlighted major
performance concerns when large HTML documents are used, especially for
screen reader virtual buffers, advising against full concatenation of
documents. This reinforced the value of maintaining document structure
while still enabling effective navigation.

Richard summarized that while paginated views shouldn't be mandatory,
scrolling views and additional navigation aids (e.g., heading lists)
could benefit a broader user base. These features might be classified as
\"should\" rather than \"must.\"

Overall, the group agreed that advanced navigation features should be
available to all users, not only screen reader users, and reading
systems should aim to support enhanced navigation structures in
accessible, performant ways.

To be discussed next time:

- TODO: Screen reader users must be able to use footnotes**
- TODO: The user should be able to add, review and edit highlights**
- TODO: The user should be able to add, review and edit notes**

### Current Status Requirement Document

Richard proposed pausing the screen reader section to reassess and clean
up the document before a broader review. He noted strong progress in
areas like visual adjustments, read aloud, and navigation, suggesting
the group steps back for a mini internal review.

On the topic of navigation, Hadrien Gardeur noted 
that many reading systems have a history feature, but it's unclear when
it should be triggered, reinforcing the need for a generic requirement.
Prashant Verma asked about including a "where am I?" feature, which
Richard promised to check against existing navigation sections.

Richard emphasized the need to revisit untouched areas like library features,
assessments, and embedded audio, and suggested resuming the conversation
on "filling in answers."

### Answer Completion And Note-taking

Kirsten highlighted the need for a meeting on user needs related to
note-taking and saving responses ---features heavily requested by
educational users. Hadrien cautioned that saving user input---whether
via apps or web views---brings privacy and security implications. Web
technologies offer storage options, but many reading apps restrict them.
Even in offline app scenarios, saving data can be complex due to
security settings. Richard closed by acknowledging the tension between
functionality and security. He encouraged Dedicon to bring back early
user insights, so the team can explore how best to reflect those in the
requirements.

### Upcoming meetings

Next meeting will be on 19th of May.

## **Working group meeting 5 May 2025**

### Read Aloud

The changes to the requirements for Read Aloud discussed in the last meeting have been added to the document. The discussion continued, focusing on unresolved elements of the "read aloud" feature. The main focus was on complex content like tables, footnotes, and ancillary elements.

**The user must/should/could be able to use read aloud with tables** 

Priority agreed as MUST HAVE.

**The user must be able to decide to skip read aloud of ancillary content**

Priority agreed as MUST HAVE.

**The user should be able to decide to skip read aloud of navigation content**

Priority agreed as MUST HAVE.

**The user must/should/could be able to use read aloud with footnotes and endnotes**

Priority agreed as MUST HAVE.

**The user must/should/could be able to use read aloud with expandable/collapsable content**

Priority agreed as MUST HAVE.

Expanded content should be read aloud. Collapsed content should not be read unless expanded by the user.

George contributed historical user requirements from DAISY, emphasizing the need to suppress automatic reading of page breaks and footnotes due to their disruptive nature, while retaining navigability. He stressed the importance of escapability in table reading, suggesting a simple left-to-right reading with header awareness. Richard and Charles discussed the complexities of presenting tables via read aloud, including whether headers should be repeated and if summaries could be generated. Charles suggested optional inclusion of headers during data cell reading and possibly using AI for table summarization. 

Ioana and Avneesh warned against making read aloud too screen reader-like, emphasizing that it's aimed at users who still rely on visual content (e.g., dyslexic or low-vision users). They advised keeping interactions minimal and not overloading the experience with advanced navigation features. The group agreed that while screen readers offer interactive navigation for tables, read aloud should remain simpler, supporting linear playback and clear escape mechanisms.

Gautier clarified the distinction between "skippability" (automatic omission) and "escapability" (user-initiated exit). George confirmed these terms are well-defined in the DAISY 3 specification, and Avneesh suggested referencing that in documentation.

The consensus was to prioritize simplicity and user control in read aloud features, especially for non-standard content like tables, while clearly defining technical terms to ensure consistent implementation.

Richard emphasized a high-level approach to user requirements, recommending that reading systems allow users to skip or escape from non-core content based on semantics defined in format standards like DAISY or EPUB. Avneesh supported referencing DAISY documentation, noting it had already defined such structures. Ioana suggested user preferences for customization of skipped content on a per-book basis.

Gautier questioned whether a single list of skippable/escapable items is sufficient, emphasizing the importance of accessible and customizable read-aloud features that don’t rely on visual elements.

### Screen Reader Support 

Richard transitioned the conversation to screen reader support, noting that featured we have discussed up to now (visual adjustments, read aloud) are under the control of the reading app developer. However, screen reader features are highly dependent on platform-level and third-party assistive technologies. John argued that the requirement should be for semantically rich content presentation, allowing screen readers to work effectively. Hadrien said that reading systems are not entirely passive in this, important features like switching to scroll mode or concatenating conten documents for better screen reader navigation. Ioana expressed concerns about special “screen reader modes”, advocating for a unified experience that works for everyone.

The group concluded by agreeing to draft a new section focused on screen reader support, emphasizing accessibility without duplicating features unrelated to it. Richard outlined next steps: draft a focused section and review remaining user requirements in upcoming meetings.

### Upcoming meetings

Next meeting will be on 12th of May.

## Working group meeting 28 April 2025

The changes to the requirements for Read Aloud discussed in the last meeting have been added to the document. Because the revision of the Read Aloud section was substantial we continued with a second pass of these requirements.

### Read Aloud Second Pass
Revisions on the below mentioned requirements were agreed upon without discussion:

- The user must be able to listen to text-based content using synthetic speech (TTS).
- The user must be able to control the starting position of the read aloud.

- The user must be able to read aloud selected parts of the content.
- The user must be able to listen to the read aloud without having to manually advance to subsequent pages or chapters.
- The user could be able to choose from a range of read aloud modes.
- The user must be able to have the content read aloud in the logical reading order.
- The user of read aloud must hear appropriate pauses after headings, paragraphs, list items, etc.
- The user could be able to adjust read aloud to change the pause length between content blocks.
- The user must be able to view the text being read aloud.
- The user of read aloud must hear content in the correct language. 
- The user could be able to choose to have semantic expressiveness for read aloud.

The requirements on visual emphasis raised a discussion, the main points are covered below. 

- The user must be able to visually emphasize the text being read aloud and be able to turn this feature off.
- The user must be able to change the color or style of the visual emphasis.

Hadrien initiated the conversation by discussing the challenge of syncing visual highlights with audio, particularly in paginated views. He raised the issue of whether page turns should trigger narration changes and how TTS engine limitations (such as imprecise boundary events) can affect word-level highlighting. Richard emphasized that while implementation may vary, users should at least have access to synchronized highlighting with some voices and platforms. 

Hadrien also pointed out problems in current systems where large fonts or long sentences lead to only partial sentences being visible during playback, causing disorientation. George supported this by noting that automatic screen jumps mid-sentence are jarring, and suggested smoother scrolling to minimize disruption. Richard proposed a requirement allowing users to control text positioning during read-aloud, while Hadrien suggested offering best practices rather than strict requirements. Avneesh and Richard agreed that playback should begin with the visible text rather than rewinding, to avoid confusing users. Ioana stressed the importance of read-aloud continuing on a locked screen and syncing visually upon unlocking. Hadrien clarified that swipe behavior and screen lock features need to be addressed separately.

Prashant and Sean advocated for both locked and free navigation modes, with Sean recommending users be able to explore the text freely and re-sync with the audio as needed. Richard agreed, suggesting documentation of multiple behavior models. Hadrien posed two key questions: whether users should navigate during audio playback, and what happens when they do. Richard proposed analyzing various existing systems to offer a spectrum of design options. George highlighted that the current discussion applies mainly to users with dyslexia or low vision rather than screen reader users, and introduced the need to consider refreshable Braille displays, which most current systems do not support. Richard mentioned that apps like EasyReader already address this.

Sean suggested a user setting to control playback behavior at page breaks—helpful for handling long sentences. Richard confirmed that configurable playback modes (by sentence, paragraph, page) are under consideration.

John highlighted the need for media control compatibility, such as using keyboard, Bluetooth, or headset commands to control TTS and audio playback. He stressed the need for flexibility in mapping these controls depending on the content type. Richard agreed that documentation is needed here.

Revisions on the below mentioned requirements were discussed and agreed upon:

- The user must be able to listen to math content when using read aloud.

- The user must be able to control the voice and speed of the read aloud.
  In the discussion about supporting math content like MathML, Hadrien noted that this would require significant development effort.
  Richard raised the question whether voice selection and speed should be separate requirements. Hadrien strongly agreed, noting the complexity of voice selection—such as gender, region, and availability—and recommended treating it as a standalone requirement. Richard accepted the suggestion and proposed adding optional guidance to enhance usability.
  Revisions on the below mentioned requirements were shortly mentioned and will be discussed in the next meeting:

- The user must/should/could be able to use read aloud with tables

- The user should be able to decide to skip read aloud of anciallary content

- The user should be able to decide to skip read aloud of navigation content

- The user must/should/could be able to use read aloud with footnotes and endnotes

- The user must/should/could be able to use read aloud with expandable/collapsable content
  Ioana proposed that users should be able to skip or hear such content and return easily to the main text. Hadrien emphasized the importance of contextually conveying ancillary content, while George recommended adding a section on "skippability, escapability, and notifications," suggesting users be alerted when content like footnotes is skipped. The discussion concluded with Richard acknowledging the complexity and suggesting future sessions to explore these issues further.

  ### Summary of decisions
  #### Must Have

- User must be able to start Read Aloud from a chosen position or default location.

- Support both screen reader and nonscreen reader Read Aloud behaviors.

- Continuous reading until interrupted.

- Support for visual synchronization and usercontrolled visual emphasis.

- MathML content must be readable via Read Aloud.

- Playback must continue on locked screen (especially on mobile).

- User must be able to control voice and speed.

  #### Should Have

- Media controls support via keyboard, headphones, or OS APIs.

- Allow user to select voices with preview and grouping by region or gender.

- Allow disabling of dialect switching.

- Ability to adjust visual pause duration between elements.

  #### Could Have

- Selectable text for Read Aloud (by word, sentence, paragraph).

- Option to disable visual display during playback.

- Adjust number of words highlighted.

- Semantic expressiveness (e.g. bold/italic styling reflected in speech).

### Upcoming meetings

Next meeting will be on 5th of May.

## Working group meeting 14 April 2025
### Navigation
The changes to the requirements for navigation discussed in the last meeting have been added to the document. We continued reviewing the draft user requirements document starting with the Read Aloud section.

### Read Aloud
Read Aloud refers to text-to-speech (TTS) functionality controlled by the app (not human narration or synced audio). Decision to adopt this strict definition for consistency in requirements.

**The user must be able to listen to text-based content using synthetic speech (TTS):** Priority agreed as MUST HAVE.
**The user must be able to control the starting position of the read aloud:** Priority agreed as MUST HAVE.
**The user must be able to control the voice and speed of the read aloud:** Priority agreed as MUST HAVE.
**The user must be able to listen to the read aloud without having to manually advance:** Priority agreed as MUST HAVE.
**The user must be able to have the content read aloud in the logical reading order:** Priority agreed as MUST HAVE.

Hadrien raised the topic of how navigation is handled. He urged clarification on expected user behaviors, asking whether TTS should begin from a sentence, paragraph, or approximate point. Richard proposed simplifying the requirement by stating that users must simply be able to control where reading begins. Hadrien suggested a breakdown of use cases, distinguishing between selection-based and triggered reading scenarios. Ioana proposed that while simplification was helpful, the ability to synchronize the reading position with visual or screen reader cursors would be ideal. George said this sounds right to him.

Hadrien reiterated the value of segmenting the requirement set based on specific user actions. Richard agreed that read aloud is sometimes used without visible text, for example on mobile lock screens, implying a need to clearly define text display expectations.

Hadrien stressed that users must be able to override incorrect language metadata. Yorick then brought up the need for paragraph or sentence-based playback, especially for learners with dyslexia. Richard proposed making this a new requirement, where users could stop playback at structured intervals.

**The user of read aloud must hear appropriate pauses after headings, paragraphs, list items, etc:** Priority agreed as MUST HAVE.

John added that users may want to adjust pause lengths between content blocks. Charles highlighted word-level playback as helpful for language learners. Hadrien emphasized the need for pitch correction when altering TTS speed.

Pause Control - Customize pauses between sentences, paragraphs, and list items. Not decided whether this is Should or Could have.

**The user must be able to view the text being read aloud:** Priority agreed as MUST HAVE.

**The user must be able to visually emphasize the text being read aloud.** Priority agreed as MUST HAVE.

George strongly advocated for a must-have ability to disable this feature due to health concerns like epilepsy. Hadrien agreed that word-by-word highlighting can be distracting.

**Visual emphasis (highlight, underline, etc.) must be shown during Read Aloud.** Users must be able to turn this off. Priority agreed as MUST have.

**Custom Visual Highlighting - Users should adjust color/style of visual highlighting** Priority agreed as SHOULD have.

**The user of read aloud must hear content in the correct language:** Priority agreed as MUST HAVE.

Overriding default tags and choosing dialects was discussed. George described the confusion caused by dialect switching mid-content, and Hadrien argued for consistent voice settings across language variants.

Should or Could have:
* Voice Customization - Ability to override default language tag in content. Select preferred dialect/region.
* Language Switching - Should handle inline language shifts, with toggle to disable auto-switching.
* Control Over Emphasis - Use semantic cues to modulate voice (pitch, emphasis).
* Voice Switching by Character (e.g., for plays) - Seen as advanced or experimental.
* Reading Granularity Control - Allow sentence-by-sentence, paragraph-by-paragraph, or word-by-word playback.

Won’t have (for now):
* Enforced automatic voice switching for dialects - Too confusing without user override, not suitable for current tech state.

**The user must be able to listen to image alt text.** Priority agreed as MUST HAVE. 

Charles and Ioana agreed that this element must also be skippable, grouping it with other skippable content like footnotes. George introduced semantic expressiveness—using pitch to denote bold or italic text—prompting Charles to back optional implementation if markup was done correctly. Richard remarked that modern TTS engines already support this kind of expressive control.

**TTS must announce alternative text for images** (and similar elements) and must allow user to skip this if desired: Priority agreed as MUST have.

Should or Could have:
* Semantic Emphasis with Pitch - Adjust pitch or style for bold/italic text.

**The user must be able to listen to math content using synthetic speech (Text To Speech): **Priority agreed as MUST HAVE.

MathML and other accessible math formats must be supported. Verbosity and speed must be adjustable.
Identified Gaps / To-Do
* Navigation Requirements - Separate section needed for navigating while reading aloud (skip chapter, table, etc.).
* Skippable Content - Alt-text, footnotes should be optionally skippable.
* Clarify Visual Highlighting Granularity - More detail on user control of how much is visually highlighted.

### Upcoming meetings
Next meeting will be on of 28th of April. Gautier has remarked by email that we need to add requirements to skip, escape and choose verbosity. We can explore these when we review the edited read aloud section.
Meeting 21st of April is canceled.

## Working group meeting 7 April 2025
### Visual Adjustments
The changes to the requirements for visual adjustment discussed in the last meeting have been added to the document. We continued reviewing the draft user requirements document starting with the Navigation section.

### Navigation
**Navigate the list of available content and open a selected title:** Priority agreed as MUST HAVE.

**Navigate the content through the Table of Contents (TOC) or by pages:** Priority agreed as MUST HAVE.

**Navigate content forward and backward by chapters, headings, pages, paragraphs:** Priority agreed as MUST HAVE.

**Navigate through content by headings, block items, lines, words and characters by screen reader/assistive technology users:**
 Priority agreed as MUST HAVE.

Richard indicated that the first two are relevant for text and audio and audio only and text only pages, but it relies on there being page markup. This should be refined by adding if there is page markup. George wants to make sure that we capture the need to be able to efficiently move through the table of contents. We don't need specify how, but one suggestion is to use a shortcut key to get to the table of contents and then keys to jump between items. In addition, Gregorio asked if there is a common shortcut for next/previous page. Richard suggested adding keyboard shortcuts into the placeholder on documentation.
Ioana makes the remark that we should specify whether the navigation items are specific for text or audio, or do we assume we will always have both. Furthermore, for navigation through various elements we should add if available in the content. Then whether it's audio or text, the expectation is that if it's available in the book, then one should be able to use that information to navigate forwards and backwards. George also mentioned that time-based navigation is important in an audiobook. Charles agreed with this and that it would also be nice to be able to back up by, for example, a minute.

Must be able to navigate content by:
  - TOC (and focus on current reading position in TOC)
  - Pages (when marked up)
  - Chapters, headings, subheadings
  - Structured elements (for screen readers): headings, block items, lines, words, characters.

TOC should or could have:
- Tree structure support (expand/collapse).
- Keyboard navigation (hotkeys/shortcuts, include in placeholder for documentation).
- Search within TOC.
- Consider pseudo pages for publications without physical page markup.

Audio & Accessibility:
- Time-based navigation (10 sec, 1 min, etc.).
- Backup feature (e.g., to previous paragraph).
- Support both structure- and time-based navigation for audio.
- Prioritization:
- Must: Time-based navigation, 'Where am I?'.
- Should/Could: Jump to specific time index.

**Read continuously from the current position, pause and resume reading from paused reading location:** Priority agreed as MUST HAVE

**Save progression and return to the saved location on reopening:** Priority: to return to the same page is MUST HAVE, the exact location is SHOULD HAVE (noting this might not be possible)

Sean suggested that the pause and resume seems to be a screen reader functionality and not a user requirement. George replied by suggesting that the requirement here might be for the user to be able to communicate to the reading system where you've got focus.

Read Aloud & Screen Reader Coordination
- Start read aloud from chosen point.
- Continuous reading support.
- Synchronize screen reader focus with reading system.
- Acknowledge implementation complexity.

Bookmarking & Progression
- Must: Save progress and return to last page.
- Should/Could: Return to exact paragraph/audio location.

**Determine location in the content:** Priority agreed as MUST HAVE

Ioana suggested a percentage to see how far along you are in the book. Richard suggests to put percentage as the minimum information and leaving it to the developer to add add more options, depending on the format and what's available within the title.

**Determining Location in Content:** 
- MUST HAVE: User can identify their place (e.g., percentage).
- SHOULD HAVE: Chapter, track, page number when available.

### Upcoming meetings
Meeting of 21st of April is canceled.

## Working group meeting 31 March 2025
### Visual Adjustments
The changes to the requirements for visual adjustment discussed in the last meeting have been added to the document. We continued reviewing the draft user requirements document. In an effort to try and speed up these conversations, not looking to stop discussion, Richard and Kirsten made a proposal as to what the priority level should be.

**Enlarging Images:** Priority agreed as MUST HAVE.
Charles asked the question whether we thought about being able to manipulate the image, let's say like to in to reverse? A flip back from dark mode to normal color when moving to image. Richard said it could be added in explanatory text of enlarging issue, might be an option for all potential could haves in explanatory text of must haves. Ioana opted to capture this specific one in the dark mode issue. Comments will be included by the editors in the revision of the requirements document.

**Math:** Priority agreed as MUST HAVE.
Avneesh stated that requirement needs to be more specified, expecting MathML/LaTeX support not as an image. Richard raised the navigation options, should this contain contrasting highlight or zooming. Charles said this should be both; See the highlight with Read Aloud but to get a good picture of the formula you need to able to explore (zooming, able to read sub/super scripts; Must or Should: no conclusion); Charles also mentioned the ability to adjust colors of math expression (e.g. superscripts) as a could have. We'll probably create a second user requirement under math, which is about being able to zoom in to that expression on its own and do some manipulation.

**Color and Brightness:** Priority agreed as MUST HAVE.
The ability to change the colors is a must and being able to choose from the full color spectrum is a should. Julija mentioned that it might be useful to highlight that white text with black background is especially useful for dyslexic people. Furthermore it would be good to be able to adjust the color of highlighter. Question is whether this belongs here or in separate user requirement. There is also highlighting in Read Aloud, but not the color of highlighter.

**High Contrast and Magnification features of operating system platform:** Priority agreed as MUST HAVE.
No discussion.

**Display brightness:** Priority agreed as MUST HAVE.
Richard asks if this is a must/should/could in app itself or in operating system. Ioana said leave this to the hardware (or could have). Julija said not a must but would be a nice to have. Charles indicated there should be a must have here somewhere, either hardware or app -> developer can decide.

### Other discussed items:
There are a couple of additional items that came come up in recent discussions with app developers.
Font size for menus; Larger text should also be reflected in the apps. Yorrick indicated this is quite an important feature. It's something they hear back a lot from customers and should be marked as a must have. Prashant indicated that the text should still fit within the space given. 

George mentioned the requirement that users should/could have the ability to show shortcut keys on display. Richard marked this as a visual adjustment topic. Gautier replied that a lot can be done, the problem is about the space you have in the interface. 
There will be a placeholder for discussion about shortcut keys and also the need for another section on documentation.

John brings in the option that the first time you open the app you get like a wizard that let’s you adjust your comment settings, probably a should or could, not a must. 
This is another thing to consider in the in the getting started user preferences,

Ioana would like to add a low distraction interface for visual adjustments. Kirsten responded by suggesting to put in a separate chapter for UI and put this in there. Furthermore Kirsten indicated to put issues in the issue tracker for this subject if this is necessary, and then we'll able to discuss them later. This is also true for other issues, please add them to the issue tracker. This makes it possible to put in a placeholder when we get to that topic.

### Planning of meetings
No comments on current scheduling of the meetings  

## Working group meeting 24 March 2025
###	Visual Adjustments
The changes to the requirements for visual adjustment discussed in the last meeting have been added to the document. We continued reviewing the draft user requirements document.

**Line spacing, letter spacing, word spacing:** Laurent said individual settings for spacing are cumbersome, that EDRLab hears from dyslexic people that they want to add some "air" or "spacing" without the complexity of changing many settings. Sean says we should not be too specific and allow the developers to be creative in their design. Gautier asked whether we should specify the amount of spacing that is required. Richard said that we have not so far indicated dimensions, for example in relation to increasing text size or text to speech speeds. Prashant mentioned that for text scaling the W3C guidelines refer to 400%. Laurent said that we can also indicate in the document what should be avoided, drawing on the experience of the group. George asked whether the three spacing type are equally simple to implement for the developer. Laurent said that in CSS they are all the same. Kirsten mentioned that we don't have good evidence from users as to the relative importance of these. It is common to see line spacing in mainstream apps. But we can combine them in one requirement. Sean mentioned that it should be possible for users to control the settings individually. The priority for line spacing, letter spacing, word spacing were all agreed as MUST HAVE.

**Justification:** Laurent clarified that we are really discussing the options being to follow the document formatting or to override with fully justified or unjustified. We need to consider hyphenation if the option is there to have justification.  It was agreed that the user requirement can be written that it should be possible to turn off justification, and the priority is MUST HAVE.

Sean commented that we don't mention **reflow** in the requirements at the moment. He offered to draft a requirement which could be added as a new requirement or added as comments within an existing requirement.

**Margins and adjust the line length:** the priority is MUST HAVE.

Gautier mentioned that we did not make a reference to **page view or reflow view**. Charles wondered about the use of a paginated view for fixed layout content. George said we certainly want to make sure there is a scrolling view. John said that there is a paginated view where there are two pages, it should be possible to have a single page view also. Kirsten noted that paginated layout is mentioned in Ruth's user story. James mentioned that supporting a paginated view is much simpler for the content producer. Avneesh mentioned that accessible reading apps always offered the scrolling view, the paginated view came from mainstream apps trying to emulate a paper page experience. It was agreed to add new user requirements that the user should be able to view the content in a scrolling view (priority is MUST HAVE) and the user could view the content in a paginated view (priority is COULD HAVE). Gautier asked that we keep in mind that some people prefer to see the content as it is on the print page, and we may need to revisit this.

**Visually emphasize the text** being read using a contrasting highlight, ruler lines, deemphasizing the surrounding text, or other means: Gautier likes the way this is written without specifying too much for the developer. Charles agreed, sayng that there are many ways this can be done, agrees this is high importance. Often this feature is available by using the read aloud with the volume turned down. Richard confirms there are many ways this is done and it is good to keep this open. The supporting text can give some implementation examples.

### Review of process
Kirsten she is happy with the discussions, they are improving the requirements document for sure. But concerned about the speed we are going. Charles said he likes the discussions because we have the discussions and hash out a consensus view. It takes the time it takes. Ioanna says that perhaps there could be a vote in advance of the discussion to speed up the process. This can encourage us to form a view before the meeting. Avneesh suggest that we have weekly meetings to catch up. George said that the requirements he has provided have been left high level for the group to flesh out. But he could put them in more fully formed if this will help with the speed of the process. We agreed that we will try running weekly meetings for three weeks, and also try to move the process along in email and in the repo. If we can find a way to vote on items bofore the meeting, we can try that also. 

## Working group meeting 10 March 2025
### Framework for Prioritization
Kirsten proposed that we use the [MoSCoW prioritisation method](https://www.agilebusiness.org/dsdm-project-framework/moscow-prioririsation.html) and this was accepted.

The priority level can be indicated in the text of the user requirement heading and also provide a separate text field that clearly indicates the priority level. 

Kirsten mentioned that that there are some user requirements that include more than one feature. We need to be careful that we don't mix up multiple items that have different priority levels.

### Visual Adjustments
The visual adjustment requirements have been added to the document and moved to the beginning for ease of reference.

Mattias asked about the requirement to adjust display brightness, is this the device control or within the app itself. Richard replied that the user requirement is for the app. After some discussion and noting that this feature is provided in some apps but not many, the priority level was set to COULD HAVE.

Changing the typeface of the text: the priority level was set to MUST HAVE.

Changing the size of the text: the priority level was set to MUST HAVE.

Changing the text style: Charles liked the idea of being able to change the test style (for example turn off a blick of italics). However, links should be visually identifiable, usually this is by underlining. Craig said yes, underlining links is good practice. Mattias said that Dolphin has a 'simplify the text' feature. The way the explanation is written at the moment is confusing, kind of the wrong way around. If anything, someone would want to remove the styling rather than make everything underlined or italic. Richard thought this would apply to all the text rather than the use selectively applying it to a selection or a paragraph. Gautier said that Thorium has a 'clean view' for read aloud, removing text decorations. Hadrien said that this can be thought of as text normalization. And then separately, some typefaces have a bold face, and there are variable fonts that provide the capability to display at various font weights. So, we are talking about two different things. Text normalization, and the ability to choose a bolder typeface. This user requirement will be adjusted to refer to text normalisation feature. The priority level was set to COULD HAVE.

Changing the text capitalization: Hadrien mentions this is different territory, since we are now looking at changing the text content and not just the way it is displayed. What about some words (EPUB) that are written in all capitals? John mentioned that the original text formatting should be available to the user, there may be instances such as legal texts where the capitalization is rather important and carries meaning. Charles said that these discussions are making him feel this isn't such a great idea after all because if CSS is not being used then the content would need to be changed. Kirsten wondered if we should be thinking more fron the perspective of the user requirement rather than the technical implementation. Charles says that as a low vision person he hates reading block capitals, takes him twice as long. But he would expect to see EPUB or DAISY as all capitals. Craig said that having sentence case is a good approach. The user should have the control to turn it on or off. Hadrien said that sometimes all caps are used to indicate that someone is shouting. This meaning would be lost and is not conveyed semantically another way. This user requirement will be adjusted to refer to the user being able to force sentence case, that items marked as abbreviations can stay as capitals. The priority level was set to COULD HAVE.

Kirsten and Richard will update the user requirements document to make the changes agreed in this discussion. Next meeting we will continue with the visual adjustments.

## Working group meeting 24 February 2025 
###	User stories
Richard mentioned that the 18 user stories have neen moved from the wiki to the [user stories HTML document](https://daisy.github.io/reading-apps-ux-reqs/requirements/draft/). 

It will be good to add a table at the top of the document. This can be a summary and provide navigation to the different user stories.

Sean is contacting the original authors of the user stories where these could be amended slightly to provide some more balance and coverage. If there are changes agreed then he can email Richard or Kirsten to make the changes.  

###	User Requirements Document
The Functional Requirements document has been renamed to User Requirements.  The 26 user requirements that we have already are grouped by themes which can be renamed and reorganised as the document develops.

For each we will have an identifier, a user requirement statement (as a heading), explanatory text, link to a user story, and links to sources. There is still more to do for the requirements we have adapted from EPUBTest.

Note that the user requirements are numbered in the document, but these numbers will change as new items are inserted. So when referring to the user requirements in the document it is best the use the user statement.

It was agreed that document looks good enough for now.

### Editors for the Documents
At the moment Kirsten de Haan and Richard Orme are currently the editors of the documents. There is plenty to do and we want to move through this project quickly. The intention is to have a first version published by early June. 

If there are volunteers to help with the editing then please reach out to Kirsten or Richard and we will be happy to explain what is involved.

###	Developing the User Requirements
We are now building out the requirements that will capture the breadth of user needs in the [issue tracker](https://github.com/daisy/reading-apps-ux-reqs).

George explained how the process has worked for the requirement he suggested. He submitted an issue related to adding bookmarks. The issue was labelled as in scope, and there was then a dicussion in the issue tracker that included adjusting the title of the issue and refingin the language that could go into the user requirements document. We will also identify which user story should be referenced, and which sources can be cited. When there is a settled view the editors will add the relevant text to the user requirements document and close the issue.

Please go ahead and add issues. Don’t worry too much about the title and description, these are refined in the discussion.

In the call we can discuss issues that are not so simple to resolve over email or in GitHub.

Richard asked about how we can best organise the discussions so that we are not jumping from one topic to another in a call.

George reminded that it is possible to apply more than one label to the issues. This can help with organising them.

Yorick said that approaching this topic by topic is a good approach and we could use the existing structure of the requirements document as a starting point. Sean asked which is the most tricky area, maybe we could attack that first.

George said that the issues relating to workbooks, completing assignments, will be complex. He saw items being evolved on the issue tracker before the editors then refine the comments into what goes into the document. He suggested that we got some of the more straightforward areas in the bag so that we have built up a rhythmn.

Sean agreed that getting some success under belt and help us develop the strategy. Craig agreed with going for the low hanging fruit. Ioana also suggested that we prioritise based on which requirements are required by the most user stories. Richard replied that this could work. But the user stories are quite high level. It isn't always so clear which user stories to link to since specific user requirements are often implicit.

It was agreed that we will proceed with a focus on a particular group of requirements. We discussed which we can start with.

It was agreed that we will approach visual adjustments first and then navigation. Of course, people should feel free to submit issues for other areas, but this will be the priorities in the next calls and for the editors.

## Print or Export part of a book
We discussed [issue #3 Print part of a book](https://github.com/daisy/reading-apps-ux-reqs/issues/3) and [issue # Mechanism to Export Content Out of the Reading App](https://github.com/daisy/reading-apps-ux-reqs/issues/5)

George asked if this is in scope. Copy and paste from the publication is a more straightforward approach, and then they can paste into a word processor etc. So how much is in scope, if we focussed in on the copy and paste this makes it simpler.

Avneesh suggested that we should work on the issues that have a strong use case. If they do not, then we should not spend time in the first version.

Charles said that a common use case is a student who needs only part of a publication. We then discussed whether this was really a requirement for an editing tool rather than the reading app.

Ioana said that copy and paste seems to be a reasonable scope for this.

Prashant said that students need to be able to reference a section of the book in an assignment. George said that we may need an issue that refers to creating a citation. There are issues posted externally that we can link to in our discussions.

George said that this is linked to the function of exporting part of a book.

Ioana said that she would put exporting (with formatting) ahead of printing. Then the app that is exported to can handle the printing or other hard copy production. Sean said that the export would need to include image descriptions and formatting such as headings, lists, tables.

This was a complex and wide-ranging discussion and we should maybe have a way of prioritizing. Sean suggested Required, Desired, and Ideal.

Kirsten and Richard will discuss the priority levels that we can use and implement these in the issue tracker.

### Revising the UR text to make more general
Mattias suggested in [About UR 9, 10, 11, 19 and perhaps 12](https://github.com/daisy/reading-apps-ux-reqs/issues/14) that where we have referred to 'screen reader user' we can use a more generic approach to capture all users with title starting with "The user should be able to...".

As we discussed some of the detail of audio announcements, John said that we needed some more nuanced discussion. When it comes to a screen reader the functionality comes from the screen reader itself and the reading app developer should not be bearing this responsibility. Whereas for the read aloud functionlity such as changing voice, speed etc. is for them to take care of. 

Avneesh reflected that there are several items in the EPUBTest requirements that are really screen reader requirements and might be removed in future.

We worked though the issues and we agreed that the user requirements can be renamed to be more generic and then specific requirements can be spelled out in the text. The editors will revise the issues highlighted by Mattias and edit them accordingly.

## Working group meeting 10 February 2025
### User stories
Richard: We now have 18 user stories submitted to the project. Thanks to Ioana for telling us about Simona and Liviu, and thanks to Sean for adding Maria and Javier.

Sean: I had analyzed the WHO data for disability distribution. Noting that our focus is on people with print disabilities, we can strengthen our user stories. I have  submitted the user stories for Maria who is DeafBlind and Javier who has ADHD. I also suggest updating the user stories about Liviu, Thea, Sam, Oscar and Alex. By adding some additional assistive technologies and barriers this will give us broader coverage. I will liase with the original authors to discuss possible new wording.

Avneesh: We should now move the user stories from the wiki to an HTML page so that we can reference them better.

### User requirements

Richard: Last meeting there was a discussion of the test criteria from EPUBTest adapted into an initial set of user requirements. 

Kirsten: The user requirements have been revised accordingly. The approach was to revise the requirements to be more general where possible, and specific where required. It was also possible to remove some duplication, reducing the number from 30 to 25.

### Functional requirements document

Richard: George drafted a template Functional requirements document. I think the essential items to note include:
- an ID or number
- User need statement
- Priority (perhaps "essential" or "desirable")

Should each user need to have a reference to user story? It was felt that this was a good approach, sometime there may be a link to more than one.

How should we expand on the user need statement?

Yorick: the approach on EPUBTest.org is good, it helps really explain what is required and how to test successful implementation.

Mattias: yes, agree, that is a good approach. But I am confused, are the user requirements different to the functional requirements?

Avneesh: our terminology has become confused. Let's rename the document from "Functional Requirements" to "User Requirements". This is what was discussed and agreed at the DAISY board meeting.

Mattias: That helps a lot!

Richard: How can we best organise this document?

Charles: The current headings of the document take us in a direction, but then I wonder where we go from here. Rather than imposing this structure of the initial headings, better we just start adding the 25 user requirements.

Craig: I think a structure will fairly quickly make itself obvious.

Richard: OK, we will rename the document and bring in the 25 user requirements we have developed from EPUBTest, with an id. We discussed before that these are all essential, so that is what we will put until we decide otherwise. And we will link these to user stories. This way we will really start to see the document coming to life.

### Requirements incoming!

Richard: The items we identified from EPUBTest are just the start; we build out the requirements that will capture the breadth of needs we can read about in the user stories. Manfred already thought of three and posted these in the issue tracker. Let's discuss a process for how we handle these.

The process can be:
- anyone can submit user requirement as an issue
- we then check that it is in scope and not a duplicate
- we will link it to a user story (or perhaps we need a new one)
- refine will refine in discussion on the issue tracker and in the workgin group as required
- we can also set the priority this way
- when we have a consensus, we can include in the reference document
- then we close the issue

Various: Agreed, this looks good

Richard: Great, then we will welcome your submissions. We should see quite a few changes happening before the next meeting. I look forward to good discussions on the issue tracker and on the email list.

## Working group meeting 27 January 2025 
### User stories
Richard: We now have 14 user stories submitted to the project from a wide range of contributors. Any clarification needed?

George provided a use case of Alice who uses a smart speaker. Are these types of devices included? The group decided that the device or platform was not so important, the smart speaker is only the way to access the app. Certainly, voice control is included, and the requirements should be written in such a way as to be agnostic whether the app is used via a smartphone, web browser, smart speaker. The important piece to focus on is the user experience.

How about interactivity? Examples might be taking a quiz to check your understanding or even completing an assignment and submitting it to your teacher. There was a lot of discussion on this topic. 

George mentioned that the details element is natively part of HTML and can be used for the reveal answer scenario. Charles warned that some reading apps have all the details opened by default. 

James said that storing the answers in the app and submitting them externally really expands the complexity and security issues. Ioanna thought it could be possible to open the interactie exercise in an accessible external application. Certainly, these and other parts should be skippable.

Kirsten said +1 to skipability, but their customer feedback is that filling in answers is a pain point. One customer said that having to read the book in one place but then complete the answer in another can be more difficult than solving the actual question. It would need to be within the book itself, or otherwise it would need to be really easy.

George thought it should be able to take notes and save them in a file.
Charles said that adding bookmarks and notes, then exporting should be requirements. Could that also be used for this use case?

There are some more user stories that have been written and can be added to the Wiki, but the group agreed that we have an excellent range of diverse case, and we can now turn our attention to discussing the requirements. We can refer back to the user stories to check our coverage. If we find we have requirements that do not link back to a user story, then we can consider adding.

Sean suggested that we have a table or other way to see what disabilities, genders, etc. are covered. Richard agreed, this approach can also help to navigate between the many stories. Sean offered to create something for this.

### User requirements from EPUBTest
Richard: At EPUBTest there are well-established test criteria for fundamental accessibility of ebook reading systems. The test criteria have been adapted into an initial set of user requirements and placed on the Wiki. We can discuss whether these should all be accepted, and do we like the approach?

Sean: it would be possible to streamline the requirements. Some that are written for screen reader users are applicable to users of other assistive technologies.

Hadrien: yes, maybe make the requirements not so specific to a screen reader etc.
Avneesh: this is a good approach. There are some nitty gritties, with some specificity needed in some cases. A magnification user is not so interested in alt text. The desired behaviour of read aloud is different from a screen reader in some cases.
Hadrien: another difference is that with read aloud the implementor has a lot of control of the experience, with a screen reader it is really on the screen reader itself, the app developer is in their hands.
George: maybe we could capture this by referring to compatibility with assistive technologies.

Richard: ok, so before the next meeting we will go through the requirements we drafted and take this approach. General where possible, and speciific where required. Let's see how that comes out.

Next meeting we can review the new version. We will also discuss the Functional Requirements document that George drafted. How the document should be organized, what form should the requirements take. We will really appreciate the inputs from app developers for this discussion.

## Working group meeting 13 January 2025
Richard thanked all the attendees for coming, after the invitation was sent to everyone who registered for the kickoff meeting and to the [mailing list](https://daisylists.org/postorius/lists/reading-apps-ux-reqs.daisylists.org/). George sent a test message in the meeting, and it was confirmed that the message was sent to participants. We decided that we will use the mailing list for announcements from this point.

Richard introduced the key elements of the [GitHub repo](https://github.com/daisy/reading-apps-ux-reqs) that has been set up, these being the meeting notes, [user stories](https://github.com/daisy/reading-apps-ux-reqs/wiki/User-stories), [use cases](https://htmlpreview.github.io/?https://github.com/daisy/reading-apps-ux-reqs/blob/main/use-cases/index.html) and [requirements document](https://htmlpreview.github.io/?https://github.com/daisy/reading-apps-ux-reqs/blob/main/requirements/draft/index.html).

Most of the meeting was spent discussing the 5 user stories that have already been submitted. What additional user stories should we add?
•	Older people should be well represented
•	Also children
•	Someone new to technology, with reference to their reliance on getting started documentation
•	Someone new to their disability
•	Using voice input
•	Someone with a mobility or dexterity impairment
•	We should note the importance of screen reader specific documentation 

The meeting felt that the approach and length of the existing user stories works well. How do we capture the essential details though? If the details are too much for the user story then we can make an issue and provide the specific details there.
We saw that George has already made a start on the requirements document, providing an example of how this can be arranged. We discussed that there are already existing several functional requirements that we can put into this document. For many that are well established these are unlikely to be controversial and will get us off to a good start. For example, the fundaments tests used in epubtest.org can be written as functional requirements. We can proceed with this even while we are building our collection of user stories.

The use cases are helpful to provide rationale and specific detail for a functional requirement. For the requirements that are well established (and in many cased implemented) we agreed that we do not need to create use cases for these. We will write the use cases where they are needed to provide the details behind functional requirements as needed.
Several participants offered to provide use cases before the next meeting. These can be sent to the mailing list or direct to [rorme@daisy.org](mailto:rorme@daisy.org).

In the next meeting we will review the collection of use cases and the requirements document with the requirements adapted from epubtest.org.

Next meeting is on January 27 at 15 UTC / 16 CET

## Kick off meeting 16 December 2024
### Setting the scene
The kick off meeting was to brief interested people on the initiative, to welcome initial questions and comments, and propose start date and cadence of the working group meetings.

We had more than 40 people register for the meeting, with diverse organisations and many countries represented. As requested, we made a recording of the kickoff session which can be viewed at https://youtu.be/yyk6wTAHT38. 

Kirsten described the background to the initiative, providing an updated version of the short presentation given to the DAISY Board in November.

Richard explained that the motivation of this project is to enhance the experience of print disabled people using apps to read accessible content, leveraging the collective expertise and experiences of DAISY Consortium members and friends.

He mentioned that the primary audience is DAISY members and other providers of specialist reading services involved in evaluating, procuring, or developing solutions for reading services. 

The project output will be a document that expresses user requirements of individuals with diverse print disabilities for reading digital publications. The document will be highly valuable for the developers of specialized reading systems and provide inspiration for mainstream reading solutions.

For the avoidance of doubt, the project is not DAISY Consortium developing an app, but to support DAISY members and Friends who develop or commission apps.

DAISY already has an initiative at epubtest.org and Richard explained some key differences:
-	This initiative is not specific to EPUB
-	We will want to develop user requirements for both etext and audio
-	This is aspirational rather than fundamental requirements because the bar is rightly higher for services specific to people with print disabilities (for example, a DAISY library) than for mainstream services such as a commercial ebook platform.

### Questions and discussion

Irmgaard: Can we send a link of the meeting recording for those unable to attend?
Richard: Yes, this will be done.

Mary: will the requirements be specific about features such as the ability to highlight, make notes, etc.

Rick: Any chance of involving the browser engines? Given that app developers are highly dependent on browser manufacturers, perhaps they can be invited to participate.
Richard: Thanks for the suggestion.

Rick: if we were to pick a point in the future (12, 18, 24 months) and look back on this project as a success, what would that look like?
Richard: something along the lines of: the user requirements document offers something genuinely new, with clearly expressed requirements app that is helping developers understand why existing solutions do not meet all complex needs. 

Brian: would it be possible to reach out to the membership of a group such as ATHEN, where there are many professionals who accommodate students with disabilities in education. Perhaps we could get their input via a survey.

Richard: this is an important stakeholder community; we should find ways to get their insights.
Frank: will this project also include requirements for the distribution system, such as ODPS or DODP?

Richard: if agreed as a use case, the document should describe the requirements for discovery. I’m guessing it would not specify the protocol. By the way, the DAISY technical meetings have the topic of distribution protocols on their agenda.
Charles: were the leading app developers invited, what is the level of buy in?

Richard: we reached out to many, but we probably did not get them all. More suggestions welcome, and please encourage developers who you don’t see present. For the ones we spoke to, they see the value in the initiative and want to engage with the community.

### Working methods
We will have regular working group meetings supported by a mailing list and GitHub repo.

Participants are invited to [join the project mailing list](https://daisylists.org/postorius/lists/reading-apps-ux-reqs.daisylists.org/) which will be used to share information, ask questions, and announce activities.

We will soon start to collect issues and existing resources in the [GitHub repo](https://github.com/daisy/reading-apps-ux-reqs/issues).

The working group meetings will be alternate weeks starting 13 January at 15 UTC. A calendar invite will be sent to those who registered for the kickoff meeting and to the email list.

In terms of timescales, are targeting initial duration 4-6 months, and then if DAISY members and developers see the value, there could continuation.
-	January we will be start developing use cases/user stories/scenarios (drawing on personas and existing material from services and developers.
-	February we will start work on functional requirements.
-	March we will start work on the user requirements document we are targeting having a first draft out for comment in May.

Richard and Kirsten concluded by thanking everyone for their interest in this DAISY project.

