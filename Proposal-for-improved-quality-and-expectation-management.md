## Problem Description
1. **The level of vetting and the vetting process is unclear.** In fact, the tool is titled “Accessible UI Components”, which implies _“fully accessible”_ to many people. However, the list relies on (self-)declaration of accessibility.

2. **The quality expectation for WAI resources is rather high.** Many people just want to _“grab and go”_. They rightfully expect that WAI resources are fully accessible. However, it is not obvious that these are not WAI resources.

3. **There is no absolute accessibility for all situations.** Even the best components might not work in all assistive technology and web browser combinations. People need to understand the components that they are adopting, regardless of the vetting process.

4. **Fully vetting is not scalable.** Checking every entry and keeping the entry status up-to-date is very resource intensive. We need a more flexible and dynamic model to be able to handle larger amounts of entries.

5. **Need to avoid misuse of the system.** This includes posting bad code for self-promotion, malicious use (eg. spam and spyware etc.), and misusing the system as a free “check your component” service. We need serious entries.

## Proposed Approach
1. **Manage Expectations:** This includes rethinking the resource title, presenting relevant parts of the disclaimer more clearly, and making it clear that the entries rely largely on self-declaration without rigorous vetting.

2. **Improve Transparency:** This includes enforcing more detailed declaration of accessibility conformance during submission, and providing this more clearly on the front-end. It also includes highlighting any disputes.

3. **Encourage Component _Owner_ Responsibility:** By asking owners to submit their components, they’d want the information to be correct. Also they are the best to know the goals and limitations of their products.
    (_Note:_ Owner is the general term for the creator or the creating organization of the component, not necessary an individual person.)

4. **Encourage Component _User_ Responsibility:** Encourage component users to provide comments and to check the tools for applicability in their specific situation.

5. **Engage the Community:** Recruit volunteers from the community who are interested in reviewing and discussing entries. They are _not_ gate-keepers or acting on behalf of W3C/WAI. They are active feedback providers.

## Detailed Action Plan
1. **Improve Resource Title:** Consider a different title to “Accessible UI Components List”, to better clarify that
    * the components might not necessarily accessible in every situation.
    * the information is supplied by vendors.

    [➡ Naming the Resource][naming]

2. **Highlight Vetting Process:** Clarify that information relies primarily on self-declaration, possibly by using a sub-title and/or a prominent intro paragraph.

3. **Highlight Feedback Process:** Currently the “report a problem” is fairly subtle – consider making it much more prominent to (1) encourage community feedback and (2) indicate that entries may have problems.

4. **Provide “Statement-Builder”:** Currently submitters must confirm accessibility but do not need to provide an accessibility statement. We should provide a required form for submitters to declare:
    * The level of WCAG and ATAG the components conform to;
    * The specific Success Criteria that they meet or not;
    * The accessibility-support baseline assumptions made.

5. **Better Highlight Statements:** The accessibility statements provided during the submission process should be clearly identifiable from the front-end, to communicate the status more clearly.

6. **Provide Commenting Function:** In addition to "report an issue", anyone should be able to discuss components. Comments are publicly archived and also sent to the submitters. This provides a way to openly discuss any issues and limitations, but also a service for submitters to provide clarification and receive feedback. We do not expect much need for moderation resources, maybe similar to the tools list mailing list (very low traffic).

7. **Highlight Comments Threads:** Make the discussion threads visible from the front-end, so that users are more encouraged to read up on the potential issues and limitations of the components, and to encourage further feedback.

8. **Involve Reputable Experts:** Leverage the interest of individuals from the community who volunteers 2 hours per week to check new entries and review feedback on existing entries. This should seed and encourage community participation, and also some level of self-regulation (eg. “trolling” and other such issues).

9. **Impose Sanity Checks:** Every component is checked for basic accessibility hurdles shortly after submission. The criteria for checks is available publicly and can be updated on a regular basis for clarification and other additions that come up during the checking process.

9. **Impose Owner Submissions:** Currently anyone can submit an entry for any component. Given this new process and measures, it will be necessary that submissions come from the owners/developers/vendors directly. They need to declare that they are authorized to represent the component.

10. **Impose Responsiveness:** Submission criteria should make it very clear that submitters are expected to respond to any comments and discussion that come in, especially to any reported complaints. Not responding to and/or addressing complaints can result in removal of the entry.

11. **Impose Self-Re-Evaluation:** Submission criteria should require submitters to update their entries yearly. This includes revising and resubmitting the accessibility declaration, to ensure its currency. Submitters receive an email to remind them 60 and 30 days prior to the deadline. Not responding results in removal of the entry (for a period at least?).

12. **Review and Revise Policies:** Revise or create
    * submission criteria,
    * disclaimers,
    * information on the sanity check processes and rules,
    * and any other instructions to better reflect the process and expectations for both the public and submitters.

[naming]: https://github.com/w3c/wai-components-gallery/wiki/Naming-the-Resource/_edit