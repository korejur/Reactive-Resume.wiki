## Employer/Company description at the beginning of each section

---

This issue was requested in June 2024 and can be found at: https://github.com/AmruthPillai/Reactive-Resume/issues/1974

This user user requested this feature on the basis that not everyone is familiar with the company they work at. As such, they request a short description as a way to introduce the company. Currently, even though there was a summary box already, this box was not intended for company introductions.

## Requirements

---

- As a user, I want to be able to input a short description through a new optional text field so that I may be able to introduce any company/employer.
- As a user, I want the short description to appear before any other field and have it be shown in each section of experience.

![Figure 1 - Example of other input boxes in the experience section](https://github.com/user-attachments/assets/f57d6608-ed2f-49fa-aa14-fb7c08ab80d4)

*Figure 1 - Example of other input boxes in the experience section*



## Design of the fix

---

Since this issue falls in line with other already existing features, it is possible to observe their implementation and understand how it is supposed to interact with the other items such as “company” and “position”.

After reading the user’s request, several use cases were thought of being covered to ensure that the implementation would be according to what was requested:

- The entered company description shall be saved and loaded correctly in the intended order in the intended CV.
- The company description shall be optional and not affect any other item formatting or the overall CV.

For the feature to do what was asked, it was defined right away that a text box would have to be used. To avoid code bloat, it was also defined that the text box type would be one already existing in the code, as those are already more than capable of handling the task. 

To be clear, the goal was to introduce a new optional input, one that would be named “Company Description”. The introduction of this optional input in the app requires both UX and schema work to ensure consistency in order to guarantee data would be saved and displayed properly.  

![Figure 2 - Diagram representing the user flow for adding a Company Description
](https://github.com/user-attachments/assets/00c635aa-5025-402c-9db9-52aa56c95066)

*Figure 2 - Diagram representing the user flow for adding a Company Description*

Having developed that workflow and keeping it in mind as the solution to develop for this issue, work was put in to understand the extensive code base already existing so that the changes would fall in line with other inputs.

This means, the relevant schema *experienceSchema* in the file *experience.ts* would have to receive changes that would not break the already existing logic. Once this schema was extended to include the newly created “Company Description” input, the React component responsible for the experience dialog would have to be updated correctly. 

As such, the *ExperienceDialog constant* in the file *experience.tsx* had to be updated to match the newly modified schema. Then, this project’s *FormField* input method was chosen.

Another design challenge lies how or where to enforce a character limit so that the feature respects the original request of a short description all while maintaining a clean interface. This restriction was applied in *experience.tsx,* limiting the description to 50 characters. 

At first, the lack of a visual indication of where the limit lies created some confusion and as such, it was decided that a visual indicator would be added near the input’s name in a way that would not alter the already existing spacing between items.

The result is a minimal, user-friendly enhancement that respects already existing design choices and that improves the resume’s ability to convey information about the user.

The following figure allows us to observe the implementation in the experience form, as the user will end up visualizing it.

 

![Figure 3 - Finalized experience form with company description](https://github.com/user-attachments/assets/f6765bff-4178-4ce8-afe7-b4953bfc9fcc)

*Figure 3 - Finalized experience form with company description*

## Changes to the source code

---

This fix was applied in several source code files being the two main files: 

*libs/schema/src/sections/experience.ts* and *apps/client/src/pages/builder/sidebars/left/dialogs/experience.ts*

And also in: *apps/artboard/src/templates/template.tsx w*here “template.tsx” consists of one out of  12 possible *CV templates* such as *rhyhorn.tsx* or *onyx.tsx.*

Source code changes in ../sections/*experience.ts:*

![Figure 4 - experience.ts source code file with the experience schema](https://github.com/user-attachments/assets/78d10aa7-7de1-4149-ba85-e7cfdde7722d)

*Figure 4 - experience.ts source code file with the experience schema*

Source code changes in *..dialogs/experience.tsx:*

![Figure 5 - experience.tsx source code file ](https://github.com/user-attachments/assets/11259a3f-b4ca-415d-a780-f91a1eca8736)

*Figure 5 - experience.tsx source code file*

As previously mentioned, changes were also made to the templates so that the company description would be rendered before any other experience item, as requested.

Changes in *bronzor.tsx:*

![Figure 6 - One of the many CV template files and the small change to support the new input](https://github.com/user-attachments/assets/40131059-51a9-442d-b18b-fb7f51fdc2ea)

*Figure 6 - One of the many CV template files and the small change to support the new input*

## Submit the fix

---

After the solution was implemented successfully, it was tested locally in several browsers such as *Chrome, Firefox* and *OperaGX* using the latest changes from the pull request that was published to ReactiveResume’s github: https://github.com/AmruthPillai/Reactive-Resume/pull/2289