Converted to Markdown (https://word2md.com) from Sven's docx file (14 April 2020), and subsequently cleaned up and updated.

# ArachisPheno Developer Notes

Sven Redsun  
svengato [at] svengato [dot] com

These notes should help you customize an ArachisPheno fork for another genus or species, like MedicPheno.

### Customization

Customization involves changing species information, institutional links, and configuration settings. These are about evenly divided between python and HTML files.

Since commit #20be020..., many of the changes required for customization can be made in the application settings file, `xxxpheno/xxxpheno/settings/defaults.py`. However, you will still need to edit some files by hand.

APP_PREFIX = 'Arachis'  
What comes before 'Pheno' in the application name, used for ...

APP_NAME = APP_PREFIX + 'Pheno'  
APP_NAME_LOWER = APP_NAME.lower()

APP_SPECIES = 'peanut'

APP_BACKGROUND_IMAGE = APP_NAME_LOWER + '_background.jpg'  
APP_CSS_FILENAME = APP_NAME_LOWER + '.css'

APP_TITLE_BACKGROUND_COLOR = '#4D0D00'  
APP_TITLE_WIDTH = '275px'  
APP_TITLE_ICON = 'peanutbase_logo.png'  
APP_TITLE_ICON_WIDTH = 49  
APP_TITLE_ICON_HEIGHT = 42

APP_TWITTER_FEED = 'https://twitter.com/peanutbaseorg'  
APP_TWITTER_TEXT = 'Tweets by PeanutBase'  

APP_CORRELATION_PHENOTYPE_IDS = '2,3,5,7,11,13,17,19,23,29'  
Used for phenotype correlation examples. I think there is a limit of ten. Use less if your data contain less than ten phenotypes.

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
