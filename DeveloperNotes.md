Converted to Md (https://word2md.com/) from Sven's docx file.  

ArachisPheno Developer Notes

Sven Redsun

svengato [at] svengato [dot] com

14 April 2020

These notes should help you set up ArachisPheno from scratch on a pristine virtual machine, and provide guidance for proposed forks like MedicPheno.

**Setup**

This assumes you have already set up a virtual machine, reverse proxy, etc on fisher.

Note: for Fedora, dnf is supposedly preferable to yum.

1. If necessary, install git.

sudo yum install git

2. Check out ArachisPheno from GitHub. (The following assumes it will live in your home directory.)

cd ~

git clone https://github.com/legumeinfo/ArachisPheno

3. Create a Python 2 virtual environment called env. This will be convenient for Django migration (creating or modifying the database) and other tasks.

cd ~/ArachisPheno

sudo pip3 install virtualenv

virtualenv -p python2.7 env

4. Enter the virtual environment and install ArachisPheno&#39;s required Python modules (listed in requirements.txt).

cd ~/ArachisPheno

source env/bin/activate

(env) pip install -r requirements.txt

I encountered errors during this process, and had to install some packages:

sudo yum install libpqxx-devel

which installed libpqxx-devel, libpqxx, postgresql-devel, postgresql-libs.

sudo yum install gcc gcc-c++

which installed gcc, gcc-c++, annobin, binutils, cpp, isl, libmpc, libstdc++-devel and upgraded libgcc, libgomp, libstdc++.

sudo yum install python-devel

which installed python2-devel, python-rpm-macros, python2-rpm-macros, python3-rpm-generators and upgraded python2 and python2-libs.

psycopg2 still could not find Python.h, as the expected env/include directory was missing. I created this, plus a symbolic link to the Python headers.

mkdir env/include
cd env/include  #sdash added. Otherwise creates multiple errors in next step
ln -s /usr/include/python2.7/ . 
Back to ArachisPheno dir.

Then try again,

(env) pip install -r requirements.txt

5. Copy required files not in the repository from dev-arachispheno:~/ArachisPheno

arapheno/create\_pristine\_db.sh (optional)

arapheno/arapheno/settings/private\_settings.py

arapheno/phenotypedb/fixtures/accessions.json

data/\*.\*

The data/ directory contains Sudhansu&#39;s raw data files, my python scripts for scrubbing them, and the resulting accessions and study files. To create your own accessions.json, adapt and run scrub\_accessions.py. Note that accessions.json should contain country names (matching those in Google Charts [GeoChart](https://developers.google.com/chart/interactive/docs/gallery/geochart)) rather than abbreviated country codes.

6. Before migration, edit arapheno/phenotypedb/forms.py and comment out lines 58 and 65, which look like

phenotype\_search = autocomplete\_light.MultipleChoiceField(...)

Otherwise, migration will throw an error like

django.db.utils.OperationalError: no such table: phenotypedb\_phenotype

This is a known bug from AraPheno.

7. Create (migrate) the database.

7a. First activate the virtual environment.

cd ~ArachisPheno

source env/bin/activate

7b. Go down one directory (where manage.py lives) and if necessary, erase any existing database.

(env) cd arapheno

(env) rm db.sqlite3

7c. Make migrations, if necessary (only if your models have changed).

(env) python manage.py makemigrations

7d. Migrate, which creates an empty database whose tables correspond to your Django models.

(env) python manage.py migrate

7e. Load fixtures (JSON files from arapheno/phenotypedb/fixtures) into the new database.

(env) python manage.py loaddata species

(env) python manage.py loaddata ontology\_source

(env) python manage.py loaddata ontologies

(env) python manage.py loaddata accessions

7f. Give yourself admin access to the database.

(env) python manage.py createsuperuser

To create other superusers, repeat this step.

For convenience, I combined steps 7d-f into a shell script, so you may run

(env) ./create\_pristine\_db.sh

instead. At this point, you should have a database (db.sqlite3) containing the required fixtures (public information) and a single admin user, but no phenotypes or studies yet.

8. Exit the Python virtual environment.

(env) deactivate

9. Uncomment the two lines of arapheno/phenotypedb/forms.py, reversing step 6.

**Set up and run Docker**

1. Install and configure Docker, following [https://docs.docker.com/install/linux/docker-ce/fedora/](https://docs.docker.com/install/linux/docker-ce/fedora/)

If not already installed, install dnf-plugins-core

sudo dnf -y install dnf-plugins-core

Add the docker-ce repository

sudo dnf config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo

Install Docker Engine - Community

sudo dnf install docker-ce docker-ce-cli containerd.io

2. Install docker-compose, following [https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/)

sudo curl -L https://github.com/docker/compose/releases/download/1.25.4/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose

sudo chmod +x /usr/local/bin/docker-compose

3. Start Docker

cd ~/ArachisPheno

sudo systemctl start docker

4. If necessary, build the ArachisPheno container

sudo docker-compose up -d --no-deps --build

Its output looks like

WARNING: The DATACITE\_USERNAME variable is not set. Defaulting to a blank string.

WARNING: The DATACITE\_PASSWORD variable is not set. Defaulting to a blank string.

WARNING: The EMAIL\_HOST variable is not set. Defaulting to a blank string.

WARNING: The EMAIL\_USER variable is not set. Defaulting to a blank string.

Building web

Step 1/17 : FROM python:2.7

---\&gt; fbc983cb5352

Step 2/17 : COPY requirements.txt .

---\&gt; Using cache

---\&gt; 84745292ce37

Step 3/17 : RUN pip install --no-cache-dir -r requirements.txt &amp;&amp; pip install gunicorn

---\&gt; Using cache

---\&gt; 624ebeef5f43

Step 4/17 : COPY . /srv/web

---\&gt; bd35f84686ca

Step 5/17 : RUN chmod 755 /srv/web/web-entrypoint.sh /srv/web/write\_version.sh

---\&gt; Running in 55ac04ace51b

Removing intermediate container 55ac04ace51b

---\&gt; 36ed7d947c12

Step 6/17 : ARG GIT\_BRANCH

---\&gt; Running in 3ec09cb10306

Removing intermediate container 3ec09cb10306

---\&gt; 888a9364dd4d

Step 7/17 : ENV GIT\_BRANCH $GIT\_BRANCH

---\&gt; Running in a221d6ac984c

Removing intermediate container a221d6ac984c

---\&gt; 818a13798a49

Step 8/17 : ARG GIT\_COMMIT

---\&gt; Running in 38ae276905ac

Removing intermediate container 38ae276905ac

---\&gt; 70cfb83cb4dd

Step 9/17 : ENV GIT\_COMMIT $GIT\_COMMIT

---\&gt; Running in c4b00608de23

Removing intermediate container c4b00608de23

---\&gt; a29f1e2d3be2

Step 10/17 : ARG BUILD\_NUMBER

---\&gt; Running in 76c8b42161d4

Removing intermediate container 76c8b42161d4

---\&gt; af34d648cc78

Step 11/17 : ENV BUILD\_NUMBER $BUILD\_NUMBER

---\&gt; Running in ce94b6d2aa76

Removing intermediate container ce94b6d2aa76

---\&gt; 8660ec60d4bf

Step 12/17 : ARG BUILD\_URL

---\&gt; Running in 22a6346fb56e

Removing intermediate container 22a6346fb56e

---\&gt; 4344004db52c

Step 13/17 : ENV BUILD\_URL $BUILD\_URL

---\&gt; Running in a4b047c43e9b

Removing intermediate container a4b047c43e9b

---\&gt; b7d68559002f

Step 14/17 : RUN /srv/web/write\_version.sh /srv/web/arapheno/phenotypedb/\_\_init\_\_.py

---\&gt; Running in aac2d20314ee

Removing intermediate container aac2d20314ee

---\&gt; d21931e18b2d

Step 15/17 : WORKDIR /srv/web/arapheno

---\&gt; Running in 2f48e081f841

Removing intermediate container 2f48e081f841

---\&gt; 480d5b2a2d37

Step 16/17 : ENTRYPOINT [&quot;/srv/web/web-entrypoint.sh&quot;]

---\&gt; Running in 25dbc2bc3d0b

Removing intermediate container 25dbc2bc3d0b

---\&gt; 00d88a070cf4

Step 17/17 : CMD [&quot;manage.py&quot;]

---\&gt; Running in a21d8f8a4407

Removing intermediate container a21d8f8a4407

---\&gt; 7cbc0ecf5883

Successfully built 7cbc0ecf5883

Successfully tagged arachispheno\_web:latest

Starting arachispheno\_db\_1 ... done

Recreating arachispheno\_web\_1 ... done

arachispheno\_nginx\_1 is up-to-date

**Run ArachisPheno through Docker**

1. Launch ArachisPheno through Docker Compose

sudo docker-compose up

2. Open your browser to [dev.lis.ncgr for ArachisPheno](dev.lis.ncgr for ArachisPheno) and login.

3. Create a guest user through the admin interface.

[dev.lis.ncgr for ArachisPheno/admin](dev.lis.ncgr for ArachisPheno/admin)

3a. If necessary, create a group for regular users.

Add Group

Name: Regular Users

(no special permissions)

Click Save.

3b. Create the guest user (substitute their username for other individual regular users).

Add User

Username: guest

Password: \*\*\*\*\*\*\*\*

Click Save.

3c. The Change User screen will appear. Under Permissions, select Regular Users and move it to the guest user&#39;s Chosen Groups. Click Save.

4. A Study file has the format

accession_id,replicate_id,phenotype_1,phenotype_2,phenotype_3,...

where phenotype_n is the name of the nth phenotype, followed by rows of accession id, replicate id, and phenotype values. Note that all phenotype values must currently be numeric, so make sure to remove any categorical or boolean columns. The python script scrub_study.py lets you specify which columns to omit.

5. To upload a study and its phenotypes, click Submit Phenotypes and complete the form. Note that if the accessions mentioned in your study do not match an existing accession from the database, ArachisPheno will reject the study. If accepted, it will send an e-mail notice to the submitter.

6. In the admin interface, find this study under Submissions. Curate (which involves adding the relevant ontology terms for each phenotype, etc), then publish the study through the admin interface, under Submissions. The study will be visible once you set its status to Published. Any status change generates an e-mail message to the original submitter.

7. Useful Docker commands ([documentation](https://docs.docker.com/engine/reference/commandline/docker/))

List currently running [all] containers

sudo docker ps [-a]

or

sudo docker container ls [-a]

Show log file for a container

sudo docker logs \&lt;container\&gt;

Delete old stopped containers (after you get yours working)

sudo docker prune

**Customization**

Customization (for example, to fork ArachisPheno for another species like MedicPheno) involves changing species information, institutional links, and configuration settings. These are about evenly divided between python and HTML files.

To search for \&lt;text\&gt; within all files in \&lt;root\_directory\&gt;,

grep -rl \&lt;root\_directory\&gt; -e \&lt;text\&gt;

This returns a list of file names whose contents include \&lt;text\&gt;. You can use this to track down all instances of terms like &quot;Arachis&quot;.

To see exactly what we did to convert AraPheno to ArachisPheno, consult the [commit history](https://github.com/legumeinfo/ArachisPheno/commits/master).

1. Species information

arapheno/phenotypedb/fixtures/species.json

Your species go(es) here. NCBI ids are available from [https://www.ncbi.nlm.nih.gov/taxonomy](https://www.ncbi.nlm.nih.gov/taxonomy).

arapheno/phenotypedb/fixtures/accessions.json

Your accessions go here. If their id/name format is different from &quot;PI nnnnnn&quot;, you must also modify ACCESSION\_ID\_REGEX in arapheno/arapheno/urls.py (line 30) to make your URLs accept them.

2. Institutional links

Some of the original AraPheno HTML code was commented out instead of removed, so if you want to restore any of their design elements, it may be as easy as uncommenting and then substituting your own text and images.

Image files live in static/img, CSS files in static/css, etc.

3. Network and system configuration

Docker settings live in the home directory (ArachisPheno).

The ArachisPheno settings files live in arapheno/arapheno/settings.

arapheno/arapheno/settings/private\_settings.py

BASE\_URL is your application&#39;s URL. For ArachisPheno we hid it here so that unauthorized peanut phenotype enthusiasts could not discover it even if they stumble onto the repository.

**Future tasks**

1. Requiring more work

Private studies. I started working on this but did not get very far, see these modified files:

arapheno/phenotypedb/forms\_private\_data.py

arapheno/phenotypedb/models\_private\_data.py

arapheno/phenotypedb/views\_private\_data.py

html/home/upload\_private\_data.html

which are in progress, not in the repository.

Redirect to pages other than the home page after login, if specified.

Change remaining &quot;arapheno&quot; references (module and settings) in the python code (low priority, not part of the user interface).

How to Cite ArachisPheno FAQ: currently hidden. Requires citation(s) and screen captures.

Configure DataCite or its PubMed equivalent, perhaps after we have something to cite.

Replace the SQLite database with another kind, like PostgreSQL? We have seen two issues with SQLite,

a. &quot;Too many SQL variables&quot; error in phenotype values.

b. In arapheno/phenotypedb/views.py, lines 76-94, there should be a one-liner for tabulating accessions by country instead of by phenotype values (or replicates), but SQLite does not support it.

Allow categorical and binary (boolean) phenotype values in addition to numeric ones.

2. Cosmetic enhancements

Remove commented-out institutional links left over from AraPheno.

Tick labels with fewer significant figures for histogram bin boundaries.

Restore the Download Database and Take a Tour features. Note: to create the database archive so users can download it,

cd ~/ArachisPheno

source env/bin/activate

(env) cd arapheno

(env) python manage.py generate\_database\_dump

(env) deactivate

This generates the database dump at ~/ArachisPheno/static/database.zip.

Clean up ungrammatical Home page text (currently hidden for insertion in PeanutBase iframe).