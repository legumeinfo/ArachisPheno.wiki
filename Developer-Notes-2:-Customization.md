# ArachisPheno Developer Notes

### Customization

Customization (for example, to fork ArachisPheno for another species like MedicPheno) involves changing species information, institutional links, and configuration settings. These are about evenly divided between python and HTML files.

Since commit #20be020..., many of the changes required for customization can be made in the application settings file, `xxxpheno/xxxpheno/settings/defaults.py`

To search for _text_ within all files in _root_directory_,

`grep -rl root_directory -e text`

This returns a list of file names whose contents include _text_. You can use this to track down all instances of terms like _Arachis_.

To see exactly what we did to convert AraPheno to ArachisPheno, consult the [commit history](https://github.com/legumeinfo/ArachisPheno/commits/master).

1. Species information

xxxpheno/phenotypedb/fixtures/species.json

Your species go(es) here. NCBI ids are available from [https://www.ncbi.nlm.nih.gov/taxonomy](https://www.ncbi.nlm.nih.gov/taxonomy).

xxxpheno/phenotypedb/fixtures/accessions.json

Your accessions go here. If their id/name format is different from &quot;PI nnnnnn&quot;, you must also modify ACCESSION\_ID\_REGEX in xxxpheno/xxxpheno/urls.py (line 30) to make your URLs accept them.

2. Institutional links

Some of the original AraPheno HTML code was commented out instead of removed, so if you want to restore any of their design elements, it may be as easy as uncommenting and then substituting your own text and images.

Image files live in static/img, CSS files in static/css, etc.

3. Network and system configuration

Docker settings live in the home directory (ArachisPheno).

The ArachisPheno settings files live in xxxpheno/xxxpheno/settings.

xxxpheno/xxxpheno/settings/private\_settings.py

_BASE_URL_ is your application's URL. For ArachisPheno we hid it here so that unauthorized peanut phenotype enthusiasts could not discover it even if they stumble onto the repository.

**Future tasks**

1. Requiring more work

Private studies. I started working on this but did not get very far, see these modified files:

xxxpheno/phenotypedb/forms\_private\_data.py  
xxxpheno/phenotypedb/models\_private\_data.py  
xxxpheno/phenotypedb/views\_private\_data.py  
html/home/upload\_private\_data.html

which are in progress, not in the repository.

Redirect to pages other than the home page after login, if specified.

How to Cite ArachisPheno FAQ: currently hidden. Requires citation(s) and screen captures.

Configure DataCite or its PubMed equivalent, perhaps after we have something to cite.

Replace the SQLite database with another kind, like PostgreSQL? We have seen two issues with SQLite,

a. &quot;Too many SQL variables&quot; error in phenotype values.

b. In xxxpheno/phenotypedb/views.py, lines 76-94, there should be a one-liner for tabulating accessions by country instead of by phenotype values (or replicates), but SQLite does not support it.

Allow categorical and binary (boolean) phenotype values in addition to numeric ones.

2. Cosmetic enhancements

Tick labels with fewer significant figures for histogram bin boundaries.

Restore the Download Database and Take a Tour features. Note: to create the database archive so users can download it,

cd ~/ArachisPheno  
source env/bin/activate  
(env) cd xxxpheno  
(env) python manage.py generate\_database\_dump  
(env) deactivate

This generates the database dump at ~/ArachisPheno/static/database.zip.

Clean up ungrammatical Home page text (currently hidden for insertion in PeanutBase iframe).
