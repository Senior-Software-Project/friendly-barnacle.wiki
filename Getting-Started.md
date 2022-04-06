Back to [Contents Table](https://github.com/Senior-Software-Project/friendly-barnacle/wiki)

## Initial Setup
1. Download and install npm and node.js from the official (i) repository  or (ii) website:
   1. [node.js download with package managers](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions)
   1. [node.js download page](https://nodejs.org/en/download/)   
1. Install Expo:
   * `npm install -g expo-cli`   
1. Change directory to the project.
1. Install project environment:
   * `npm install`   
   * `npm install jest-sonar-reporter`
1. Verify installation by:
   * `npm run testFinal`   
   * `expo start -w`
       * If error triggers, then:
          * On Linux & MacOS: `export NODE_OPTIONS=--openssl-legacy-provider`
          * On Windows: `set NODE_OPTIONS=--openssl-legacy-provider`
1. Configure eslint:
   * `npm init @eslint/config`

## Addition Documentation
* [Expo CLI](https://docs.expo.dev/workflow/expo-cli/)
* [React](https://reactjs.org/docs/hello-world.html])
* [Contribution Guide](https://github.com/Senior-Software-Project/friendly-barnacle/wiki/Contribution-Guide)