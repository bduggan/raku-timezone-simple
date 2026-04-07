[![Actions Status](https://github.com/bduggan/raku-timezone-simple/actions/workflows/linux.yml/badge.svg)](https://github.com/bduggan/raku-timezone-simple/actions/workflows/linux.yml)
[![Actions Status](https://github.com/bduggan/raku-timezone-simple/actions/workflows/macos.yml/badge.svg)](https://github.com/bduggan/raku-timezone-simple/actions/workflows/macos.yml)

NAME
====

Timezone::Simple - Simple timezone formatting using system zoneinfo

SYNOPSIS
========

```raku
use Timezone::Simple;

my $dt = DateTime.now;

# Format a DateTime in a timezone
say tz-fmt('America/New_York', $dt);               # 2024-01-15 07:00:00 EST
say tz-fmt('America/Chicago', $dt, fmt => 'time');  # 06:00:00 CST
say tz-fmt('Asia/Tokyo', $dt, fmt => 'date');       # 2024-01-15
say tz-fmt('Europe/London', $dt, fmt => 'iso');     # 2024-01-15T12:00:00+00:00

# Format a Date in a timezone (no time portion)
say tz-fmt('America/New_York', Date.today);         # 2024-01-15 EST

# Get a DateTime with the right offset set
my $ny = tz-set('America/New_York', DateTime.now);
say $ny.offset;  # -18000 (or -14400 during DST)

# Use .assuming to create timezone-specific helpers
my &et  = &tz-fmt.assuming('America/New_York');
my &ct  = &tz-fmt.assuming('America/Chicago');
my &pt  = &tz-fmt.assuming('America/Los_Angeles');

say et($dt);  # 2024-01-15 07:00:00 EST
say ct($dt);  # 2024-01-15 06:00:00 CST
say pt($dt);  # 2024-01-15 04:00:00 PST

my &ny-time = &tz-set.assuming('America/New_York');
say ny-time($dt).offset;  # -18000

# Get the local timezone name
say tz-local();  # America/New_York (from /etc/localtime or %ENV<TZ>)

# Use tz-local with other functions
say tz-fmt(tz-local(), $dt);

# Get the offset in seconds
say tz-offset('America/New_York');  # -18000 (or -14400 during DST)

# Get the abbreviation
say tz-abbr('America/New_York');    # EST (or EDT during DST)
```

DESCRIPTION
===========

Timezone::Simple provides simple functions for converting and formatting dates using timezone names from the system's `/usr/share/zoneinfo` database. It uses [Timezones::ZoneInfo](https://github.com/alabamenhu/TimezonesZoneInfo) to read timezone data, so all conversions are DST-aware and require no external processes.

Any Olson timezone identifier recognized by the system can be used, e.g. `America/New_York`, `Europe/London`, `Asia/Tokyo`, `Pacific/Honolulu`.

The timezone is always the first argument, which makes it easy to use Raku's `.assuming` method to create helpers for specific timezones.

EXPORTED FUNCTIONS
==================

tz-offset(Str $tz, DateTime :$at --> Int)
-----------------------------------------

Returns the UTC offset in seconds for the given timezone. The offset is calculated for the time given by `:$at` (default: now), so DST is handled correctly.

    say tz-offset('America/New_York', at => DateTime.new('2024-01-15T12:00:00Z'));
    # -18000

    say tz-offset('America/New_York', at => DateTime.new('2024-07-15T12:00:00Z'));
    # -14400

tz-set(Str $tz, DateTime $dt --> DateTime)
------------------------------------------

tz-set(Str $tz, Date $d --> DateTime)
-------------------------------------

Returns a DateTime with its offset set to the correct offset for the given timezone. When a Date is passed, it is treated as midnight UTC.

    my $ny = tz-set('America/New_York', DateTime.now);
    say $ny.offset;  # -18000 (or -14400 during DST)

    my &ny-time = &tz-set.assuming('America/New_York');
    say ny-time(DateTime.now).offset;

tz-fmt(Str $tz, DateTime $dt, Str :$fmt --> Str)
------------------------------------------------

tz-fmt(Str $tz, Date $d, Str :$fmt --> Str)
-------------------------------------------

Formats a DateTime or Date in the given timezone. When a Date is passed, it is treated as midnight UTC and the output omits the time portion. The `:$fmt` parameter controls the output format:

  * `nice` (default) — `2024-01-15 07:00:00 EST`

  * `time` — `07:00:00 EST`

  * `date` — `2024-01-15`

  * `iso` — `2024-01-15T07:00:00-05:00`

Use `.assuming` to create timezone-specific formatters:

    my &et = &tz-fmt.assuming('America/New_York');
    say et(DateTime.now);

tz-local(--> Str)
-----------------

Returns the local timezone name as an Olson identifier (e.g. `America/New_York`). Checks these sources in order:

  * `%ENV<TZ>` — if set, used directly

  * `/etc/timezone` — plain text file (Debian/Ubuntu)

  * `/etc/localtime` — symlink into zoneinfo (macOS, systemd Linux)

    say tz-local();                    # America/New_York
    say tz-fmt(tz-local(), $dt);       # format in local timezone

tz-abbr(Str $tz, DateTime :$at --> Str)
---------------------------------------

Returns the timezone abbreviation (e.g. EST, EDT, PST, JST) for the given timezone at the specified time.

    say tz-abbr('America/New_York', at => DateTime.new('2024-01-15T12:00:00Z'));
    # EST

AUTHOR
======

Brian Duggan

