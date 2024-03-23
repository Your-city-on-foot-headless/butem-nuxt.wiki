# A front part of Butem po mieście project, built on [Nuxt 3](https://nuxt.com/) with:
- [Nuxt UI](https://ui.nuxt.com/),
- [Nuxt Image](https://image.nuxt.com/),
- [Nuxt TailwindCSS](https://tailwindcss.nuxtjs.org/).

## Prerequisites
- min. Windows 10 with [WSL](https://learn.microsoft.com/pl-pl/windows/wsl/install),
- local environment (if you haven't already):
  - [VS Code](https://code.visualstudio.com/) with extensions (in your IDE go to Extensions tab and enable those plugins (links are just for exact plugin's name reference, it's recommended to install those plugins via VS Code Extensions tab)):  
    - [WSL](https://code.visualstudio.com/docs/remote/wsl-tutorial),  
    - [Remote SSH](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh),
  - [Git Bash](https://gitforwindows.org/)
- both projects ([butem-bedrock-wp](https://github.com/Your-city-on-foot-headless/butem-bedrock-wp) and [butem-nuxt](https://github.com/Your-city-on-foot-headless/butem-nuxt)) are in the same location ( __headless-nuxt-wp__ directory ) on Ubuntu:
  - go to Windows Explorer -> Ubuntu:  
  
    ![image](https://github.com/Your-city-on-foot-headless/butem-nuxt/assets/22479664/e1e6283e-6330-4114-9b8b-32ba5de566f9)  
  
  - create directories _projects/headless-nuxt-wp_ in _home/[your_user]_, ie.: `home/[your_user]/projects/headless-nuxt-wp`,
  - enter the `projects/headless-nuxt-wp` directory and from a context menu (right-click mouse button) choose _Git Bash Here_,
  - ensure that your current path starts with `://wsl.localhost/...` and ends with `.../headless-nuxt-wp`,
  - clone both repos (paste those exact commands in order to create the same directories):  
`git clone https://github.com/Your-city-on-foot-headless/butem-nuxt.git butem-nuxt`  
`git clone https://github.com/Your-city-on-foot-headless/butem-bedrock-wp.git butem-bedrock-wp`

## Setup
- open your VS Code, go to bottom left corner and enable WSL Remote, then open the *butem-nuxt* directory:  
![Recording 2024-03-23 at 13 25 04](https://github.com/Your-city-on-foot-headless/butem-nuxt/assets/22479664/91e2e2cc-9e5a-4e78-8dd1-30f5592c68ee)  

- open an integrated terminal in VS Code (marked beneath on a top right side), type in `git status` - you should see info that you are on branch *main*,  
- checkout to branch *dev*: `git checkout dev` - this is a branch for development, you should create all your working branches from this one,
- install [Node Version Manager](https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating) and [pnpm](https://pnpm.io/installation#using-npm):  
`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash` - after installation verify your version by `nvm -v`  
`npm install -g pnpm`

Install the dependencies:

```bash
pnpm install
```

**_Don't forget to adjust your .env file (use a template from .env.example from this repo and name it accordingly to files used in package.json commands)._**

## Development Server

Start the development server on `http://localhost:3000` (automatically opens a browser):

```bash
pnpm dev -o
```

## Staging

Build the application for stage environment:

```bash
pnpm run stage
```

## Production

Build the application for production:

```bash
pnpm run build
```

Locally preview production build:

```bash
# pnpm
pnpm run preview
```
