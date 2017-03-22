# Table of contents

- [Synopsis](#synopsis)
- [Things to watch out for](#things-to-watch-out-for)
- [Step-by-step deployment on Heroku](#step-by-step-deployment-on-heroku)
- [Working with a panelist, and starting a field experiment](#working-with-a-panelist-and-starting-a-field-experiment)

# Synopsis

Trustlab has traditionally been deployed on [Heroku](https://www.heroku.com) server instances. This section explains the procedure and provides the "folk knowledge" gathered over the course of the first successful deployments.

# Things to watch out for

- **DO NOT, EVER, USE OTREE'S ADMIN PANEL _DATA_, _PAYMENTS_ AND _MONITOR_ ON A PRODUCTION SERVER!!**

Because of the unusual amount of data processed by our field experiments, these pages, while trying to fetch them for display, will stale and crash the server. *You'll need to restart all dynos to free the memory*.
Also, you basically never need to use them.

# Step-by-step deployment on Heroku

- Create a branch on the repository, dedicated to deploying for a production server. Typically, we would call it `deploy-<language-iso-code>-prod`. For instance, `deploy-fr-prod` for French.

- Download and install the [Heroku Toolbelt (CLI)](https://devcenter.heroku.com/articles/heroku-cli) if you haven't yet.

- Create an [app](https://dashboard.heroku.com/new) on Heroku. Call it `trustlab-<country-iso-code>`. For instance `trustlab-fr` for France, `trustlab-si` for Slovenia...

- On the following screen, choose "Github" as a "Deployment Method", then choose the relevant repository to connect this app to for deployment.

- You may now choose to set up automatic deployment: using a webhook, whenever you will push changes on the dedicated deployment branch you created earlier, the server itself will update.

- Now scroll up the page and click on the *Settings* tab to display the settings page. Click on "Reveal Config Vars" and enter the following environment variables:
  - `OTREE_SECRET_KEY` (mash your keyboard)
  - `OTREE_ADMIN_PASSWORD` (use a strong password)
  - `OTREE_PRODUCTION` (set this to `true`)
  - `OTREE_AUTH_LEVEL` (set this to `study`)
  - `OTREE_LANGUAGE_CODE` (set to ISO code matching your locale)

- Click on the *Resources* tab and install the following add-ons with given config:
  - Heroku Postgres - "Standard 2" (mandatory database server, stores the experiment's data)
  - Heroku Redis - "Free" (mandatory value-store database used for oTree's internals)
  - Papertrail - "Fixa" (optional GUI for better readability of logs)

- Push the code to the server, either via the webhooks you've configured earlier, or manually, from the *Deploy* tab.

- Back to your computer, on your command line, as soon as the application is deployed (you can see the build status in the *Activity* tab of your Heroku dashboard), run the following command:
  - `heroku run otree resetdb --app <your-app-name>`

- Confirm your command when prompted for it and wait for the database to be filled.

- Back to the Heroku dashboard, on the *Resources* tab, change the type of `dynos`. A working combination has been switching from `hobby` to `professional` dynos, with a single instance of `2x web dynos` of these types.

- Now you can visit your app's admin panel (`https://<you-app-name>.herokuapp.com/accounts/login/`), login, and start working.


# Working with a panelist, and starting a field experiment

You will typically work with a panelist, whose job is to send your links to the relevant population. Here's a step-by-step breakdown of what you have to do to get started.

- In the [`trustlab_apps_config.py`](https://github.com/medialab/trustlab/blob/master/trustlab_apps_config.py) file, add one or several `rooms`, so that they'll appear on the oTree admin panel, on the *Rooms* tab.

- Create each rooms, then create the relevant `sessions` to them:
  - You want to use a `session` where the session config stipulates it belongs to `payoff_group` number 2 (it's usually written as a reminder on the `session`'s title).
  - Ensure you have a create a number of links twice as large as what the panelist asked for.

You can now send to your panelist the URL of the `rooms` you've created.

Sometimes, the panelist will tell you some links for a given room have depleted.
Oftentimes when you edit parts of the code-base that affect a session in a room, you may see the updates won't reflect when you push your code. It is known to occur when you change the content of the IAT, or edit the session config dictionaries in the configuration file. 

When any of this happens, you need to:

- go to your `rooms` pages, "close the room", effectively detaching the `session` from the `room`;
- then create a new `session` in this `room`;
- **update the dataclips** with the IDs of the new `sessions` in DB, if you use them for fetching filtered results, as explained [here](https://github.com/medialab/trustlab/wiki/Miscellaneous-ORM-and-SQL-scripts).