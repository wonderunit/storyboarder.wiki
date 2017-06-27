# How to make a release for Storyboarder

1. Close all issues for the current release milestone or push them out to next milestone.
1. Update "version" in package.json to appropriate version number.
1. [Make a build for Windows, Mac, and Linux](https://github.com/wonderunit/storyboarder/blob/master/DEVELOPERS.md#building-a-release)
1. Make a release and tag new version number, attach the release binaries.
1. Update any server data files (e.g.: `messages.json`)
1. Send a message out to users.

### Building for Linux and Windows with Docker for Mac

Install Docker for Mac, then:

    git clone git@github.com:wonderunit/storyboarder.git
    git pull
    docker run --rm -ti -v ${PWD}:/project -v ${PWD##*/}-node-modules:/project/node_modules -v ~/.electron:/root/.electron electronuserland/electron-builder:wine
    cd storyboarder
    npm install
    npm prune
    npm run dist:linux
    npm run dist:win

via https://github.com/electron-userland/electron-builder/wiki/Docker

See also: https://github.com/wonderunit/storyboarder/blob/master/DEVELOPERS.md#building-a-release