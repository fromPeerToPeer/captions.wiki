The best way to submit corrections on Peer to Peer captions is to create a pull request (PR).

## Technical reviewers create a PR against a proofreading branch

* go to [fromPeerToPeer/captions](https://github.com/fromPeerToPeer/captions) and click the fork button
* clone your fork of the repository to your workstation
* check out the branch called `proofreading-{guest-name}-captions` (replacing `{guest-name}` with the name of the guest featured in the video that you're proofreading)

Make your corrections on that branch. (Read our article on [Proofreading captions as a technical reviewer](https://github.com/fromPeerToPeer/captions/wiki/Proofreading-captions-as-a-technical-reviewer) to learn about the kind of corrections we're looking for.) 

When you've finished making your corrections:

* push your changes to the `proofreading-{guest-name}-captions` branch of your personal fork
* go to the GitHub page for your repository
* click the "Branch" button and switch to the `proofreading-{guest-name}-captions` branch
![Select the branch](https://raw.githubusercontent.com/wiki/fromPeerToPeer/captions/images/selecting-a-branch.png)

* click the "Pull request" button
![Press the Pull Request button](https://raw.githubusercontent.com/wiki/fromPeerToPeer/captions/images/pull-request-button.jpg)

* ensure that your pull request targets the `proofreading-{guest-name}-captions` branch of the `fromPeerToPeer/captions` base fork
* Give the PR a title including the episode number (e.g. `#4`) and the timestamps for the portion that you proofread (format: `h:mm-h:mm`)
![Opening a Pull Request](https://raw.githubusercontent.com/wiki/fromPeerToPeer/captions/images/creating-a-pull-request.png)

* Click the "Create pull request" button

