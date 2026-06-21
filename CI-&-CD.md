For anyone looking to build Baballonia, here's the TL;DR.

# Building Baballonia

Baballonia is comprised of 3 parts:
- The Desktop App (this repo)
- The Babble Calibration Overlay
- The Babble Trainer

When you run the `Build` action on this repo, you'll see the following options:

<img alt="image" src="https://github.com/user-attachments/assets/70256cd7-5587-4d4e-9177-d0a69f1f9ef0" />

Let's break this down:

- If *nothing* is ticked, a build will be created under the action it was run under
- If you tick "Publish Release", this will create a new release build. If you do this, you *must* supply a version number
- If you tick "Mark as Pre-Release", this will mark the above build as a pre-release
- If you tick "Publish to Steam", this will send the build to SteamWorks for (manual distribution)

The rest of the fields are optional.

# Building the Babble Overlay

Same as above, but without "Publish to Steam".

# Building the Babble Trainer

Same as above, but without "Publish to Steam".