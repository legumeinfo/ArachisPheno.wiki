Converted to Markdown (https://word2md.com) from Sven's docx file (14 April 2020), and subsequently cleaned up and updated.

# ArachisPheno Developer Notes

Sven Redsun  
svengato [at] svengato [dot] com

These notes should help you customize an ArachisPheno fork for another genus or species, like MedicPheno.

## Customization

Customization involves changing species information, institutional links, and configuration settings. These are about evenly divided between python and HTML files. To see exactly what we did to convert AraPheno to ArachisPheno, consult the [commit history](https://github.com/legumeinfo/ArachisPheno/commits/master).

Since [this commit](https://github.com/legumeinfo/ArachisPheno/commit/20be0200a52389eda27f3c1f2a6bb35d41bb1621), many of the changes required for customization can be made in the application settings file, `xxxpheno/xxxpheno/settings/defaults.py`. However, you will still need to edit some files by hand:

`README.md`  
Arbitrarily customizable.

`html/home/about.html`  
Add desired people and institutions.

`html/home/home.html`  
Change the Feedback link. ArachisPheno uses the PeanutBase contact form but you could use the built-in feedback page, BASE_URL/feedback

`html/home/links.html`  
Add desired links.

`docker-compose.yml`  
Just ALLOWED_HOSTS. To do: it may be possible to use the value defined in the application settings.

`arachispheno_maint.html`  
File name, e-mail address and application name.  
Note that it is not currently used. To do eventually: display it when the application is down.

`static/css/arachispheno.css`  
File name and (optionally) contents (HTML style definitions).

`static/img/arachispheno_background.jpg`  
File name and background image. AraPheno used five different background images suitable for different pages, but in ArachisPheno we simplified it to this one.

`static/img/<other images>`  
Your institutional logos and citation examples go here.

`xxxpheno/xxxpheno/settings/defaults.py`  
Most application settings go here.

&emsp;APP_PREFIX  
&emsp;What comes before 'Pheno' in the application name (example: Arachis).

&emsp;APP_NAME, APP_NAME_LOWER  
&emsp;The application name (example: ArachisPheno) and its lower case equivalent (arachispheno).  

&emsp;APP_SPECIES  
&emsp;The species of interest (example: peanut).

&emsp;APP_BACKGROUND_IMAGE, APP_CSS_FILENAME  
&emsp;The background image and CSS file names.

&emsp;APP_TITLE_BACKGROUND_COLOR, APP_TITLE_WIDTH, APP_TITLE_ICON, APP_TITLE_ICON_WIDTH, APP_TITLE_ICON_HEIGHT  
&emsp;Settings for the application title bar, which appears at the top of the page.

&emsp;APP_TWITTER_FEED, APP_TWITTER_TEXT  
&emsp;Twitter feed settings. If your organization does not tweet, you should comment out the Twitter section of the home pages (`html/home/home.html` and `home_rnaseq.html`).

&emsp;APP_CORRELATION_PHENOTYPE_IDS  
&emsp;Used for phenotype correlation examples. I think there is a limit of ten, so use less if your data contain less than ten phenotypes.

&emsp;EMAIL_HOST, EMAIL_PORT, EMAIL_ADDRESS  
&emsp;For sending e-mail to users, such as reporting their study submission status.

&emsp;ALLOWED_HOSTS  
&emsp;Your host name goes here.

&emsp;DATACITE_PREFIX  
&emsp;To do - see issue [#13](https://github.com/legumeinfo/ArachisPheno/issues/13).

`xxxpheno/xxxpheno/settings/private_settings.py`  
Private settings that should not be exposed in the GitHub repository. To do: merge into the default settings?  

&emsp;BASE_URL  
&emsp;Your application's base URL.

&emsp;REQUIRE_USER_AUTHENTICATION  
&emsp;Whether to require user authentication.

### Species and Accessions

xxxpheno/phenotypedb/fixtures/species.json  
Your species go(es) here. NCBI ids are available from [https://www.ncbi.nlm.nih.gov/taxonomy](https://www.ncbi.nlm.nih.gov/taxonomy).

xxxpheno/phenotypedb/fixtures/accessions.json  
Your accessions go here. If their id/name format is different from &quot;PI nnnnnn&quot;, you must also modify ACCESSION\_ID\_REGEX in xxxpheno/xxxpheno/urls.py (line 30) to make your URLs accept them.

### Institutional links

Some of the original AraPheno HTML code was commented out instead of removed, so if you want to restore any of their design elements, it may be as easy as uncommenting and then substituting your own text and images.

### Unused files

Do not worry about these.

Jenkinsfile  
html/rest_framework/api.html (already generalized)
