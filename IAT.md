# Table of contents
- [Synopsis](#synopsis)
- [Technical breakdown](#technical-breakdown)
- [Internationalization](#internationalization)
- [FAQ](#faq)

# Synopsis
The `iat` application is an instance of the [Implicit Association test](https://implicit.harvard.edu/implicit/education.html). In Trustlab, it runs as part of a wider experiment, that comes in four (previously, eight) "treatments".

Throughout the platform (in IAT models, in the configuration files...), those treatments are named in the following fashion: **A1a**, **A1b**, **A2a**, **A2b**... The meaning of the naming is as follow:

- First character (**A**1a — either **A** or **B**) sets the player's role in the Trust Game (with strategic method).

- Following number (A**1**a — either **1** or **2**) determines the set of words used in IAT.

- Last character (A1**a** — either **a** or **b**) used to determine a way of shuffling the IAT trials. **It is now deprecated** and the code base will be (or already is) updated accordingly.

> ### Why is the last character deprecated?
>
> Because Trustlab's IAT started with a weighted way to shuffle/configure trials, but it is now random and done on the fly. > This means whatever the order given as parameter to IAT.js, you'll get a randomization of the displayed result.

# Technical breakdown

### Working with oTree

IAT.js is basically a single-page app solely responsible for the entire UX of the test. It is invoked at `iat/static/js/iat.js` from `iat/templates/iat/IAT.html`.

In **`models.py`**, within the `before_session_starts` method of the `Subsession` class, you create a `treatments` dictionary. Its first keys should be any of the possible values for the `treatment` key, found in your **session configuration** dict (see `settings.py` and `trustlab_apps_config.py`). 

The rest of the `before_session_starts` method sets data in `self.session.vars` dict, matching this configuration. It uses the information it obtained to load the appropriate JSON file found in `iat/static/`. It makes data available in the `Group` model and in `view.py`. 

The `Group` acknowledges this as treatment data with its relevant method. 

The `Player` class bears three `TextField`s: `meta`, `successes` and `failures`. They will hold, in order, meta data generated for the current user's run on IAT, the proper answers on the test and its matching data, and the failed answers.

In **`view.py`**, the JSON `data`, `order` and current `lang`uage (using 2-characters locale code) is passed as a set of variables for IAT's templates. Other variables include the player's ID, its participant code and participant label. They are used when compiling results from the IAT test.

In **`IAT.html`** we make this data available to feed in the `IAT` JavaScript function invocation. Notice it is a **promise**, that will resolve into a `results` object, containing members `meta`, `successes`, `failures`. All of which are CSV-formatted strings matching the way the expected final results should be displayed. Notice also how the resolution of the promise takes care of filling in and submitting the form to save the results in the database, and move on.

### Mobile version

IAT is a responsive web app. On a mobile device, two wide buttons labeled "LEFT" and "RIGHT" should appear within thumbs reach of the screen. It also implements `touch` to mitigate possible latencies on `click` events.

### Randomization

IAT.js randomizes two things:

- **The "siding" of the control words for trials** (i.e. you will start with "Trustworthy or Media" VS "Untrustworthy", followed by "Trustworthy" VS "Untrustworthy or Media"... and the next time you play, it might be the opposite — starting with "Trustworthy" VS "Untrustworthy or Media" followed by "Trustworthy or Media" VS "Untrustworthy"). 

- **The order of the trials in each set**. In a data json file (`iat_1.json` for instance), it loads up the content of the `trials.<character>.displayed` array. It shuffles the array before unloading its content as a user's test by `shift`ing the array members. It implies that redundant entries in the array **will be shown several times**, and it is an intended way to weight the experiment behavior.

IAT.js ensures in the process that:

- **You get logical pairs of trials sets**, following one after the other (i.e. if you encounter "Trustworthy or Media" VS "Untrustworthy" it _will_ be followed by its opposite, "Trustworthy" VS "Untrustworthy or Media", not by another one).
- **You always get "message screens" and test trials in order** ("Trustworthy VS Untrustworthy", "Component VS Incompetent", "Honest VS Dihonest") at the very beginning of the series of related tests. This means you'll always start the IAT with a bi-words screen (e.g. "Trustworthy VS Untrustworthy"), then have randomized series built with those words, then another bi-words, etc...

### Storing and restoring data to the analysts

Storing results from IAT is one of the main caveat, as the result sets have always been to large to handle by oTree. An IAT "data" file being too big to download via the oTree admin panel is a classic issue. To circumvent this, we have come with the _hackish_ solution of crafting a custom SQL command to pluck the fields we needed. Since Trustlab historically used [Heroku](https://heroku.com), we were able to make use of their [dataclips](https://devcenter.heroku.com/articles/dataclips) for somewhat greater ease of use. 

The main reason the files were too large is because of the ill-advised way of storing it in the earlier version (big serialized JSON within a `JSONField`). Yet there is no guarantee this will be resolved in the new version, v2.x.x and below (data split into three `TextField`s relevant to their —shorter— content). There are just too many panelists involved generating _a lot_ of data.

We usually run a few queries via the Django ORM in `otree shell` before translating the results in a raw SQL query. This is an up-to-date version (as of v3.0.0) of the command. 

Run the following within your production environment to get the said-SQL.

```python
# Import relevant models.
from iat import models as IatModels
from otree.models import Session

# Set the "payoff group" we are interested in.
# A payoff group is a simple way to discriminate, within SESSION_CONFIGS dicts
# of experiments listed in `setting.py` and `truslab_apps_config.py`,
# which sessions should be matched together when we are calculating payoffs.
# See the "Session Configuration" page in the wiki for more details.
payoff_group = 2   # Change to whatever you used

# Get the ID of sessions within this payoff group.
sessions_ids = [
  s.id for s in Session.objects.all()
  if s.config['payoff_group'] == payoff_group
]

# Get a list IAT players for those sessions.
players = list(IatModels.Player.objects.filter(session__id__in=sessions_ids))

# Return the SQL query used to generate set of data 
# matching the one we would get from oTree admin panel.
IatModels.Player.objects.filter(
    session__id__in=sessions_ids
).select_related(
    'participant'
).values(
    'participant__id_in_session', 
    'participant__code', 
    'participant__label', 
    'participant___is_bot', 
    'participant___index_in_pages', 
    'participant___max_page_index', 
    'participant___current_app_name', 
    'participant___round_number', 
    'participant___current_page_name', 
    'participant__ip_address', 
    'participant__time_started', 
    'participant__exclude_from_data_analysis', 
    'participant__visited', 
    'participant__mturk_worker_id', 
    'participant__mturk_assignment_id', 
    'id_in_group',
    # 'iat_results'   # In Trustlab v2.x.x and below
    'iat_meta',       # From Trustlab v3.0.0 onwards
    'iat_successes',  # From Trustlab v3.0.0 onwards
    'iat_errors'      # From Trustlab v3.0.0 onwards
).query.__str__()     # Remove 'query.' to get the full-length textual result...
```

You will obtain an SQL command close to the following:

```sql
'SELECT "otree_participant"."id_in_session", "otree_participant"."code", "otree_participant"."label", "otree_participant"."_is_bot", "otree_participant"."_index_in_pages", "otree_participant"."_max_page_index", "otree_participant"."_current_app_name", "otree_participant"."_round_number", "otree_participant"."_current_page_name", "otree_participant"."ip_address", "otree_participant"."time_started", "otree_participant"."exclude_from_data_analysis", "otree_participant"."visited", "otree_participant"."mturk_worker_id", "otree_participant"."mturk_assignment_id", "iat_player"."id_in_group", "iat_player"."iat_meta", "iat_player"."iat_successes", "iat_player"."iat_failures" FROM "iat_player" INNER JOIN "otree_participant" ON ( "iat_player"."participant_id" = "otree_participant"."id" ) WHERE "iat_player"."session_id" IN (1, 2, 3, 4)'
```

Once you get the data, you turn it into a CSV file (Heroku's dataclips do it automatically). You then parse the CSV file using one of the available tools.

**In Trustlab v2.x.x and below**, use the Python-based, CLI script `old_iat_exporter.py` [(available in the repo)](https://github.com/medialab/trustlab/blob/master/_bin/old_iat_exporter.py). Either run the following command:

```bash
otree iatexport <csv_input_file>
```

Or use manually it with **Python 3 only** (to avoid encoding issues) as follow:

```bash
python3 ./iat_exporter.py my_iat_results.csv
```

The folder named [`exports_iat`](https://github.com/medialab/trustlab/tree/master/exports_iat) will receive three CSV files as expected by the analysts ('meta', 'results', 'errors').

**From Trustlab v3.0.0 onwards**, launch the desktop application matching your platform (Mac, Windows, Linux), located in `_bin/iat_exporter/dist/`. Follow the instructions it gives you, then download one by one the sequences of three files it will generate.

> There was an in-between attempt at [another desktop application](https://github.com/medialab/iat-data-exporter) that automate all of this for the analyst (downloading the CSV directly from Heroku, processing it, zipping and handing over the results. **It is deprecated**. From version 2 to 3, changes were made directly on the IAT application, so that the results to process would require an app, way simpler, located in this [repo](https://github.com/medialab/trustlab/tree/master/_bin/iat_exporter). The continuing improvement on this issues with IAT aims at reducing maintenance and server cost.

The README file in the application directory should explain how to start developing on it.

# Internationalization

Another caveat of this IAT implementation that deserve a refactoring in the future is internationalization (a.k.a. **i18n**). It is mainly due to the usage of JavaScript and JSON files fixtures.
Several existing solutions have been considered; some baked into [Django](https://docs.djangoproject.com/fr/1.10/topics/i18n/translation/), some [independent](http://docs.translatehouse.org/projects/translate-toolkit/en/latest/commands/json2po.html), but none of them have provided the panacea we were looking for. 

We ended up with a _hackish_ solution in order to deploy in time.

The template `iat/templates/iat/TranslationWords.html` solely exists for this purpose. It's a "_Rosetta Stone_" for translating the IAT. All translatable content used within the IAT single-page app lies in it. 
If your examine it closely, you'll notice the first four lines are the instructions used within the message screens.
Below them, you'll find neatly ordered rows of trial words (separated by dash lines — very convenient when dealing with a language you can't decipher).

To add a new language, open up the JSON files, and in the `pauses.message` and `trials.<character>.displayed.left`/`trials.<character>.displayed.right`/`trials.<character>.displayed.showing` members, add new keys named after the locale, filled with the relevant translations.

# FAQ

### IAT screen is empty, expect for the background color. Console logs error "cannot read property length of undefined". 
If Trustlab is in production environment, try regenerating static files using `otree exportstatic` and refresh the page.