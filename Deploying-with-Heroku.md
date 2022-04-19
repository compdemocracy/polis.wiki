It is [now possible](https://github.com/compdemocracy/polis/pull/1301) to deploy to Heroku using the `heroku.yml` manifest at the root of this application.
This will create server and worker nodes based on the Docker infrastructure described in the README, and comes with a script for deploying compiled client assets to S3 for serving up via CDN.

You'll still need to:
* configure the applications environment variables
* set up the S3 CDN
* set up a Heroku PostgreSQL database, and run the migrations

But once you do, you'll have a fully scalable Polis deployment!

If you go this route, please feel free to document the process more extensively here.