
## Branch Names

The branching strategy coding standard can be found  [here](https://github.com/MirceaDumitrescu/javascript-webgame/wiki/Branching-Strategy).

Ensure your branch mirrors the ticket number and has the title associated with it. For example

`WEB-2021: Upgrade Node Version`

Would be:

`feature/WEB-2021-upgrade-node-version`

Other variations could be  `hotfix/WEB-2021-upgrade-node-version`,  `spike/WEB-2021-upgrade-node-version`,  `techdebt/WEB-2021-upgrade-node-version`  etc.

This means the pull request is associated with the Jira ticket and it makes it easier of identify which branch code changes are associated with.

## Commits

Ensure your commits have the ticket number associated with it and describe the change. This makes it easy to find which ticket a code change was attributed to. For example,  `WEB-2021: Upgrade Node Version`  might have these commits:

```
WEB-2021: Updated POM file with new Node version
WEB-2021: Updated package versions to reflect the new Node version
WEB-2021: Applied legacy package to handle old codebase
```

## Pull Requests

Once you’re happy with your feature, create a pull request.

-   Ensure the  **reviewers**  field contains the team it’s associated with (e.g.  `front-end`  or  `backend-developers`) and any specific people you want to review it.
    
-   Ensure it has a  **label**. E.g.
    
    -   `front-end`  for front-end developers to review
        
    -   `backend`  for back-end developers to review
        
    -   `do-not-merge`  if the code can be reviewed but should not be merged
        
-   You can have multiple labels
    
-   Make sure the  **description**  of the ticket is easy to understand to ensure that a developer reading the pull request can understand the context of the ticket. At a minimum it should contain:
    
    -   A link to the Github ticket
        
    -   A description of the change
        
    -   Any notes the reviewer needs to be aware of (anything the reviewer needs to look out for/will likely comment on)
        
    -   Associated screenshots if there are any UI adjustments
        

You should read through the pull request yourself and try to spot anything you may have missed in development. This reduces the feedback cycle time of the ticket.

Your pull request will need reviewing by  **two developers from the associated discipline**. This means, if your Pull Request contains both front-end and back-end code it will need  **four approvals**  to proceed (two from front-end and two from back-end if the team is big enough).

Try to ensure your pull request is as small as possible. Larger pull requests take more time and are often harder to give a quality review on.

## Integration Branch

If your ticket cannot be broken down, or needs to be merged as one consider creating an integration branch. For example,

`WEB-2022: My new package`

Might have four branches associated with it:

```
feature/WEB-2022-my-new-package-integration
feature/WEB-2022-editor-configuration
feature/WEB-2022-back-model-for-my-new-package
feature/WEB-2022-markup-and-styling

```

You would create three pull requests for the latter three branches, which, once reviewed can be merged into the  `feature/WEB-2022-my-new-package-integration branch`.

Once all of the code is in  `feature/WEB-2022-my-new-package-integration`. A new PR should be opened with links to the existing reviews. The reviewers of the original branches should then do a sanity check of the code as a whole.