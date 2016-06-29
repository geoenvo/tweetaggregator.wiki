\# Rebuilding Open-DiMS database from scratch (must have geolevels database prepared from previous step):

    \# on host git bash shell
    git pull origin master # pull the latest commit that requires rebuilding db
    \# ssh to Vagrant VM
    workon tweetaggregator
    cd ~/tweetaggregator/tweetaggregator
    sudo -u postgres psql --command="DROP DATABASE IF EXISTS tweetaggregator;"
    sudo -u postgres psql --command="CREATE DATABASE tweetaggregator WITH OWNER vagrant;"
    sudo -u postgres psql --command="GRANT ALL PRIVILEGES ON DATABASE tweetaggregator TO vagrant;"
    sudo -u postgres psql --command="CREATE EXTENSION postgis; CREATE EXTENSION postgis_topology;" tweetaggregator
    python manage.py migrate # Install migrations
    python manage.py createsuperuser # admin admin123
    \# Done!
