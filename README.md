my-otr
======

The missing command-line tool for otr.datenkeller.net and onlinetvrecorder.com:
search with better filters than the website, download, and decode -- all of it
scriptable, e.g. to fetch the new episodes of your shows every night.

- `search`: the best file of each recording, filtered by channel, day, weekday,
  start time and duration.
- `get`: downloads the names `search` printed, skips a recording already here in
  an equal or better quality, and decodes what it fetched.
- Decodes both of OTR's formats itself: `.otr2` (since 2026) and `.otrkey`
  (before). The decoded file keeps OTR's name with its container's extension
  (`..._TVOON_DE.HQ.mp4`), is checked against the checksum OTR sends, and stays
  byte for byte the recording: my-otr adds no watermark.
- Programmed recordings: `rec add` a show (every day it is on) or a one-off (a
  date, a range), and `refresh` fetches the new ones into each one's folder --
  nightly, as a LaunchDaemon on macOS (`--install`).

Written from OTR's own CLI decoder (which states no licence, so none of its code
is in here): `my-otr update-check <ZIP>` lists what a new release of it changed
in the protocol.


Dependencies
------------

- Python 3.9 or newer
- [cryptography](https://pypi.org/project/cryptography/) -- for decoding only:
  my-otr installs it itself the first time it decodes, into its own environment
  `~/.python.venv/my-otr`
- [aria2c](https://aria2.github.io/) for the downloads


Install
-------

- put `my-otr` somewhere in your PATH
- `my-otr --create-config ~/.my-otr.conf`, then enter your credentials for
  https://otr.datenkeller.net and https://www.onlinetvrecorder.com in it
- `my-otr --run-tests` to see it work here


Programmed recordings
---------------------

`my-otr rec` shows them, numbered in their file's order; `rec add`, `rec set`
and `rec rm` change them (`record` is the same command as `rec`):

    $ my-otr rec
    1  series/bares/    'bares fuer rares' @zdf '>8d' @15:05
    2  series/heute/    'heute show' @zdf '>7d' --max 2
    3  /Volumes/films/  'tatort' @ard @2026-11-03 @20:15 --max 1

    my-otr rec add 'series/quiz/' 'das quiz' @ard '>8d' '>19h'          # every day it is on
    my-otr rec add '/Volumes/films/' 'tatort' @ard @2026-11-03 @20:15   # one evening
    my-otr rec set 2 series/heute/ 'heute show' @zdf '>7d' --max 1      # the whole line anew
    my-otr rec rm 3                                                     # the ones after it move up

- `rec add <FOLDER> <TITLE> [<FILTER>..] [--max <N>]` takes the same words as
  `search`, shows what the search finds now, and adds one `record` line to
  `RECORDINGS_FILE` (default `~/.my-otr.recordings`; an editor is as good -- the
  file explains itself). FOLDER is absolute, or below `LIBRARY_DIR`. A search
  that fails changes nothing. `rec set <n> ...` does the same in the place of
  recording `<n>`. `set` and `rm` show the line that was there, and leave every
  other line, your comments too, as it is.
- The lines are a file of their own, not part of the config: a site's config is
  often root's, while `rec add` runs as you and must be able to write them.
- `my-otr refresh` searches each recording and gets the new ones into its
  folder (`--dry-run`: search only; `refresh <TEXT>`: only the lines holding
  it). Each search and get runs as a child with its own timeout
  (`SEARCH_TIMEOUT`, `GET_TIMEOUT`): a hung one is killed with all it started.
  One failing never stops the others; the run fails at the end and, when
  nobody watches, mails through `FAIL_MAIL_CMD`, with the last 40 lines the
  run and its commands printed (its stderr's file, else the `LOGFILE`). When
  every search fails, it says so: one cause for all, likely -- the network, a
  firewall prompt nobody answered, or my-otr itself.
- Before a download, refresh looks for the recording in the whole library
  (`LIBRARY_DIR`, and every absolute record folder): any file whose name
  carries OTR's `_YY.MM.DD_HH-MM_<channel>_<minutes>_TVOON_DE` -- the part a
  renamed file keeps -- is that recording, wherever it was moved. And what
  refresh fetched is noted in `<RECORDINGS_FILE>.fetched`, one name a line,
  so one deleted after watching is not fetched again either. A recurring
  line can therefore search a week back (`'>8d'`): a file OTR offers late,
  or a night that failed, is still caught.
- `refresh --since <DATE>` takes DATE as every line's from-date, for that run
  only: a catch-up after a long gap (`--dry-run` first shows what it would
  fetch).
- `refresh --background` starts the same refresh detached -- in a session of
  its own, so neither a Ctrl-C nor the end of the caller's terminal stops it
  -- and returns once it runs. A catch-up takes hours (`SLEEP_SECONDS`
  between two searches, then the downloads): launch it, then look. What it
  prints goes to `my-otr.background.log` beside the LOGFILE.
- `my-otr status` shows the last refresh, the nightly one too: running (at
  which recording, doing what, what failed so far), done (its rc, its error,
  each failure), or STOPPED -- killed before it finished. Every refresh keeps
  this in `<RECORDINGS_FILE>.status`, rewritten at each step.
- A one-off more than `PAST_AFTER_DAYS` (7) after its last day is outdated: no
  longer searched, and named in each run -- "please check/remove". Only
  `rec rm` removes a line.
- `RUN_AFTER_REFRESH`: a command (or commands joined by `&&`) run after
  `refresh` when at least one new recording was fetched. Its failure fails the
  run and is named with its exit code, never counted as a failed recording.
- Bare `my-otr` shows the state: the recordings, the nightly job, the last run.
- `my-otr --install` (root) writes the LaunchDaemon: daily at `RUN_AT` as
  `RUN_AS`, or through `FDA_LAUNCHER` -- a launcher that runs my-otr with Full
  Disk Access and drops to its own user. Its stdout and stderr go to
  `LAUNCHD_LOG`; it gets `LAUNCHD_PATH` (launchd's own PATH would find neither
  Homebrew's Python nor aria2c). A `RUN_AT` between 02:00 and 02:59 is refused:
  launchd fires those twice on the night the clocks go back. The job is
  `my-otr -Q refresh --cpu-budget`: it first becomes `MY_LOAD run --cores 0
  --priority 9 "my-otr refresh" -- my-otr ...` (the same process, so the
  launcher keeps it), waiting only while my-load's CPU budget is overrun or a
  run of priority 9+ is ahead; when `MY_LOAD budget` does not answer, it
  starts at once with a WARNING. `MY_LOAD=""` writes the job without it.
- Little Snitch (macOS) holds a new program's connection until someone at the
  screen answers it -- and nobody is there for the job. So `--install` first
  shows the rules the job needs and writes the missing ones with
  `LITTLE_SNITCH` (`my-little-snitch`; `""` writes none), each owned by
  `RUN_AS`: any program via the job's Python (`RUN_AS`'s venv) to
  `datenkeller.net` and `onlinetvrecorder.com` on tcp 443, and any program via
  `OTR_DL_CMD` to any host -- the mirrors vary -- on tcp 443 and 80. "Any
  program via", because Little Snitch names what sits at the top of the
  process tree: my-otr, or the launcher in front of it. A rule for one script,
  another Python version, owner or port does not count. Bare `my-otr` says
  whether they are all in place. A new Python minor version is another
  program: `--install` again writes its rules.


Usage
-----

    usage: my-otr [OPTIONS] <COMMAND> [<ARGS>]

    Search otr.datenkeller.net, download with aria2c, and decode OTR's .otr2 and
    .otrkey files. Results go to stdout; everything else to stderr and the LOGFILE.

    COMMANDS
      search <TITLE..> [<FILTER>..]   the best file of each recording, oldest
                                      first, one name per line. FILTERs ('@' ones
                                      may repeat; quote those with < and >):
          @<channel>                    on this channel (as otr.datenkeller.net names it)
          '>2026-01-31' '<2026-03-01'   on or after / on or before the day
          '>1d' '>7d'                   since one / seven days ago (a recurring record line)
          @2026-02-14                   on the day
          @20h @20:15                   starting at
          '>20h' '<22:30'               starting from / until -- '>22h' '<02h'
                                        spans midnight
          @Mon .. @Sun                  on the weekday
          @45 '>90' '<30'               lasting exactly / at least / at most N minutes
      get                             download the names (or URLs) on stdin into
                                      the current folder -- not one whose copy
                                      here is as good -- then decode every complete
                                      .otr2 / .otrkey in it
      dl                              get without the decode: download only
      decode <FILE>.. [<DIR>]         decode into DIR (else DEFAULT_DECODE_OUTP_DIR);
                                      FILE '-': the names on stdin
      login                           log in to otr.datenkeller.net (get does)

    PROGRAMMED RECORDINGS -- RECORDINGS_FILE, one `record` line each
      rec                             the recordings programmed (not OTR's: search
                                      finds those), numbered in the file's order; an
                                      outdated one is marked. `record` is the same
                                      command, in every form
      rec add <FOLDER> <TITLE> [<FILTER>..] [--max <N>]
                                      program a recording: FOLDER absolute, or below
                                      LIBRARY_DIR; TITLE and FILTERs as for search
                                      ('>8d' recurring, @DATE or a range one-off);
                                      --max: at most N new ones a refresh. Shows what
                                      the search finds now, then adds the line
      rec set <n> <FOLDER> <TITLE> [<FILTER>..] [--max <N>]
                                      the same, in the place of recording <n>
      rec rm <n>                      remove recording <n>: the ones after it move up
                                      by one. set and rm show the line that was there
      refresh [<TEXT>..] [--since <DATE>] [--dry-run] [--background] [--cpu-budget]
                                      each recording: search, then get the new ones
                                      into its folder -- new: no file anywhere below
                                      LIBRARY_DIR carries OTR's slot (date, time,
                                      channel, length -- kept by a renamed file),
                                      and not in <RECORDINGS_FILE>.fetched, the
                                      names refresh fetched (a deleted one too);
                                      TEXT: only lines holding one; --since: DATE as
                                      every line's from-date, this run only (a line
                                      with its own @DATE keeps it); --dry-run: search
                                      only. One failing never stops the others. A
                                      one-off PAST_AFTER_DAYS after its last day is
                                      outdated: not searched, named. --background:
                                      start it detached and return -- its output
                                      goes to my-otr.background.log beside the
                                      LOGFILE; `status` follows it. --cpu-budget:
                                      wait in MY_LOAD's CPU budget first (`my-load
                                      run --cores 0 --priority 9`), as the nightly
                                      job does; when its `budget` does not answer,
                                      start at once with a WARNING
      status                          the last refresh (the nightly one too):
                                      running -- at which recording, doing what,
                                      what failed so far -- done with its rc and
                                      failures, or killed before it finished
      (bare)                          a short usage line and the state
      update-check <ZIP>              what a new release of OTR's decoder changed in
                                      the protocol my-otr speaks

      Decoding removes the source once the result is complete and -- where OTR
      sends one -- matches its checksum. The quality taken: HQ, then the small
      ones, then HD (HD first with OTR_QUALITY_CAP="HD"). A file in a quality
      my-otr does not know yet is skipped, with a WARNING naming it.

    OPTIONS
      -Q, --quiet              nothing on the terminal but results and errors
      -V, --verbose            also each request, and each skip with its reason
      -D, --debug              also the diagnostics (~~~); implies -V
      -F, --force              log in, download and decode again what is here
      -l, --log / -L, --no-log   keep the LOGFILE record / keep none
      --log-file <FILE>        record into FILE (implies -l)
      --config <FILE>          read FILE instead of searching for one
      --create-config [<FILE>] the default config, to stdout or into a new FILE
      --install / --uninstall  the nightly refresh as a LaunchDaemon (root): RUN_AS,
                               RUN_AT, LAUNCHD_LABEL, LAUNCHD_LOG, LAUNCHD_PATH,
                               FDA_LAUNCHER (a launcher that runs my-otr); first it
                               writes the Little Snitch rules the job needs and lacks
                               (LITTLE_SNITCH) -- bare my-otr shows if any is missing
      --test-mail              one mail through FAIL_MAIL_CMD, the failure mail's path
      --run-tests [<FILTER>]   the built-in tests (TAP) -- all, or those whose name holds FILTER
                               -- in $TESTS_JOBS parallel blocks, else one per core
      --run-tests --list | --titles <FILE>
                               the run list, one `<title> TAB <function>` a line / exactly
                               the tests whose titles FILE lists, one a line
      --version                the exact build
      -h, --help               this

      Tab completes commands, options, and a recording's number and folder in zsh:
      each run keeps ~/.zsh/completions/_my-otr up to date and, once, adds that folder
      to ~/.zshrc. It asks `my-otr diag complete -- <WORDS..>`.

    CONFIG  KEY="value" lines, read and never run -- the first found of
      $MY_OTR_CONFIG, --config <FILE>, $CONFIG_SEARCH_DIR/my-otr.conf,
      then $CONFIG_SEARCH_DIR/my-otr, ~/.my-otr.conf,
      /etc/my-otr.conf, /usr/local/etc/my-otr.conf
      A <FILE>.GLOBAL beside it is read first, the file itself on top -- in
      $CONFIG_SEARCH_DIR, the one linked into a global/ tree first, whichever
      name it has. /LINKS/default/site.conf, when there, is read first: the
      site's CONFIG_SEARCH_DIR, and LOG_BASE_DIR, under which LOGFILE's default
      lies (/var/log without the file). There but unreadable: an error.

    EXAMPLES
      my-otr search "bares fuer rares" @zdf '>2026-02-28' @15:05
      my-otr search "bares fuer rares" | my-otr get
      my-otr rec add '/Volumes/films/' 'tatort' @ard @2026-11-03 @20:15 --max 1
