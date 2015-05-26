dissem.in is split in two parts:
- the web frontend, powered by Django
- the tasks backend, powered by Celery

Installing the tasks backend requires additional dependencies and
is not necessary if you want to do light dev that does not require
harvesting metadata or running author disambiguation.

# Installation instructions for the web frontend

First, install the following dependencies (debian packages)
`postgresql postgresql-server-dev-all postgresql-client python-virtualenv build-essential libxml2-dev libxslt1-dev python-dev gettext`

Then, build a virtual environment to isolate all the python dependencies.
<pre>
virtualenv .virtualenv
source .virtualenv/bin/activate
pip install -r requirements_frontend.txt
</pre>

## Set up the database
<pre>
sudo su postgres
psql
CREATE USER dissemin WITH PASSWORD 'dissemin';
ALTER USER dissemin CREATEDB;
CREATE DATABASE dissemin WITH OWNER dissemin;
</pre>

## Configure the settings

Edit `dissemin/settings.py` to change the following settings:
- `

Installation instructions for the tasks backend
===============================================
The backend communicates with the frontend through AMQP. The default settings are
configured to use RabbitMQ, an AMQP server.
# apt-get install rabbitmq-server
(this launches the rabbitmq server)
Install Python dependencies:

<pre>
sudo apt-get install libxml2 python-dev libxslt-dev liblapack-dev gfortran libopenblas-dev
source .virtualend/bin/activate
pip install -r requirements_backend.txt
</pre>

Optional python dependencies (if you want to debug the learning system):
<pre>
pip install nltk
pip install matplotlib
</pre>

To run the backend (still in the virtualenv):
<pre>
celery --app=dissemin.celery:app worker -B -l INFO
</pre>