## Setup

First, clone or fork the repo and `cd` into it.

```bash
git clone https://github.com/itsamoreh/nextjs-headless-wordpress.git
cd nextjs-headless-wordpress
```

Next install Docker from [docs.docker.com/get-docker](https://docs.docker.com/get-docker/) and make sure Docker is running before you continue.

Set up the project with: `./wp-byob configure`. You'll be asked a few questions.

**Would you like to use this project's WordPress backend setup?**

Answer:

`y`: If you would like to use this project's WordPress backend setup using Docker.

`n`: If you want to use your own WordPress setup.

**What is your WordPress URL?**

This URL will be used to access WordPress. The default is http://localhost:8080 if you just press enter.

**What is your Next.js frontend URL?**

This URL will be used to access the Next.js frontend. The default is http://localhost:3000 if you just press enter.

**This is going to:**

- Create the `.env` file in the frontend directory.
- Setup the WordPress backend with all plugins via composer (if you chose to use this project's WordPress backend setup).
- Install npm packages for Next.js frontend and start the development server.

The **WordPress backend** will be available at [http://localhost:8080](http://localhost:8080) by default.
The **Next.js frontend** will be available on at [http://localhost:3000](http://localhost:3000) by default.

### After Setup

- Make sure to activate all plugins that were installed via composer by going to "WordPress Admin Panel > Plugins".
- Update the block registry by going to "WordPress Admin Panel > GraphQL Gutenberg".
- Update the permalink by going to "WordPress Admin Panel > Settings > Permalinks". Choose "Post name" under "Common Settings" and hit "Save".
- Set a Homepage and Posts page by going to "WordPress Admin Panel > Settings > Reading".
- See "Debugging" if you're having problems.

### During development

Useful commands (run these from the project root):

```bash
./wp-byob configure       # Run the configuration wizard to set up the backend, frontend and create an .env file.
./wp-byob start-all       # Create and start the WordPress docker environment and run the Next.js development server.
./wp-byob start-backend   # Start the WordPress docker environment.
./wp-byob start-frontend  # Run Next.js development server.
./wp-byob stop            # Stop the WordPress docker environment.
```