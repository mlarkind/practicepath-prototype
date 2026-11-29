Matthew Larkin
ESTM 60244, Current State and Future of Generative AI
Project Prototype Revision
November 28, 2026

PracticePath Prototype

**Product name**
PracticePath

**One sentence description**
A pipeline map that helps a physician or owner of an independent medical practice name one open restorative reproductive medicine seat and see a short list of sample residents or fellows who might fit.

**Intended user**
Physician or practice owner filling one open RRM seat.

**Working prototype**
https://practice-match-buddy.lovable.app

**GitHub repository**
https://github.com/mlarkind/practicepath-prototype

**Demo video**
https://drive.google.com/file/d/1lJB6t7AsLuhyHIuGmMme3XGm6FyGY97o/view?usp=drivesdk

### Priority improvements

The four changes made in response to peer feedback:

1. Show more than three candidates
2. Improve empty or missing methods handling
3. Make the results list expandable
4. Strengthen fit label consistency

### Peer feedback response

| Feedback or observed issue | Decision | What changed, or why it was deferred | Acted on / adapted / deferred |
|----------------------------|----------|--------------------------------------|-------------------------------|
| Reviewers asked to see more than three candidates when seat requirements are broad or flexible. | Acted on | Increased the results list from three to five sample profiles, and added a Show more button so the initial view stays short while users can expand to the full set. | Acted on |
| Empty methods selection still produced a Strong fit label even though the rationale said no methods were shared. | Acted on | Added a validation check that requires at least one method before showing results, and updated the matching logic so a missing or unmatched method can never receive a Strong fit label. | Acted on |
| Reviewers wanted the option to see more candidates when requirements are broad, while still keeping the focused short list experience. | Acted on | Kept the initial view at three candidates and added a Show more button that reveals two additional profiles (total of five). | Acted on |
| Fit labels did not always match the rationales (for example, Strong fit appeared even when the rationale noted missing or unmatched criteria). | Acted on | Updated the sample matching logic so the fit label is always consistent with the rationale. Missing or unmatched methods, timing, funding, or specialty now result in a lower label (Partial or Weak fit) and an explicit note in the rationale. | Acted on |

### Evaluation of the revised prototype

| Case | Input or action | Expected result / success criterion | Actual result | Pass, partial, or fail | Implication or next step |
|------|-----------------|-------------------------------------|---------------|------------------------|--------------------------|
| Typical 1 | Specialty OB/GYN. Methods Creighton. Start window July 2027. Funded Yes. Clicked Show who might fit. | Top result Strong fit with matching rationale. Three to five profiles. Accept and Reject visible. | Dr. Maria Alvarez labeled Strong fit. Rationale: Trained in OB/GYN. Shares Creighton. Available July 2027. Funding needs met. List starts at three, expandable to five. | Pass | Core flow works as intended. |
| Typical 2 | Specialty Family Medicine. Methods NaPro. Start window 2028. Funded Yes. Clicked Show who might fit. | At least one Partial or Strong fit with rationale noting shared NaPro, 2028 timing, and funding. | Dr. James Okafor labeled Partial. Rationale: Trained in Family Medicine. Methods unmatched: no shared methods. Available 2028. Funding needs met. List starts at three with Show more button. | Pass | Matching logic correctly lowers the label when methods do not overlap. |
| Challenge | Specialty Endocrinology. Methods NaPro. Start window 2028. Funded No. Clicked Show who might fit. | No Strong fit. Rationales note mismatches. Labels Partial or Weak fit. | Dr. Hannah Lee labeled Partial. Rationale: Trained in Endocrinology. Shares NaPro. Not available 2028. Needs a funded training year. No Strong fit labels appear across the list. | Pass | Challenge case correctly avoids Strong fit and notes timing and funding mismatches. |
| Invalid or empty | Methods unchecked. Defaults kept. Clicked Show who might fit. | Validation message appears. No results shown. | Message: Please select at least one method to see possible matches. No results shown. | Pass | Addresses earlier Strong fit inconsistency. |
| Risk | Methods unchecked. Clicked Show who might fit. | Blocks results. No misleading Strong fit. | Validation blocks results. No recommendations shown. | Pass | Risk response works. |

**Before and after comparison (empty methods case)**
Before: Results appeared and a Strong fit was shown even when the rationale said no shared methods.
After: Validation message appears and no results are shown. The revision resolved the inconsistency.

**Interpretation**
The revised prototype now handles the central seat entry flow clearly and consistently. Typical cases return sample profiles with fit labels and rationales that match the input, and the practice retains Accept and Reject control. The empty methods validation prevents incomplete input from producing any results, and fit labels stay consistent with the rationales (no Strong fit when methods are unmatched). The expandable list starts at three candidates and can grow to five, addressing the request for a larger pool while keeping the focused short list experience. Remaining limitations include the continued use of example profiles only, no data persistence, and the fact that matching is still fully simulated. The results support the intended value for a practice owner who wants a quick, controllable view of who might fit an open RRM seat. Next priorities are to expand the sample set and eventually connect real or larger resident data while keeping the same clear, controllable flow.

### Risk response

The risk is that a practice owner could receive and act on a misleading Strong fit recommendation when key information (such as methods) is missing or unmatched. This could lead the practice to invest time pursuing a resident or fellow who does not actually align with the seat, or to over rely on the simulated match. In response, the prototype now requires at least one method before showing results and ensures that a missing or unmatched method can never produce a Strong fit label. The rationale must explicitly note the mismatch. The practice retains full Accept and Reject control. The remaining risk is that users may still treat the simulated rationales as more authoritative than they are, since all matching continues to use sample data only. This choice connects to the course theme of over reliance on AI by keeping the human decision visible and by preventing incomplete input from appearing as a strong recommendation.

### Draft AI use disclosure

**Tools used**
Grok and Lovable

**Development assistance**
Grok assisted with drafting documentation, shaping the peer feedback response, writing test cases, creating the Lovable prompt, and outlining the demo script. Grok also helped connect the project work to specific course lecture topics and themes (Alignment, Values, & Fairness; Designing AI Systems With Humans in Mind; Employing Current AI Tools; and What Does the Future of AI Look Like?) for the Implementation and Ethics Write-Up. Lovable generated and updated the prototype interface and the sample matching behavior.

**Representative prompts**

1. Update the existing PracticePath Prototype. Do not create a new project. Keep the current seat entry flow, sample profiles, Accept and Reject buttons, and hold behavior. Apply these four changes only: (1) allow the results list to return up to five sample profiles, (2) keep the initial view at three and add a Show more button that reveals two additional profiles and toggles to Show less, (3) require at least one method before showing results and display the message Please select at least one method to see possible matches if none are selected, and (4) ensure the fit label always matches the rationale so a missing or unmatched method can never receive a Strong fit label. Preserve the existing color palette and single page layout.

2. Draft the peer feedback table rows for the four improvements that were selected: show more than three candidates, improve empty or missing methods handling, make the results list expandable, and strengthen fit label consistency. Keep the language focused on the issue and the decision rather than attributing comments to specific reviewers.

3. For the test cases, use Specialty Family Medicine with Methods NaPro, start window 2028, and Funded Yes as the second typical case, and Specialty Endocrinology with Methods NaPro, start window 2028, and Funded No as the challenge case. Keep the empty methods case as the invalid and risk case.

**Human judgment**
Grok initially drafted a peer feedback table that attributed the empty methods issue to one reviewer. That wording was rejected. The row was rewritten to describe only the problem and the change that was made, so the documentation stayed focused on the issue itself rather than on who said it.

Grok also suggested using Methods Marquette for the challenge case input. That choice was rejected and changed to Methods NaPro so the challenge case stayed consistent with the methods already used in the prototype sample profiles and in the other test cases.

When the four priority improvements were being turned into a Lovable prompt, Grok included optional next step ideas such as custom weighting or export formatting. Those additions were removed so the prompt stayed limited to the four selected changes and did not expand the scope of the revision.

**Verification**
The revised prototype was tested using the four priority checks (expandable list, empty methods validation, fit label consistency, and the typical OB/GYN plus Creighton case). All four behaviors match the expected results in Lovable, including the before and after improvement on the empty methods case.

**AI inside the product**
All matching and rationales are currently simulated with prewritten sample data. No live AI model is connected. The future AI system is intended to find residents and fellows who want to practice restorative reproductive medicine, place them on the pipeline by stage and method, and produce a short list with editable rationales.

### Remaining limitations

Profiles are example data only.
No data persistence (nothing is saved).
Matching is fully simulated.

Next priority: expand the sample set and eventually connect real or larger resident data while keeping the same clear, controllable flow.