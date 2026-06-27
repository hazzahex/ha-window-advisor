# Template editor tests

Validate the maths and the decision logic before trusting the blueprint, using
**Developer Tools → Template**. Each snippet is self-contained — paste it, change
the numbers, and check the result against the expected value.

## 1. Dew point (Magnus formula)

```jinja
{% macro dewpoint(t, rh) %}
{%- set g = log(rh / 100) + (17.62 * t) / (243.12 + t) -%}
{{ (243.12 * g / (17.62 - g)) | round(2) }}
{%- endmacro %}

25 °C / 50% -> {{ dewpoint(25, 50) }}   (expect ~13.85)
30 °C / 70% -> {{ dewpoint(30, 70) }}   (expect ~23.93)
20 °C / 40% -> {{ dewpoint(20, 40) }}   (expect ~5.98)
```

If those three match, the dew-point maths in the blueprint is correct.

## 2. Decision logic (one room, hardcoded readings)

Change the six numbers at the top to simulate any situation.

```jinja
{# --- simulated readings (Celsius) --- #}
{% set tin = 26 %}{% set rhin = 60 %}
{% set tout = 23 %}{% set rhout = 50 %}
{% set win_open = none %}            {# true / false / none #}

{# --- tuning (same defaults as the blueprint) --- #}
{% set max_t = 24 %}{% set ceil = 16 %}
{% set temp_db = 1.5 %}{% set dew_db = 1.0 %}

{% macro dp(t, rh) %}{% set g = log(rh/100) + (17.62*t)/(243.12+t) %}{{ (243.12*g/(17.62-g)) | round(2) }}{% endmacro %}
{% set td_in = dp(tin, rhin) | float %}
{% set td_out = dp(tout, rhout) | float %}
{% set temp_delta = tin - tout %}
{% set dew_delta = td_in - td_out %}
{% set at_target = (tin <= max_t) and (td_in <= ceil) %}
{% set outside_better = temp_delta >= temp_db and dew_delta >= dew_db %}

indoor dew point  : {{ td_in }}
outdoor dew point : {{ td_out }}
temp delta        : {{ temp_delta }}   (>0 = outside cooler)
dew delta         : {{ dew_delta }}    (>0 = outside drier)
at target         : {{ at_target }}

recommendation -> 
{%- if at_target %} {{ 'close' if win_open == true else 'hold' }}
{%- elif outside_better %} {{ 'hold' if win_open == true else 'open' }}
{%- elif (temp_delta <= 0 or dew_delta <= 0) and win_open == true %} close
{%- else %} hold {%- endif %}
```

### Cases worth checking

| tin/rhin | tout/rhout | window | expect | why |
|---|---|---|---|---|
| 26/60 | 23/50 | none | **open** | cooler & drier outside, room above 24 |
| 26/60 | 23/85 | none | **hold** | cooler but more humid — would add mugginess |
| 23/50 | 18/45 | none | **hold** | room already at/below target |
| 23/50 | 18/45 | true | **close** | comfortable and a window is still open |
| 26/60 | 27/70 | true | **close** | outside warmer & wetter, window open |
| 26/60 | 25.5/55 | none | **hold** | inside the 1.5° dead-band — not worth it yet |
