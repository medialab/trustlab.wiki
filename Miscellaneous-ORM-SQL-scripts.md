# Table of contents
- [Synopsis](#synopsis)
- [Scripts](#scripts)
  - [Preliminary](https://github.com/medialab/trustlab/wiki/Miscellaneous-ORM-SQL-scripts#preliminary-import-to-discriminate-payoff_groups)
  - [All completes from `redirect_speedsters` app](https://github.com/medialab/trustlab/wiki/Miscellaneous-ORM-SQL-scripts#return-all-completes-from-redirect_speedsters)
  - [All completes from  `redirect_completes` app](https://github.com/medialab/trustlab/wiki/Miscellaneous-ORM-SQL-scripts#return-all-completes-from-redirect_completes)
  - [All completes from  `timer_start` app](https://github.com/medialab/trustlab/wiki/Miscellaneous-ORM-SQL-scripts#return-all-completes-from-timer_start)
  - [All completes from  `timer_stop` app](https://github.com/medialab/trustlab/wiki/Miscellaneous-ORM-SQL-scripts#return-all-completes-from-timer_stop)
  - [All completes from  `dictator` app](https://github.com/medialab/trustlab/wiki/Miscellaneous-ORM-SQL-scripts#return-all-completes-from-dictator)
  - [All completes from  `earnings` app](https://github.com/medialab/trustlab/wiki/Miscellaneous-ORM-SQL-scripts#return-all-completes-from-earnings)
  - [All completes from  `iat` app](https://github.com/medialab/trustlab/wiki/Miscellaneous-ORM-SQL-scripts#return-all-completes-from-iat)
  - [All completes from  `public_goods` app](https://github.com/medialab/trustlab/wiki/Miscellaneous-ORM-SQL-scripts#return-all-completes-from-public-goods)

# Synopsis
It is possible to get thorough data sets in the form of CSV files in the oTree admin panel. Although powerful, this feature is sometimes too coarse-grained. During our experiments, we often wanted to obtain finer-grained data sets.
Instead of altering a fork of `otree-core`, we ended up crafting ad-hoc solutions on the Python shell, and using the associated SQL queries to forge our own bespoke data sets.

Transposed into Heroku Dataclips, these scripts returned the same type of CSV file you could expect from oTree, with the missing details.

In the following scripts, **duplicates** are based on redundant values for the `participant_label` field, **incompletes** are any participants that have not reached the `redirect_completes` app, and **speedsters** are any participants among the **incompletes**, that are currently on the `redirect_speedsters` app. 

# Scripts

### Preliminary import to discriminate `payoff_group`s
Before anything else, do this (don't forget to edit the value to the relevant [`payoff_group`](https://github.com/medialab/trustlab/wiki/Settings-and-sessions-configuration#technical-breakdown)!):
```python
from otree.models import Session

sessions_ids = [
  s.id for s in Session.objects.all()
  if s.config['payoff_group'] == 2
]

last_app = 'redirect_completes'
speedsters_app = 'redirect_speedsters'
```

### Return all _completes_ from `redirect_speedsters`
Django ORM:
```python
from redirect_speedsters import models as RedirectSpeedstersModels

try:
    RedirectSpeedstersModels.Player.objects.filter(
        session__id__in=sessions_ids,
        participant___current_app_name=last_app
    ).select_related(
        'participant', 'group', 'subsession', 'session'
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
        'id_in_group', 'payoff',
        'group__id_in_subsession',
        'subsession__round_number',
        'session__code',
        'session__label',
        'session__experimenter_name',
        'session__time_scheduled',
        'session__time_started',
        'session__mturk_HITId',
        'session__mturk_HITGroupId',
        'session__comment',
        'session__is_demo'
    )
except Exception as e:
    print(e)
```

SQL (don't forget to adapt values for `"session_id"`!):
```SQL
SELECT "otree_participant"."id_in_session",
       "otree_participant"."code",
       "otree_participant"."label",
       "otree_participant"."_is_bot",
       "otree_participant"."_index_in_pages",
       "otree_participant"."_max_page_index",
       "otree_participant"."_current_app_name",
       "otree_participant"."_round_number",
       "otree_participant"."_current_page_name",
       "otree_participant"."ip_address",
       "otree_participant"."time_started",
       "otree_participant"."exclude_from_data_analysis",
       "otree_participant"."visited",
       "otree_participant"."mturk_worker_id",
       "otree_participant"."mturk_assignment_id",
       "redirect_speedsters_player"."id_in_group",
       "redirect_speedsters_player"."payoff",
       "redirect_speedsters_group"."id_in_subsession",
       "redirect_speedsters_subsession"."round_number",
       "otree_session"."code",
       "otree_session"."label",
       "otree_session"."experimenter_name",
       "otree_session"."time_scheduled",
       "otree_session"."time_started",
       "otree_session"."mturk_HITId",
       "otree_session"."mturk_HITGroupId",
       "otree_session"."comment",
       "otree_session"."is_demo"
FROM "redirect_speedsters_player"
INNER JOIN "otree_session" ON ("redirect_speedsters_player"."session_id" = "otree_session"."id")
INNER JOIN "otree_participant" ON ("redirect_speedsters_player"."participant_id" = "otree_participant"."id")
LEFT OUTER JOIN "redirect_speedsters_group" ON ("redirect_speedsters_player"."group_id" = "redirect_speedsters_group"."id")
INNER JOIN "redirect_speedsters_subsession" ON ("redirect_speedsters_player"."subsession_id" = "redirect_speedsters_subsession"."id")
WHERE ("redirect_speedsters_player"."session_id" IN (1, 2, 4, 5, 6)
       AND "otree_participant"."_current_app_name" = redirect_completes)
```

### Return all _completes_ from `redirect_completes`

Django ORM:
```python
from redirect_completes import models as RedirectCompletesModels

try:
    RedirectCompletesModels.Player.objects.filter(
        session__id__in=sessions_ids,
        participant___current_app_name=last_app
    ).select_related(
        'participant', 'group', 'subsession', 'session'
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
        'id_in_group', 'payoff',
        'group__id_in_subsession',
        'subsession__round_number',
        'session__code',
        'session__label',
        'session__experimenter_name',
        'session__time_scheduled',
        'session__time_started',
        'session__mturk_HITId',
        'session__mturk_HITGroupId',
        'session__comment',
        'session__is_demo'
    )
except Exception as e:
    print(e)
```

SQL (don't forget to adapt values for `"session_id"`!):
```SQL
SELECT "otree_participant"."id_in_session",
       "otree_participant"."code",
       "otree_participant"."label",
       "otree_participant"."_is_bot",
       "otree_participant"."_index_in_pages",
       "otree_participant"."_max_page_index",
       "otree_participant"."_current_app_name",
       "otree_participant"."_round_number",
       "otree_participant"."_current_page_name",
       "otree_participant"."ip_address",
       "otree_participant"."time_started",
       "otree_participant"."exclude_from_data_analysis",
       "otree_participant"."visited",
       "otree_participant"."mturk_worker_id",
       "otree_participant"."mturk_assignment_id",
       "redirect_completes_player"."id_in_group",
       "redirect_completes_player"."payoff",
       "redirect_completes_group"."id_in_subsession",
       "redirect_completes_subsession"."round_number",
       "otree_session"."code",
       "otree_session"."label",
       "otree_session"."experimenter_name",
       "otree_session"."time_scheduled",
       "otree_session"."time_started",
       "otree_session"."mturk_HITId",
       "otree_session"."mturk_HITGroupId",
       "otree_session"."comment",
       "otree_session"."is_demo"
FROM "redirect_completes_player"
INNER JOIN "otree_session" ON ("redirect_completes_player"."session_id" = "otree_session"."id")
INNER JOIN "otree_participant" ON ("redirect_completes_player"."participant_id" = "otree_participant"."id")
LEFT OUTER JOIN "redirect_completes_group" ON ("redirect_completes_player"."group_id" = "redirect_completes_group"."id")
INNER JOIN "redirect_completes_subsession" ON ("redirect_completes_player"."subsession_id" = "redirect_completes_subsession"."id")
WHERE ("redirect_completes_player"."session_id" IN (1, 2, 4, 5, 6)
       AND "otree_participant"."_current_app_name" = redirect_completes)
```

### Return all _completes_ from `timer_start`

Django ORM:
```python
from timer_start import models as TimerStartModels

try:
    TimerStartModels.Player.objects.filter(
        session__id__in=sessions_ids,
        participant___current_app_name=last_app
    ).select_related(
        'participant', 'group', 'subsession', 'session'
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
        'id_in_group', 'epoch', 'payoff',
        'group__id_in_subsession',
        'subsession__round_number',
        'session__code',
        'session__label',
        'session__experimenter_name',
        'session__time_scheduled',
        'session__time_started',
        'session__mturk_HITId',
        'session__mturk_HITGroupId',
        'session__comment',
        'session__is_demo'
    )
except Exception as e:
    print(e)
```

SQL (don't forget to adapt values for `"session_id"`!):
```SQL
SELECT "otree_participant"."id_in_session",
       "otree_participant"."code",
       "otree_participant"."label",
       "otree_participant"."_is_bot",
       "otree_participant"."_index_in_pages",
       "otree_participant"."_max_page_index",
       "otree_participant"."_current_app_name",
       "otree_participant"."_round_number",
       "otree_participant"."_current_page_name",
       "otree_participant"."ip_address",
       "otree_participant"."time_started",
       "otree_participant"."exclude_from_data_analysis",
       "otree_participant"."visited",
       "otree_participant"."mturk_worker_id",
       "otree_participant"."mturk_assignment_id",
       "timer_start_player"."id_in_group",
       "timer_start_player"."epoch",
       "timer_start_player"."payoff",
       "timer_start_group"."id_in_subsession",
       "timer_start_subsession"."round_number",
       "otree_session"."code",
       "otree_session"."label",
       "otree_session"."experimenter_name",
       "otree_session"."time_scheduled",
       "otree_session"."time_started",
       "otree_session"."mturk_HITId",
       "otree_session"."mturk_HITGroupId",
       "otree_session"."comment",
       "otree_session"."is_demo"
FROM "timer_start_player"
INNER JOIN "otree_session" ON ("timer_start_player"."session_id" = "otree_session"."id")
INNER JOIN "otree_participant" ON ("timer_start_player"."participant_id" = "otree_participant"."id")
LEFT OUTER JOIN "timer_start_group" ON ("timer_start_player"."group_id" = "timer_start_group"."id")
INNER JOIN "timer_start_subsession" ON ("timer_start_player"."subsession_id" = "timer_start_subsession"."id")
WHERE ("timer_start_player"."session_id" IN (1, 2, 4, 5, 6)
       AND "otree_participant"."_current_app_name" = redirect_completes)
```

### Return all _completes_ from `timer_stop`

Django ORM:
```python
from timer_stop import models as TimerStopModels

try:
    TimerStopModels.Player.objects.filter(
        session__id__in=sessions_ids,
        participant___current_app_name=last_app
    ).select_related(
        'participant', 'group', 'subsession', 'session'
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
        'id_in_group', 'epoch', 
        'global_time_in_seconds', 'payoff',
        'group__id_in_subsession',
        'subsession__round_number',
        'session__code',
        'session__label',
        'session__experimenter_name',
        'session__time_scheduled',
        'session__time_started',
        'session__mturk_HITId',
        'session__mturk_HITGroupId',
        'session__comment',
        'session__is_demo'
    )
except Exception as e:
    print(e)
```

SQL (don't forget to adapt values for `"session_id"`!):
```SQL
SELECT "otree_participant"."id_in_session",
       "otree_participant"."code",
       "otree_participant"."label",
       "otree_participant"."_is_bot",
       "otree_participant"."_index_in_pages",
       "otree_participant"."_max_page_index",
       "otree_participant"."_current_app_name",
       "otree_participant"."_round_number",
       "otree_participant"."_current_page_name",
       "otree_participant"."ip_address",
       "otree_participant"."time_started",
       "otree_participant"."exclude_from_data_analysis",
       "otree_participant"."visited",
       "otree_participant"."mturk_worker_id",
       "otree_participant"."mturk_assignment_id",
       "timer_stop_player"."id_in_group",
       "timer_stop_player"."epoch",
       "timer_stop_player"."global_time_in_seconds",
       "timer_stop_player"."payoff",
       "timer_stop_group"."id_in_subsession",
       "timer_stop_subsession"."round_number",
       "otree_session"."code",
       "otree_session"."label",
       "otree_session"."experimenter_name",
       "otree_session"."time_scheduled",
       "otree_session"."time_started",
       "otree_session"."mturk_HITId",
       "otree_session"."mturk_HITGroupId",
       "otree_session"."comment",
       "otree_session"."is_demo"
FROM "timer_stop_player"
INNER JOIN "otree_session" ON ("timer_stop_player"."session_id" = "otree_session"."id")
INNER JOIN "otree_participant" ON ("timer_stop_player"."participant_id" = "otree_participant"."id")
LEFT OUTER JOIN "timer_stop_group" ON ("timer_stop_player"."group_id" = "timer_stop_group"."id")
INNER JOIN "timer_stop_subsession" ON ("timer_stop_player"."subsession_id" = "timer_stop_subsession"."id")
WHERE ("timer_stop_player"."session_id" IN (1, 2, 4, 5, 6)
       AND "otree_participant"."_current_app_name" = redirect_completes)
```

### Return all _completes_ from `dictator`

Django ORM:
```python
from dictator import models as DictatorModels

try:
    DictatorModels.Player.objects.filter(
        session__id__in=sessions_ids,
        participant___current_app_name=last_app
    ).select_related(
        'participant', 'group', 'subsession', 'session'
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
        'id_in_group', 'given',
        'training_participant1_payoff',
        'training_participant2_payoff',
        'payoff', 'group__id_in_subsession',
        'subsession__round_number',
        'session__code',
        'session__label',
        'session__experimenter_name',
        'session__time_scheduled',
        'session__time_started',
        'session__mturk_HITId',
        'session__mturk_HITGroupId',
        'session__comment',
        'session__is_demo'
    )
except Exception as e:
    print(e)
```

SQL (don't forget to adapt values for `"session_id"`!):
```SQL
SELECT "otree_participant"."id_in_session",
       "otree_participant"."code",
       "otree_participant"."label",
       "otree_participant"."_is_bot",
       "otree_participant"."_index_in_pages",
       "otree_participant"."_max_page_index",
       "otree_participant"."_current_app_name",
       "otree_participant"."_round_number",
       "otree_participant"."_current_page_name",
       "otree_participant"."ip_address",
       "otree_participant"."time_started",
       "otree_participant"."exclude_from_data_analysis",
       "otree_participant"."visited",
       "otree_participant"."mturk_worker_id",
       "otree_participant"."mturk_assignment_id",
       "dictator_player"."id_in_group",
       "dictator_player"."given",
       "dictator_player"."training_participant1_payoff",
       "dictator_player"."training_participant2_payoff",
       "dictator_player"."payoff",
       "dictator_group"."id_in_subsession",
       "dictator_subsession"."round_number",
       "otree_session"."code",
       "otree_session"."label",
       "otree_session"."experimenter_name",
       "otree_session"."time_scheduled",
       "otree_session"."time_started",
       "otree_session"."mturk_HITId",
       "otree_session"."mturk_HITGroupId",
       "otree_session"."comment",
       "otree_session"."is_demo"
FROM "dictator_player"
INNER JOIN "otree_session" ON ("dictator_player"."session_id" = "otree_session"."id")
INNER JOIN "otree_participant" ON ("dictator_player"."participant_id" = "otree_participant"."id")
LEFT OUTER JOIN "dictator_group" ON ("dictator_player"."group_id" = "dictator_group"."id")
INNER JOIN "dictator_subsession" ON ("dictator_player"."subsession_id" = "dictator_subsession"."id")
WHERE ("dictator_player"."session_id" IN (1, 2, 4, 5, 6)
       AND "otree_participant"."_current_app_name" = redirect_completes)
```

### Return all _completes_ from `earnings`

Django ORM:
```python
from earnings import models as EarningsModels

try:
    EarningsModels.Player.objects.filter(
        session__id__in=sessions_ids,
        participant___current_app_name=last_app
    ).select_related(
        'participant', 'group', 'subsession', 'session'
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
        'id_in_group', 'donation',
        'calculation_from_game', 
        'calculation_from_role',
        'calculation_from_matched_player_id',
        'trust_game_player_a_transfer',
        'trust_game_player_b_transfer',
        'pg_joint_sum',
        'pg_player_a_transfer',
        'pg_player_b_transfer',
        'pg_player_c_transfer',
        'pg_player_d_transfer',
        'dictator_player_a_transfer',
        'dictator_player_a_remaining',
        'dictator_base_money', 'payoff',
        'group__id_in_subsession',
        'subsession__round_number',
        'session__code',
        'session__label',
        'session__experimenter_name',
        'session__time_scheduled',
        'session__time_started',
        'session__mturk_HITId',
        'session__mturk_HITGroupId',
        'session__comment',
        'session__is_demo'
    )
except Exception as e:
    print(e)
```

SQL (don't forget to adapt values for `"session_id"`!):
```SQL
SELECT "otree_participant"."id_in_session",
       "otree_participant"."code",
       "otree_participant"."label",
       "otree_participant"."_is_bot",
       "otree_participant"."_index_in_pages",
       "otree_participant"."_max_page_index",
       "otree_participant"."_current_app_name",
       "otree_participant"."_round_number",
       "otree_participant"."_current_page_name",
       "otree_participant"."ip_address",
       "otree_participant"."time_started",
       "otree_participant"."exclude_from_data_analysis",
       "otree_participant"."visited",
       "otree_participant"."mturk_worker_id",
       "otree_participant"."mturk_assignment_id",
       "earnings_player"."id_in_group",
       "earnings_player"."donation",
       "earnings_player"."calculation_from_game",
       "earnings_player"."calculation_from_role",
       "earnings_player"."calculation_from_matched_player_id",
       "earnings_player"."trust_game_player_a_transfer",
       "earnings_player"."trust_game_player_b_transfer",
       "earnings_player"."pg_joint_sum",
       "earnings_player"."pg_player_a_transfer",
       "earnings_player"."pg_player_b_transfer",
       "earnings_player"."pg_player_c_transfer",
       "earnings_player"."pg_player_d_transfer",
       "earnings_player"."dictator_player_a_transfer",
       "earnings_player"."dictator_player_a_remaining",
       "earnings_player"."dictator_base_money",
       "earnings_player"."payoff",
       "earnings_group"."id_in_subsession",
       "earnings_subsession"."round_number",
       "otree_session"."code",
       "otree_session"."label",
       "otree_session"."experimenter_name",
       "otree_session"."time_scheduled",
       "otree_session"."time_started",
       "otree_session"."mturk_HITId",
       "otree_session"."mturk_HITGroupId",
       "otree_session"."comment",
       "otree_session"."is_demo"
FROM "earnings_player"
INNER JOIN "otree_session" ON ("earnings_player"."session_id" = "otree_session"."id")
INNER JOIN "otree_participant" ON ("earnings_player"."participant_id" = "otree_participant"."id")
LEFT OUTER JOIN "earnings_group" ON ("earnings_player"."group_id" = "earnings_group"."id")
INNER JOIN "earnings_subsession" ON ("earnings_player"."subsession_id" = "earnings_subsession"."id")
WHERE ("earnings_player"."session_id" IN (1, 2, 4, 5, 6)
       AND "otree_participant"."_current_app_name" = redirect_completes)
```

### Return all _completes_ from `iat`

Django ORM:
```python
from iat import models as IatModels

try:
    IatModels.Player.objects.filter(
        session__id__in=sessions_ids,
        participant___current_app_name=last_app
    ).select_related(
        'participant', 'group', 'subsession', 'session'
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
        'id_in_group', 'iat_successes',  
        'iat_failures', 'iat_meta', 'payoff',
        'group__id_in_subsession',
        'subsession__round_number',
        'session__code',
        'session__label',
        'session__experimenter_name',
        'session__time_scheduled',
        'session__time_started',
        'session__mturk_HITId',
        'session__mturk_HITGroupId',
        'session__comment',
        'session__is_demo'
    )
except Exception as e:
    print(e)
```

SQL (don't forget to adapt values for `"session_id"`!):
```SQL
SELECT "otree_participant"."id_in_session",
       "otree_participant"."code",
       "otree_participant"."label",
       "otree_participant"."_is_bot",
       "otree_participant"."_index_in_pages",
       "otree_participant"."_max_page_index",
       "otree_participant"."_current_app_name",
       "otree_participant"."_round_number",
       "otree_participant"."_current_page_name",
       "otree_participant"."ip_address",
       "otree_participant"."time_started",
       "otree_participant"."exclude_from_data_analysis",
       "otree_participant"."visited",
       "otree_participant"."mturk_worker_id",
       "otree_participant"."mturk_assignment_id",
       "iat_player"."id_in_group",
       "iat_player"."iat_successes",
       "iat_player"."iat_failures",
       "iat_player"."iat_meta",
       "iat_player"."payoff",
       "iat_group"."id_in_subsession",
       "iat_subsession"."round_number",
       "otree_session"."code",
       "otree_session"."label",
       "otree_session"."experimenter_name",
       "otree_session"."time_scheduled",
       "otree_session"."time_started",
       "otree_session"."mturk_HITId",
       "otree_session"."mturk_HITGroupId",
       "otree_session"."comment",
       "otree_session"."is_demo"
FROM "iat_player"
INNER JOIN "otree_session" ON ("iat_player"."session_id" = "otree_session"."id")
INNER JOIN "otree_participant" ON ("iat_player"."participant_id" = "otree_participant"."id")
LEFT OUTER JOIN "iat_group" ON ("iat_player"."group_id" = "iat_group"."id")
INNER JOIN "iat_subsession" ON ("iat_player"."subsession_id" = "iat_subsession"."id")
WHERE ("iat_player"."session_id" IN (1, 2, 3, 4, 5, 6)
       AND "otree_participant"."_current_app_name" = redirect_completes)
```

### Return all _completes_ from `public_goods`

Django ORM:
```python
from public_goods import models as PublicGoodsModels

try:
    PublicGoodsModels.Player.objects.filter(
        session__id__in=sessions_ids,
        participant___current_app_name=last_app
    ).select_related(
        'participant', 'group', 'subsession', 'session'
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
        'id_in_group', 'contribution',
        'contribution_back_0',
        'contribution_back_1',
        'contribution_back_2',
        'contribution_back_3',
        'contribution_back_4',
        'contribution_back_5',
        'contribution_back_6',
        'contribution_back_7',
        'contribution_back_8',
        'contribution_back_9',
        'contribution_back_10',
        'group__id_in_subsession',
        'subsession__round_number',
        'session__code',
        'session__label',
        'session__experimenter_name',
        'session__time_scheduled',
        'session__time_started',
        'session__mturk_HITId',
        'session__mturk_HITGroupId',
        'session__comment',
        'session__is_demo'
    )
except Exception as e:
    print(e)
```

SQL (don't forget to adapt values for `"session_id"`!):
```SQL
SELECT "otree_participant"."id_in_session",
       "otree_participant"."code",
       "otree_participant"."label",
       "otree_participant"."_is_bot",
       "otree_participant"."_index_in_pages",
       "otree_participant"."_max_page_index",
       "otree_participant"."_current_app_name",
       "otree_participant"."_round_number",
       "otree_participant"."_current_page_name",
       "otree_participant"."ip_address",
       "otree_participant"."time_started",
       "otree_participant"."exclude_from_data_analysis",
       "otree_participant"."visited",
       "otree_participant"."mturk_worker_id",
       "otree_participant"."mturk_assignment_id",
       "public_goods_player"."id_in_group",
       "public_goods_player"."contribution",
       "public_goods_player"."contribution_back_0",
       "public_goods_player"."contribution_back_1",
       "public_goods_player"."contribution_back_2",
       "public_goods_player"."contribution_back_3",
       "public_goods_player"."contribution_back_4",
       "public_goods_player"."contribution_back_5",
       "public_goods_player"."contribution_back_6",
       "public_goods_player"."contribution_back_7",
       "public_goods_player"."contribution_back_8",
       "public_goods_player"."contribution_back_9",
       "public_goods_player"."contribution_back_10",
       "public_goods_group"."id_in_subsession",
       "public_goods_subsession"."round_number",
       "otree_session"."code",
       "otree_session"."label",
       "otree_session"."experimenter_name",
       "otree_session"."time_scheduled",
       "otree_session"."time_started",
       "otree_session"."mturk_HITId",
       "otree_session"."mturk_HITGroupId",
       "otree_session"."comment",
       "otree_session"."is_demo"
FROM "public_goods_player"
INNER JOIN "otree_participant" ON ("public_goods_player"."participant_id" = "otree_participant"."id")
INNER JOIN "otree_session" ON ("public_goods_player"."session_id" = "otree_session"."id")
LEFT OUTER JOIN "public_goods_group" ON ("public_goods_player"."group_id" = "public_goods_group"."id")
INNER JOIN "public_goods_subsession" ON ("public_goods_player"."subsession_id" = "public_goods_subsession"."id")
WHERE ("otree_participant"."_current_app_name" = redirect_completes
       AND "public_goods_player"."session_id" IN (1, 2, 4, 5, 6))
```

### Return all _completes_ from `survey_i18n`

Django ORM:
```python

```

SQL (don't forget to adapt values for `"session_id"`!):
```SQL

```

### Return all _completes_ from `trust`

Django ORM:
```python

```

SQL (don't forget to adapt values for `"session_id"`!):
```SQL

```