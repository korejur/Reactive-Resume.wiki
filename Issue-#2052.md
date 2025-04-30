# Embed URL/Website in College/Institution name (#2052)

## Issue Description and Requirements

This issue proposes a feature enhancement for Reactive Resume to **optionally** allow users to associate a URL or website link with the "College/Institution" name entered in the education section.

This is how the feature is described in the GitHub Issue:

![image](https://github.com/user-attachments/assets/2eb8cd48-be9c-40a4-a6f1-6381ce045073)

**Description:**

Currently, the "College/Institution" field only accepts plain text. The suggested enhancement is to enable this field (or add an associated field) to accept an **optional** URL. When a URL is provided by the user, the displayed institution name on the generated resume should become a hyperlink pointing to that URL. If no URL is entered, the institution name should continue to function exactly as it does now (displaying as plain text).

![image 1](https://github.com/user-attachments/assets/1f93e0de-9a9c-43cf-acfb-b2fe9b85e5a4)

**Requirements:**

1. **Optional Input Mechanism:** Implement a way for users to **optionally** input a URL associated with the College/Institution name in the resume editor's education section. It should be clear to the user that providing a URL is not mandatory.
2. **Conditional Hyperlinking:** Ensure that **only if** a URL is provided, the College/Institution name appears as a clickable hyperlink in the generated resume (both digital/PDF and potentially live preview formats).
3. **Preserve Existing Functionality:** If no URL is provided for an institution, the name **must** appear as plain text without any link, maintaining the current behavior.
4. **User Experience:** The implementation should be intuitive, clearly indicating the optional nature of the URL field, and should not disrupt the standard workflow for users who do not wish to use this feature.

**Benefit:**

This feature aims to improve the interactivity and professionalism of resumes created with Reactive Resume by providing direct, clickable access to the educational institution's website **when desired by the user**, facilitating verification or further exploration by resume viewers (e.g., recruiters, admissions committees).

## Design of the changes

While designing this feature, a lot of time was spent understanding the code base to ensure seamless integration of the new feature into the already existing structure. 

We started by thinking how we would we display to the user this option to bind the URL to the Institution name. Many options such as switches and check-boxes were brainstormed but we ended up going with the Toggle button to maintain the visual consistency of the website. This button will be positioned beside the place where the user inputs the URL, to make it easier to understand what it’s related to. A tool-tip would also be added to further aid visual clarity and UX. 

Since this feature was only requested for the Institution name, we would only add this option in the “Education” form of the Resume builder. Every “Education” components of the Resume will have this feature. We then started understanding that we would have to modify the code in 2 main spots: the “builder” (where the user builds the Resume) by adding the option that allows the URL binding; and the “art-board” where the resume templates are located, to make them capable of handling the new structure of the “Education” section on the resulting form coming from the “builder”. 

![image 2](https://github.com/user-attachments/assets/c6761dc2-c274-45b5-ac71-2c3a9e15a604)

## Changes to source files

There were 17 files altered:

templates:

- `apps/artboard/src/templates/azurill.tsx`
- `apps/artboard/src/templates/bronzor.tsx`
- `apps/artboard/src/templates/chikorita.tsx`
- `apps/artboard/src/templates/ditto.tsx`
- `apps/artboard/src/templates/gengar.tsx`
- `apps/artboard/src/templates/glalie.tsx`
- `apps/artboard/src/templates/kakuna.tsx`
- `apps/artboard/src/templates/leafish.tsx`
- `apps/artboard/src/templates/nosepass.tsx`
- `apps/artboard/src/templates/onyx.tsx`
- `apps/artboard/src/templates/pikachu.tsx`
- `apps/artboard/src/templates/rhyhorn.tsx`

dialog form UI:

- `apps/client/src/pages/builder/sidebars/left/dialogs/education.tsx`
- `apps/client/src/pages/builder/sidebars/left/sections/shared/url-bind.tsx`

form schemas:

- `libs/schema/src/sample.ts`
- `libs/schema/src/sections/education.ts`
- `libs/schema/src/shared/url.ts`

## Feature source code

This feature is not something that existed in the current code. In simple terms, we would have to adapt the original form with an option to bind the URL to the institution name.

This is where the new component URLBind originates. An extension of the already existing URLInput that was previously being used for the input of the institution URL with an added option “bind” that is false by default and defines if the URL is to be bound to the institution name or not, maintaining the original behavior of the form but extending it. 

![ccd4d8cd-7e7f-4a15-a37d-dd10dc87dd7c](https://github.com/user-attachments/assets/04f20e64-ccd6-4654-89a7-013322a6c591)
![6d122e7c-2a9c-4ac8-be4e-362f6759c686](https://github.com/user-attachments/assets/cb13bcce-be08-42fe-905a-af6ecc6244cf)

In the UI, this new option would present as a Toggle (off by default) with a representative “Link” icon to explain to the user that they are binding the URL to the Institution. There is also a tool tip to explain even further the feature.

![220c351f-1a07-4181-b0f4-37bfbf03f22e](https://github.com/user-attachments/assets/e6a13b1d-28f8-4763-a3a1-aef6484ee5bf)
![c26ae8f9-50b2-495b-95a5-d75e59b83ab8](https://github.com/user-attachments/assets/80feaf3c-015a-40b2-aeb7-5e9a0127f606)

After this, we would need to modify the form schemas to accept this new field:

![a9354b2d-8d6b-4aa8-90ae-a02fef9f359e](https://github.com/user-attachments/assets/ee4abc07-05b9-42eb-8ff7-841093372fb2)
![7178424b-4354-4d4b-86b7-5c7feaf7e43e](https://github.com/user-attachments/assets/acff57bf-d7ff-4e42-8c3a-5002a8bfdb24)

Finally, this new option needs to be handled in the PDF final result. All 12 different templates of the resume will need changes to handle this new option. Since they are all very similar, here’s an example of the *pikachu* template:

![a3fc0748-0807-4012-8387-ffab22844a77](https://github.com/user-attachments/assets/86133a61-f2f2-4836-87ed-10da994868d8)
![8352c6b5-c21f-4e9d-8178-e4f5b68d0785](https://github.com/user-attachments/assets/fd1c078a-a722-4b31-a917-761a59ebba6a)

Here there was needed extra attention to not alter original behavior:

![image](https://github.com/user-attachments/assets/edcd6022-657e-44b1-ae5c-07827a4dd414)


This is the final result in the PDF preview, the URL-bound in the Institution name.

![image](https://github.com/user-attachments/assets/ab9fdec2-28c6-44ea-9dbf-4e021b0f9119)

## Submit the fix

The commit message followed the contributing guidelines.

![image 5](https://github.com/user-attachments/assets/865c95a8-34f6-4d65-8e89-dcf58f796104)

![image 6](https://github.com/user-attachments/assets/ce362801-4eb9-42fa-82d8-77d33b7cee73)

