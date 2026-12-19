---
title: "Complete workflow for Docs-as-code"
author: "Ravikiran K C"
date: 2026-12-18
category: "Docs-as-code"
reading_time: "8 min"
---

# Complete workflow for Docs-as-code

Docs-as-code can sound like a tooling decision. In practice, the useful change is a working habit: you keep documentation beside the product, review changes with the team, and publish through a process you can repeat.

You do not need to become a software engineer to take part. You do need a shared place to make a change, check it, and see what readers will get. Here is how one documentation update can move from an initial request to the next round of maintenance.

## 1. Begin with the reader's problem

"Update the setup docs" tells you where someone thinks the work belongs. It does not tell you what the reader is struggling with. Before you edit, find out what the person is trying to do and what changed in the product.

For a feature in development, ask the product owner or engineer to walk you through the intended experience. For an existing page, support tickets, customer questions, search terms, and feedback can show where readers get stuck. Each source offers a clue; none tells the whole story.

Add the useful context to the work item so it survives the conversation:

- Who is the reader, and what are they trying to accomplish?
- Which product area and version are involved?
- What changed, and what should the reader be able to do afterward?
- Who can confirm that the instructions match the product?
- Do you need to coordinate a release, security, localization, or review?

You may not have every answer on day one. Record the open questions and find someone to resolve them. That is better than filling the gaps with assumptions that later become instructions.

## 2. Choose a useful shape for the content

Before you create a file, look at the existing docs. There may be a page that needs a careful update rather than a new neighbor with almost the same title. Check the navigation, nearby procedures, and the terms the product already uses.

Then choose a format that fits the reader's job. A concept page explains an idea. A procedure helps someone complete a task. A reference describes options or behavior. A tutorial teaches through a guided example. Use your team's names for these page types; the labels matter less than choosing a structure that helps the reader.

A rough outline is enough to get started. Note the result the reader needs, what they must have first, the steps in order, and what they should see when the task works. Add an alternative or recovery path if the task can reasonably go wrong. You can refine the headings after you know the content belongs in the right place.

## 3. Make the change in the repository

Create a branch for the request and edit the Markdown source. Keep the change focused. A reviewer can follow one clear documentation update more easily than a page rewrite mixed with unrelated cleanup.

Write instructions in the order someone uses the product. Put commands next to the explanation that gives them meaning, label values the reader needs to replace, and show the expected result when it helps them know they are on track. Use a warning when there is a real consequence, and explain what that consequence is.

For example, a short procedure might look like this:

```markdown
---
title: Configure a project
---

# Configure a project

Use this procedure to connect a project to your workspace.

## Before you begin

- Sign in with an account that can manage the project.
- Have the project identifier available.

## Configure the connection

1. Open **Settings** and select **Connections**.
2. Enter the project identifier and select **Save**.
3. Confirm that the status changes to **Connected**.
```

Follow the repository's conventions for front matter, links, code fences, and images. Use the version and commands the project defines for its site generator. A page that works on your machine but fails in the team's build is not ready to merge.

## 4. Preview the page, not just the source

Run the local preview command and read the rendered page as if you have never seen the feature before. Markdown can look tidy while the published page has a broken link, a missing image, or a code block that is hard to scan.

When you can, follow the steps in the product. Check that the labels and defaults are current, the command works, and the result matches what the page promises. Then check the basics: headings, navigation, links, images, and narrow-screen layout. Reading the instructions aloud can catch steps that are technically complete but awkward to follow.

## 5. Ask for review with enough context

Commit the source and any supporting assets, then open a pull request. Explain the reader problem and the change you made. Mention the product version and call out anything a reviewer should verify; reviewers should not have to reconstruct the request from a branch name.

Choose reviewers for the questions you need answered. An engineer or subject-matter expert can check product behavior. A writer or editor can check structure, terminology, and clarity. Sometimes one person can do both, but the responsibilities are different. Resolve comments in the same branch so the discussion stays with the final change.

## 6. Let automation catch repeatable mistakes

A pull request can run checks that are tedious or easy to forget by hand. Depending on the repository, those checks might validate Markdown and front matter, find broken links, build the site, or run examples. A preview deployment is useful too: reviewers can read the page in its finished context before it goes live.

The commands depend on the project. A Node-based docs site might use something like this:

```sh
npm ci
npm run lint:docs
npm run check:links
npm run build
```

Do not copy these commands blindly. A different generator or build will have its own scripts. The useful part is the feedback, not the command names. Make failures point to the file and problem so you can fix them without decoding the build system.

Automation has limits. A successful build cannot tell you whether the procedure describes the right behavior or whether a reader can follow it. Keep the human review; let checks handle the things they do well.

## 7. Merge and check what readers see

When the review is complete and the checks pass, merge according to the team's release process. Some sites publish on every merge. Others ship docs with a product release or version tag. That difference matters: do not tell readers a feature is available until the product and its docs are released together.

After publishing, open the live page. Find it through the navigation, check its version, and try its links and examples. A green build is a good sign, but it is not the same as seeing the page where readers will use it.

## 8. Keep the page in good shape

Published docs age. A setting gets renamed, a default changes, or an example quietly stops working. Give important pages an owner and revisit them when the product changes. Support questions and search behavior can point to confusing or hard-to-find content. Treat them as signals to investigate, not automatic proof that a page is wrong.

When a page moves, add a redirect if the site supports it. When a feature goes away, update or retire the instructions instead of leaving a dead path behind. These follow-ups belong to the workflow; they are not cleanup someone else will magically get to later.

Markdown gives you readable source, Git keeps the history, and the build makes publishing repeatable. The value comes from the people around those tools agreeing on how to check a change and who is responsible for what readers see.

## The workflow in one line

**Understand the request → find the right page → write and preview → review and check → publish → come back when the product changes.**

That last step is easy to leave out. It is also what keeps documentation useful after launch.