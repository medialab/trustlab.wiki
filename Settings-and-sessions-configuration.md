# Synopsis

If you refer [oTree specific settings](http://otree.readthedocs.io/en/latest/settings.html), you'll get a explanation of how to set up experiments' sessions using [SESSION_CONFIG](http://otree.readthedocs.io/en/latest/settings.html#session-configs) dictionaries. 

Below is an explanation of the **Trustlab**'s specific settings.

# Technical breakdown

For modularity, Trustlab's sessions settings ship within [`trustlab_apps_config.py`](), that is imported at the end of the `setting.py` file.

### Session config
Here's an exemple `session_config`.

```python
{
    'name': 'trustlab_2016_A1_ko_prod',
    'display_name': 'TRUSTLAB | Sept 2016 | KO | path A1 | Payoff Group 2 (production)',
    'num_demo_participants': 126,
    'app_sequence': [
        'timer_start', 'introduction', 'trust', 'public_goods',
        'dictator', 'iat', 'survey_i18n', 'timer_stop',
        'redirect_speedsters', 'earnings', 'redirect_completes'
    ],
    'speedsters_threshold': 10 * 60,
    'treatment': 'A1',
    'payoff_group': 2,
    'quota_redirects': quota_redirects_ko,
}
```

Let's break it down.

- `name`, `display_name`, `num_demo_participants` are oTree specific. 

- `speedsters_threshold` is the number of minutes above (or equal to) which the user must complete the experiment. Below this threshold, she's marked as a speedster, and gets redirected out before calculating her payoff.

- The `treatment` key is used to specify which flavor (a.k.a "path") of the experiment the user will get. You'll find detailed, historical explanations of the code system used for treatment and its meaning in the pages for [IAT]() and [Trust game](). 
As a reminder, `treatment` may be **A1**, **A2**, **B1** or **B2** — **A**s paths will render Trust game (strategic method) for a "Player A" (send money), while **B**s paths will render Trust game (strategic method) for a "Player B" (send _back_ money). **1**s and **2**s determine which words sets will be used in IAT.

- `payoff_group` determine which sessions are used when calculating payoffs, like a filter. 
[Payoff calculation](https://github.com/medialab/trustlab/tree/master/earnings) first chooses randomly the game (either Trust, Public Good or Dictator) from which the user's gain will be derived in the _strategic method_. Once the game is chosen, if it applies, the calculator will choose from which type of player's actions (A or B) the payoff will come from. During these calculations, the possible participants of the _joint project_ are plucked among all players in all sessions of the same `payoff_group`. This ensures we can get data from several sessions, but not _all_ of them.

- `quota_redirects<_locale>` refers to dictionaries defined in the same file, storing URLs used in different redirection cases. 
  - `complete` is the final redirection, if everything went well; it is applied in app `redirect_completes`.
  - `quota_full` was used in v2.x.x and below, when Trustlab managed socio-demographic quotas on its own; **it's deprecated** and was applied by the **now deprecated app `quota`**.
  - `speedster` is the redirection possibly applied in the `redirect_speedsters` app, used in conjunction with apps `timer_start` and `timer_stop`. The former will start a timer on the user's current progression, the latter will end it and store its value as an oTree `session var`. And `redirect_speedsters` will use this value and compare with the `speedsters_threshold` to decide whether to redirect out or let the user pass through.
  - `screen`, so far, has been unused...