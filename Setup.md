# Prerequisites
* Install nodejs (v22.x.x LTS is recommended) from the [official site](https://nodejs.org/en/download). Pick the method suitable for your operating system and machine setup.
* npm will also be installed together with the nodejs if you use the official download method.
* [Docker](https://www.docker.com/products/docker-desktop/) (for local development). For Windows, it is better to use [Docker with WSL](https://docs.docker.com/desktop/features/wsl/).
* [VS Code](https://code.visualstudio.com/) or better yet, use [Webstorm](https://www.jetbrains.com/webstorm/) (it's free now!)

# Local Setup
1. Clone the project from [bossbuwi/finapp](https://github.com/bossbuwi/finapp)
2. Open a terminal on the project's root directory and execute command `npm install` to download the project's dependencies.
3. Ensure that Docker is open and running. Then execute command `npx supabase start` to build Supabase's local environment. This will pull lots of images so make sure you have a stable internet connection and excess hard drive storage. After pulling the images, this automatically starts the Supabase servers on the local environment and apply the migration data from the project's supabase directory.
4. Check the terminal where you ran the command. There should be lots of texts and some big blocks of text shown. Find a block titled `Development tools`. The url labeled `Studio` is the url of your local supabase dashboard. It is usually `http://127.0.0.1:54323/`
5. Then, find a block titled `APIs`. Take note of the one labeled `Project URL`. It shall be used later.
6. Then, find a block titled `Authentication Keys`. Take note of the one labeled `Publishable`. It shall be used later.
7. Open the project on an IDE of your choice. I recommend either VS Code or Webstorm. Then go to `src/environments` directory. Duplicate the `environment.example.ts` file and rename the resulting duplicate as `environment.ts`
8. On the `environment.ts` file, put the value of the `Project URL` from step 5 in the `supabaseUrl` field.
9. On the `environment.ts` file, put the value of the `Publishable` from step 6 in the `supabaseKey` field.
10. Start the Angular project by executing command `ng serve` or by starting the Angular CLI server config (if using Webstorm).
11. Profit!

Next: [User Creation](https://github.com/bossbuwi/finapp/wiki/User-Creation)
