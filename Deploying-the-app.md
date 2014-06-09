### Web server installation

This app can be deployed on a web server using the same way than every other Django application. The [official documentation](https://docs.djangoproject.com/en/dev/howto/deployment/wsgi/) is a good starting point.

Some specific steps are listed here:
* Be sure you have installed `git`, [songbook-core](https://github.com/patacrep/songbook-core), a song [database](https://github.com/patacrep/songbook-data), TeXLive and Lilypond on your server.
* Set the `SONGS_LIBRARY_DIR = '/PATH/TO/THE/MAIN/SONGS/REPOSITORY/` value in the `local_settings.py` file.
* Set the database connection informations in `local_settings.py`

As for a development installation, you can now initialise the database
* `python manage.py syncdb --migrate`, and answer 'no' to the super-user creation. Once the table has been installed, run `python manage.py createsuperuser` to create the first super-user.
* import the songs from the repository to the database with: ` python manage.py importsongs`

### Background workers

You should find a way to launch the PDF generation process in the background. The [songbook_bg_tasks_worker](https://github.com/patacrep/songbook-web/blob/master/scripts/songbook_bg_tasks_worker.sh) script can be used for this purpose.

### Specific issues

On __CentOS 6.5__ , some packages are too old. You should install them directly.
* TeXLive should be [installed](http://www.tug.org/texlive/acquire-netinstall.html) with the more recent version, or you can manually add the missing packages
* Ghostscipt (GPL Ghostscript 8.70) is [too old](https://github.com/patacrep/songbook-core/issues/38) to build lilypond music sheets. You have to install Ghostscript 9.x