1. Close all issues for the current release milestone or push them out to next milestone.
1. Update `version` in package.json to appropriate version number.
1. Make a draft Release with notes and appropriate version number as the tag.
1. [Publish a build for Windows, Mac, and Linux](https://github.com/wonderunit/storyboarder/blob/master/DEVELOPERS.md#publishing) to the existing draft Release, which will automatically upload binaries and metadata.
1. Update any server data files (e.g.: `messages.json`)
1. Publish the Release
1. Send a message out to users.