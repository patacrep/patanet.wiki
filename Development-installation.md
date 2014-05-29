Be sure you have Python 2.7 and pip installed. Then run `pip install -r Requirements.txt`. Allow external package installation if needed.

Download and install the [compilation engine](http://github.com/patacrep/songbook-core/) and its dependencies: pdflatex (the TeXLive or MikTeX versions should be better), [lilypond](http://www.lilypond.org/) and [plasTex](http://sourceforge.net/projects/plastex/files/).

## Setup

1. Make a copy of `Songbook_web/local_settings.sample.py` to `Songbook_web/local_settings.py`.
2. This software use a song repository to build songbooks. You may find one [here](http://github.com/patacrep/songbook-data/). Set the `SONGS_LIBRARY_DIR` value in `local_settings.py` to point to this repository: 
```Python
SONGS_LIBRARY_DIR = '/PATH/TO/THE/MAIN/SONGS/REPOSITORY/
```
3. Initialise the DB with: `./manage.py syncdb --migrate`, and answer 'no' to the super-user creation. Once the table has been installed, run `./manage.py createsuperuser` to create the first super-user.
4. You can now import then the songs from the repository to the database with: `./manage.py importsongs`

You may also want to set up the site name/domain from the administration zone.

## How to run

You need to start two processes :

1. The main development web server with the `./manage.py runserver`. You can then open your browser to the `localhost:8000` page.
2. The background songbook compiler with `./manage.py process_tasks`
