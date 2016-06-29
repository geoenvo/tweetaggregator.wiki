`v0.2 last update 29 Jun 2016`

\# install virtualbox 4.3.36-105129 https://www.virtualbox.org/wiki/Download_Old_Builds_4_3

\# install vagrant 1.8.1 https://www.vagrantup.com/downloads.html

\# open command prompt

\# cd to source code dir and clone repo

    git clone https://github.com/geoenvo/tweetaggregator.git
    cd tweetaggregator

\# rename Vagrantfile.example to Vagrantfile

    cp Vagrantfile.example Vagrantfile

\# adjust the vagrantfile to local dev env and start the vm

    vagrant up

\# wait until provisioning completes (+- 20 minutes on 1 mbps connection)

\# ssh to the vm and activate the opendims virtualenv

    vagrant ssh
    workon tweetaggregator
    cd tweetaggregator/tweetaggregator

\# run initial migration (install database tables)

    cp tweetaggregator/settings.py.example tweetaggregator/settings.py
    python manage.py migrate

\# Collect static files

    python manage.py bower install
    python manage.py collectstatic

\# Create the superuser account

    python manage.py createsuperuser
    # admin admin123

\# Enable Django crontab jobs (hourly tweet crawl)

    python manage.py crontab add

\# Enter Twitter API dev tokens

    vi tweetaggregator/settings.py
    # Enter values at bottom

\# Test by running the development server

    python manage.py runserver 0.0.0.0:8000
    or
    ../run_server.sh

\# Finally, on host computer browser open http://localhost:8000
